# 背景
最近趁着不忙，看小梅哥的视频学习verilog语言，到了`09b_后置_霓虹灯控制系统项目解析`这一节，因为主讲人把很多不同功能放到一个课程里讲解，导致内容非常的庞杂，而我只对其中的呼吸灯功能感兴趣，于是尝试自己独立实现。

因为自己对verilog语言掌握不全，实现过程长达一周，而且最终实验效果也没有视频里那么自然，只不过仿真波形是能跟教程对上的。

[仿真波形](呼吸灯仿真波形.png)

# 设计思路和踩坑教训

## 设计思路
1. 为了简化判断，将`呼`和`吸`的判定跟PWM占空比的配置融合成一个5bit状态机，MSB表示`呼`还是`吸`，低4bit表示当前占空比

## 踩坑教训
2. 不要将parameter做乘除法后直接跟counter做比较，而应该先将乘除后的结果存储在reg中，然后用reg跟counter做比较，不然的话，会出现奇怪的错误。

# 代码展示

## led_breathe.v

```verilog
module led_breathe(
    input clk,
    input reset_n,
    output reg led
    );
    reg [31:0] counter;
    reg [2:0] duty_idx;
    reg [4:0] state; // bit 4, 0 breathe in, 1 breathe out; bit 3:0, pwm 0 1 2 3 4 5 4 3 2 1
    parameter PERIOD = 32'd100_000_000; // 2 s for breathe in or breathe out
    reg [31:0] period;
    
    always@(posedge clk or negedge reset_n)
    if (!reset_n) begin
        counter <= 1'd0;
        period <= PERIOD/25;
    end
    else
        counter <= (counter % period == period -1) ? 1'd0 : counter + 1'd1;
    
    always@(posedge clk or negedge reset_n)
    if (!reset_n) begin
        duty_idx <= 1'd0;
    end
    else if (counter % period == period -1)
        duty_idx <= (duty_idx == 4) ? 1'd0 : duty_idx + 1'd1;
        
    always@(posedge clk or negedge reset_n)
    if (!reset_n) begin
        state <= 5'h00;
    end
    else if (counter % period == period -1 && duty_idx == 4'h4) begin
        case (state)
            5'h00: state <= 5'h01;
            5'h01: state <= 5'h02;
            5'h02: state <= 5'h03;
            5'h03: state <= 5'h04;
            5'h04: state <= 5'h05;
            5'h05: state <= 5'h14;
            5'h14: state <= 5'h13;
            5'h13: state <= 5'h12;
            5'h12: state <= 5'h11;
            5'h11: state <= 5'h00;
            default: state <= 5'h00;
        endcase
    end
    
    always@(posedge clk or negedge reset_n)
    if (!reset_n) begin
        led <= 1'b0;
    end
    else if (counter % period == 0)
        case (state)
            5'h00: led <= 1'b0;
            5'h01: led <= (duty_idx < 4'h4) ? 1'b0 : 1'b1;
            5'h02: led <= (duty_idx < 4'h3) ? 1'b0 : 1'b1;
            5'h03: led <= (duty_idx < 4'h2) ? 1'b0 : 1'b1;
            5'h04: led <= (duty_idx < 4'h1) ? 1'b0 : 1'b1;
            5'h05: led <= 1'b1;
            5'h14: led <= (duty_idx < 4'h4) ? 1'b1 : 1'b0;
            5'h13: led <= (duty_idx < 4'h3) ? 1'b1 : 1'b0;
            5'h12: led <= (duty_idx < 4'h2) ? 1'b1 : 1'b0;
            5'h11: led <= (duty_idx < 4'h1) ? 1'b1 : 1'b0;
            default: led <= 1'b0;
        endcase

endmodule
```

## led_breathe_tb.v

```verilog
`timescale 1ns / 1ps

module led_breathe_tb(

    );
    reg Clk;
    reg Reset_n;
    wire Led;
    
    led_breathe
//    #(
//        .PERIOD(2500)
//    )
     led_breathe_1(
        .clk(Clk),
        .reset_n(Reset_n),
        .led(Led)
    );
    initial Clk = 1;
    always #10 Clk = !Clk;
    
    initial begin
    Reset_n = 0;
    #201 Reset_n = 1;
//    #4000000;
    #4000000000;
    $stop;
    end
endmodule

```

# 实际效果展示

[呼吸灯上板实验.mp4](呼吸灯上板实验.mp4)

# 后记

因为不知道可以将reg变量添加到仿真窗口，仿真波形的调试花了我很长时间，最终是`PERIOD/25`导致的奇怪时序，逼我自己想到了添加reg变量到仿真窗口😅

