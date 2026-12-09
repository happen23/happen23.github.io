# 背景
小梅哥zynq开发板AC880的MIPI屏（控制芯片是ST7701S）是PL端通过一个MIPI IP核控制的，给PS端暴露的接口只有2个：

1. 一个是负责输出使能的GPIO，基于IP核axi_gpio实现一个GPIO控制器，PS端通过写寄存器控制拉高拉低
2. 一个是当显存用的DDR地址0x01800000，像素格式是RGB888紧密排列，480x854，竖屏

MIPI示例工程没有使用AXI_GP核，因此没有寄存器配置接口，直接将DDR地址写死到IP核`axi_to_fifo`的配置里

MIPI示例工程只给PS端提供vitis版本的应用+驱动程序，没有Linux版本的，所以我要实现一个Linux版本的

# 总体思路

将PL端封装成一个Linux frame buffer设备，上层GUI应用（例如Xorg）通过Linux提供的`/dev/fb0`设备文件接口进行访问。

# 实现方案
![MIPI屏FB驱动框图](MIPI屏FB驱动框图.svg)

## 使用axi_gpio的Linux驱动自带的sysfs接口使能MIPI输出

因为示例工程使能的是axi_gpio的引脚0，而该IP核的Linux驱动抽象出来的gpio控制器gpio1023的第一个可用引脚编号就是1023（如2控制器名字所示）

```bash
echo 1023 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio1023/direction
echo 1 > /sys/class/gpio/gpio1023/value
```
执行后，PL就会定时从DDR地址0x01800000读取像素数据并通过MIPI IP核发送给MIPI屏显控芯片ST7701S，最终显示出画面。

## 使用reserved-memory机制申请显存

显存使用的是DDR控制器已经映射的地址空间，不是外设的配置寄存器使用的未映射空间，因此Linux要映射这块区域的画，不能使用ioremap，而要使用其兄弟版本memremap

不过前提是要通知Linux内核在boot阶段不要映射指定范围的DDR地址，这可以通过设备树特殊节点`reserved-memory`实现，注意该节点下定义的每一块内存区域都要添加`no-map`叶子属性。

```dtsi
/ {
    reserved-memory {
        #address-cells = <1>;
        #size-cells = <1>;
        ranges;

        nebula_fb_mem: buffer@0x01800000 {
            reg = <0x01800000 0x12d000>;
            no-map;
        };
    };
    nebula_fb: nebula_fb@0 {
        compatible = "nebula,fb";
        memory-region = <&nebula_fb_mem>;
    };
};

```

驱动中如此引用，就能将PL指定的物理地址范围保留下来并安全使用了。
```c
    np = of_parse_phandle(dev->of_node, "memory-region", 0);
	ret = of_address_to_resource(np, 0, &r);
	ctx->pl_buf_paddr = r.start;
    ctx->pl_buf_size = resource_size(&r);
    dev_info(dev, "nebula_fb pl buf size %u\n", ctx->pl_buf_size);
    ctx->pl_buf_vaddr = memremap(r.start, resource_size(&r), MEMREMAP_WB);
```

## 添加fb_mmap接口以支持X应用直接绘制

虽然使用linux提供的`struct fb_ops`默认实现就能够显示了，但稍微正式点的X应用程序都会调用驱动的mmap接口以实现自由绘制，

```c
static struct fb_ops nebula_fb_ops = {
    .owner = THIS_MODULE,
    .fb_open = nebula_fb_open,
    .fb_release = nebula_fb_release,
    .fb_read = fb_sys_read,
    .fb_write = fb_sys_write,
    .fb_fillrect = sys_fillrect,
    .fb_copyarea = sys_copyarea,
    .fb_imageblit = sys_imageblit,

    .fb_mmap = nebula_fb_mmap,
    .fb_check_var = nebula_fb_check_var,
};
```

实现mmap很简单，关键是调用remap_pfn_range函数，因为我们的显存的物理地址是连续的，因此可以只调用一次，如果不连续，则要一页一页多次调用

```c
static int nebula_fb_mmap(struct fb_info *info, struct vm_area_struct *vma)
{
    int ret = 0;
    struct nebula_fb_ctx *ctx = info->par;

    ret = remap_pfn_range(vma, vma->vm_start, ctx->buf_paddr >> PAGE_SHIFT, ctx->buf_size, PAGE_SHARED);
    return ret;
}

```

## 添加check_var接口以初始化显示模式

如果不添加该方法，显示服务器Xorg会报错
```
[     5.825] (EE) FBDEV(0): FBIOPUT_VSCREENINFO succeeded but modified mode
[     5.825] (EE) FBDEV(0): mode initialization failed
```

这是因为Xorg读到的像素位宽是32bit，而驱动实际支持的像素位宽是24bit（RGB888），导致Xorg校验不过，需要添加该接口并返回0，承认自己不支持32bit像素位宽，这时候Xorg会自适应24bit像素位宽

```c
static int nebula_fb_check_var(struct fb_var_screeninfo *var, struct fb_info *info)
{
    int ret = 0;
    struct device *dev = info->dev;
    struct nebula_fb_ctx *ctx = info->par;

    ret = memcmp(var, &info->var, sizeof(*var));
    if (ret) {
        ret = 0;
    } else {
        dev_info(dev, "precisely same\n");
    }
    return ret;
}
```
注意，该方法必须返回0，表示不支持Xorg请求的模式，返回非0值会导致Xorg以为屏幕干脆不可用，导致提前退出，从而打印不知所谓的错误：
```
[     5.492] (EE) FBDEV(0): FBIOPUT_VSCREENINFO: Not a directory
[     5.492] (EE) FBDEV(0): mode initialization failed
```
## 引入双缓冲机制+旋转流程以实现横屏显示

AC880配套的MIPI屏是竖屏，而我们的产品需要横屏显示，因此要旋转，一开始我尝试在Xorg.conf文件添加旋转配置项，但没有生效

无奈决定在驱动里额外开辟一个横屏buf，接收引用通过fb接口写进来横屏内容，再定时将横屏buf的内容旋转并写入原来的竖屏buf

在probe里分配横屏buf
```c
    ctx->buf_vaddr = kmalloc(FB_SIZE, GFP_KERNEL);
    if (!ctx->buf_vaddr) {
        pr_err("Cound not alloc fb buf\n");
        ret = -ENOMEM;
        goto alloc_fb_buf_failed;
    }
    ctx->buf_paddr = page_to_phys(virt_to_page(ctx->buf_vaddr));
    ctx->buf_size = FB_SIZE;
```
在probe的末尾初始化并启动定时任务
```c
	INIT_DELAYED_WORK(&ctx->rotate_work, nebula_fb_rotate);
	ret = schedule_delayed_work(&ctx->rotate_work, msecs_to_jiffies(1000));
```

虽然横屏buf没有固定的DDR地址，但因为也是通过kmalloc分配的，因此其物理地址连续，可以复用之前的fb_mmap实现，只需要新增旋转接口即可

```c
typedef uint8_t (*hor_scr) [FB_Y_RES][FB_X_RES][3];
typedef uint8_t (*ver_scr) [FB_X_RES][FB_Y_RES][3];

static void nebula_fb_rotate(struct work_struct *work)
{
    struct nebula_fb_ctx *ctx = container_of(work, struct nebula_fb_ctx, rotate_work.work);
    hor_scr hor = (hor_scr)ctx->buf_vaddr;
    ver_scr ver = (ver_scr)ctx->pl_buf_vaddr;
    uint32_t row, col, rgb;

    for (row = 0; row < FB_X_RES; row++) {
        for (col = 0; col < FB_Y_RES; col++) {
            for (rgb = 0; rgb < 3; rgb++) {
                (*ver)[row][col][rgb] = (*hor)[FB_Y_RES - col][row][rgb];
            }
        }
    }
    schedule_delayed_work(&ctx->rotate_work, msecs_to_jiffies(30));
}

```

注意，旋转的关键是不能简单的交换x y坐标，还要做一个类似于`求补`的操作，即
```math
x' = Y - y

y' = x
```

注意2，定时任务我是通过delayed_work来实现的，因此container_of宏函数的member参数要写成rotate_work.work而不是简单的rotate_work

提示，引入双缓冲机制后，`拖影`（光标拖动画面会有涟漪效果）的问题也一起消失了，猜测是因为PL读取DDR频率太高了，导致光标还没画完就显示了，
现在竖屏buf每30ms更新一次，就算PL频率再高大部分时候都是读到的都是静态画面，反而让视觉平滑了。

## 使用linuxfb做QT显示后端以规避petalinux2020不包含产品依赖的libQt5QmlModels等模块的问题

一开始我是打算让产品（基于QT）使用xcb后端的，但是发现petalinux2020不包含产品依赖的libQt5QmlModels等模块，
而使用产品在别的平台上打包好的QT模块时，QT又踢死找不到匹配版本的xcb库，无奈选择linuxfb做后端，没想到QT正常启动，连USB键盘、鼠标也能正常响应。

# 总结
从零手搓FB驱动，颇有成就感。
