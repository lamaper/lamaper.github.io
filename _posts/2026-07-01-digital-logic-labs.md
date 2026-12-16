---
title: 数字逻辑实验合集（EGO1 / Verilog）
description: 基于 EGO1 开发板的数字逻辑实验一至实验三记录：组合逻辑基础模块、复杂组合逻辑模块与数码管扫描点亮电路
author: lamaper
date: 2026-07-01 14:50:07 +0800
categories: [Hardware, Notes]
tags: [digital-logic, Verilog, FPGA, EGO1]
math: false
mermaid: false
toc: true
render_with_liquid: false
---

## 实验一：组合逻辑基础模块

### 一、实验目的

本实验基于 EGO1 开发板实现优先编码器、3-8 译码器、四位比较器和七段显示译码器。实验重点是掌握组合逻辑模块的 Verilog 描述方法，完成综合、管脚约束、仿真和上板验证。

### 二、实验内容和设计思路

8-3 优先编码器使用 SW7-SW0 作为输入，SW7 优先级最高，输出编码接到 LD2 的 2-0。实现时用从高位到低位的 if-else 判断最高有效位。

3-8 译码器使用 SW2-SW0 作为输入，输出 8 位 one-hot 码接到 LD2 的 7-0。实现时用 case 语句列出 8 种输入。

四位数据比较器使用 SW7-SW4 输入 A，SW3-SW0 输入 B。A>B 时 `led[2]` 亮，A=B 时 `led[1]` 亮，A<B 时 `led[0]` 亮。

七段译码器使用 SW3-SW0 输入数据，SW7 为 `IB_n`，SW6 为 `LT_n`，SW5 为 `RBI_n`。`IB_n` 低电平时灭灯，`LT_n` 低电平时测灯，`RBI_n` 低电平且数据为 0 时灭零并使 `RBO_n` 输出 0。数码管段选和位选均为高电平有效。

| 模块 | 输入 | 输出 | 说明 |
| :--- | :--- | :--- | :--- |
| 8-3 优先编码器 | `sw[7:0]` | `led[2:0]` | 输出最高有效输入位的编号 |
| 3-8 译码器 | `sw[2:0]` | `led[7:0]` | 输出 one-hot 译码结果 |
| 四位比较器 | `A[3:0]`, `B[3:0]` | `led[2:0]` | 100 表示 A>B，010 表示 A=B，001 表示 A<B |
| 七段译码器 | `sw[7:0]` | `seg`, `ans`, `rbo_n` | 实现灭灯、测灯、灭零和 0-F 显示 |

### 三、主要代码

#### 1. 8-3 优先编码器

```verilog
`timescale 1ns / 1ps

module my83 (
    input  wire [7:0] sw,
    output reg  [2:0] led
);

    always @(*) begin
        if      (sw[7]) led = 3'b111;
        else if (sw[6]) led = 3'b110;
        else if (sw[5]) led = 3'b101;
        else if (sw[4]) led = 3'b100;
        else if (sw[3]) led = 3'b011;
        else if (sw[2]) led = 3'b010;
        else if (sw[1]) led = 3'b001;
        else if (sw[0]) led = 3'b000;
        else            led = 3'b000;
    end

endmodule
```

#### 2. 3-8 译码器

```verilog
`timescale 1ns / 1ps

module my38 (
    input  wire [2:0] sw,
    output reg  [7:0] led
);

    always @(*) begin
        case (sw)
            3'b000: led = 8'b0000_0001;
            3'b001: led = 8'b0000_0010;
            3'b010: led = 8'b0000_0100;
            3'b011: led = 8'b0000_1000;
            3'b100: led = 8'b0001_0000;
            3'b101: led = 8'b0010_0000;
            3'b110: led = 8'b0100_0000;
            3'b111: led = 8'b1000_0000;
            default: led = 8'b0000_0000;
        endcase
    end

endmodule
```

#### 3. 四位数据比较器

```verilog
`timescale 1ns / 1ps

module mycp4b (
    input  wire [3:0] A,
    input  wire [3:0] B,
    output reg  [2:0] led
);

    always @(*) begin
        if (A > B) begin
            led = 3'b100;
        end
        else if (A < B) begin
            led = 3'b001;
        end
        else begin
            led = 3'b010;
        end
    end

endmodule
```

#### 4. 七段译码器

```verilog
`timescale 1ns / 1ps

module decoder_7seg (
    input  wire [7:0] sw,
    output reg        rbo_n, // 灭零输出信号
    output reg  [7:0] seg,   // DP, G, F, E, D, C, B, A
    output wire [7:0] ans
);

    wire ib_n  = sw[7];      // 灭灯
    wire lt_n  = sw[6];      // 测灯
    wire rbi_n = sw[5];      // 灭零输入
    wire [3:0] data = sw[3:0];

    assign ans = 8'b1000_0000;

    always @(*) begin
        rbo_n = 1'b1;

        if (ib_n == 1'b0) begin
            seg = 8'b0000_0000;
        end

        else if (lt_n == 1'b0) begin
            seg = 8'b0111_1111;
        end

        else if (rbi_n == 1'b0 && data == 4'b0000) begin
            seg = 8'b0000_0000;
            rbo_n = 1'b0;
        end

        else begin
            case (data)
                // DP, G, F, E, D, C, B, A  1为亮，0为灭
                4'd0:  seg = 8'b0011_1111; // 0
                4'd1:  seg = 8'b0000_0110; // 1
                4'd2:  seg = 8'b0101_1011; // 2
                4'd3:  seg = 8'b0100_1111; // 3
                4'd4:  seg = 8'b0110_0110; // 4
                4'd5:  seg = 8'b0110_1101; // 5
                4'd6:  seg = 8'b0111_1101; // 6
                4'd7:  seg = 8'b0000_0111; // 7
                4'd8:  seg = 8'b0111_1111; // 8
                4'd9:  seg = 8'b0110_1111; // 9
                4'd10: seg = 8'b0101_1000; // 10 d,e,g
                4'd11: seg = 8'b0100_1100; // 11 c,d,g
                4'd12: seg = 8'b0011_1000; // 12 c,d,e
                4'd13: seg = 8'b0111_1001; // 13 a,d,e,f,g
                4'd14: seg = 8'b0111_1000; // 14 d,e,f,g
                4'd15: seg = 8'b0000_0000; // 15 全灭
                default: seg = 8'b0000_0000;
            endcase
        end
    end

endmodule
```

### 四、仿真测试

实验一补充了四个 testbench。优先编码器测试单个输入和多输入同时有效的情况；3-8 译码器遍历 0 到 7；比较器遍历 A、B 的 0 到 15 全部组合；七段译码器测试灭灯、测灯、灭零和 0-F 显示码。

| 测试模块 | 典型输入 | 期望输出 |
| :--- | :--- | :--- |
| 优先编码器 | `sw=10101010` | `led=111`，因为 SW7 优先级最高 |
| 3-8 译码器 | `sw=101` | `led=00100000` |
| 比较器 | `A=6`，`B=2` | `led=100` |
| 七段译码器 | `IB_n=0` | `seg=00000000` |
| 七段译码器 | `RBI_n=0`，`data=0` | `seg=00000000`，`rbo_n=0` |

### 五、管脚映射和上板测试

约束文件使用 EGO1 的 SW0-SW7、LD2 LED0-LED7、七段数码管段选和位选管脚。各模块的 `.xdc` 文件已经随代码一起给出。

### 六、实验结论

本实验实现了四个基础组合逻辑模块。仿真测试覆盖了主要输入组合，结果与设计要求一致。生成 bit 文件后下载到 EGO1，可以通过开关、LED 和数码管观察对应功能。

---

## 实验二：复杂组合逻辑模块设计

### 一、实验目的

本实验基于 EGO1 实现一个多功能组合逻辑电路。输入为两个一位十进制数 A 和 B，均用 8421 BCD 码表示。电路根据按键选择求和、比较大小、输出最大值和输出最小值，并把结果显示在两个数码管上。

### 二、设计思路

A 由 SW7-SW4 输入，B 由 SW3-SW0 输入。按键 S0 右键执行求和，S3 左键执行比较大小，S4 上键输出最大值，S1 下键输出最小值，S2 中键不使用。

显示位置采用相邻的两个数码管，DK4 作为十位，DK5 作为个位。DK4 和 DK5 分别属于左右两个七段段选组，因此代码分别输出 `seg0` 和 `seg1`，不需要再用时钟扫描。段选和位选均按高电平有效处理。

求和时先得到 A+B 的二进制和。由于 A、B 是一位 BCD 数，结果范围是 0 到 18。当结果小于 10 时十位为 0，并通过 `RBI_n` 灭零；当结果大于等于 10 时十位显示 1，个位显示和减 10。

比较大小时，A<B 显示 01，不灭十位 0；A>B 显示 10；A=B 显示 11。最大值和最小值只显示在个位，十位灭零。七段显示译码模块直接沿用实验一中的 `decoder_7seg`。

| 按键 | 功能 | 显示结果 |
| :--- | :--- | :--- |
| S0 右键 | 求和 | A+B，十位为 0 时灭零 |
| S3 左键 | 比较大小 | A<B 显示 01，A>B 显示 10，A=B 显示 11 |
| S4 上键 | 输出最大值 | 个位显示 max(A,B)，十位灭零 |
| S1 下键 | 输出最小值 | 个位显示 min(A,B)，十位灭零 |

### 三、主要代码

下面列出顶层模块的主要代码。

```verilog
module lab2_top (
    input  wire [7:0] sw,
    input  wire [4:0] btn,
    output wire [7:0] seg0,
    output wire [7:0] seg1,
    output reg  [7:0] ans
);
    wire [3:0] A = sw[7:4];
    wire [3:0] B = sw[3:0];

    reg  [3:0] tens_data;
    reg  [3:0] ones_data;
    reg        tens_ib_n;
    reg        ones_ib_n;
    reg        tens_rbi_n;
    reg        ones_rbi_n;

    wire       tens_rbo_n;
    wire       ones_rbo_n;
    wire [7:0] unused_ans0;
    wire [7:0] unused_ans1;

    wire       key_sum = btn[0];  // S0，右键，求和
    wire       key_min = btn[1];  // S1，下键，求最小值
    wire       key_cmp = btn[3];  // S3，左键，比较大小
    wire       key_max = btn[4];  // S4，上键，求最大值

    reg  [4:0] sum_bin;
    reg  [3:0] max_data;
    reg  [3:0] min_data;

    decoder_7seg u_tens_decoder (
        .sw({tens_ib_n, 1'b1, tens_rbi_n, 1'b0, tens_data}),
        .rbo_n(tens_rbo_n),
        .seg(seg0),
        .ans(unused_ans0)
    );

    decoder_7seg u_ones_decoder (
        .sw({ones_ib_n, 1'b1, ones_rbi_n, 1'b0, ones_data}),
        .rbo_n(ones_rbo_n),
        .seg(seg1),
        .ans(unused_ans1)
    );

    always @(*) begin
        ans = 8'b0001_1000; // DK4为十位，DK5为个位

        tens_data  = 4'd0;
        ones_data  = 4'd0;
        tens_ib_n  = 1'b0;  // 默认灭灯
        ones_ib_n  = 1'b0;
        tens_rbi_n = 1'b1;
        ones_rbi_n = 1'b1;

        sum_bin  = A + B;
        max_data = (A >= B) ? A : B;
        min_data = (A <= B) ? A : B;

        if (key_sum) begin
            // A、B均为一位BCD数，结果范围为0到18。
            ones_ib_n  = 1'b1;
            tens_ib_n  = 1'b1;
            ones_rbi_n = 1'b1;
            if (sum_bin >= 5'd10) begin
                tens_data  = 4'd1;
                ones_data  = sum_bin - 5'd10;
                tens_rbi_n = 1'b1;
            end
            else begin
                tens_data  = 4'd0;
                ones_data  = sum_bin[3:0];
                tens_rbi_n = 1'b0; // 十位为0时灭零
            end
        end
        else if (key_cmp) begin
            // A<B显示01，A>B显示10，A=B显示11。
            tens_ib_n  = 1'b1;
            ones_ib_n  = 1'b1;
            tens_rbi_n = 1'b1;
            ones_rbi_n = 1'b1;
            if (A < B) begin
                tens_data = 4'd0;
                ones_data = 4'd1;
            end
            else if (A > B) begin
                tens_data = 4'd1;
                ones_data = 4'd0;
            end
            else begin
                tens_data = 4'd1;
                ones_data = 4'd1;
            end
        end
        else if (key_max) begin
            tens_ib_n  = 1'b1;
            ones_ib_n  = 1'b1;
            tens_data  = 4'd0;
            ones_data  = max_data;
            tens_rbi_n = 1'b0; // 最大值是一位数，十位灭零
            ones_rbi_n = 1'b1;
        end
        else if (key_min) begin
            tens_ib_n  = 1'b1;
            ones_ib_n  = 1'b1;
            tens_data  = 4'd0;
            ones_data  = min_data;
            tens_rbi_n = 1'b0; // 最小值是一位数，十位灭零
            ones_rbi_n = 1'b1;
        end
    end
endmodule
```

### 四、仿真测试

testbench 对四种功能分别选取典型输入进行检查。仿真时通过比较 `ans`、`seg0` 和 `seg1` 判断显示是否正确。

| A | B | 按键 | 期望显示 |
| :---: | :---: | :--- | :--- |
| 3 | 4 | S0 求和 | 7，十位灭零 |
| 8 | 7 | S0 求和 | 15 |
| 3 | 4 | S3 比较 | 01 |
| 6 | 2 | S3 比较 | 10 |
| 5 | 5 | S3 比较 | 11 |
| 2 | 9 | S4 最大值 | 9 |
| 2 | 9 | S1 最小值 | 2 |

### 五、管脚映射和上板测试

`lab2_top.xdc` 中已经完成 SW0-SW7、S0-S4、DK1-DK8、`seg0` 和 `seg1` 的管脚约束。SW0-SW7 对应 R1、N4、M4、R2、P2、P3、P4、P5。S0-S4 对应 R11、R17、R15、V1、U4。

### 六、实验结论

本实验把 BCD 加法、比较和数据选择组合在一个顶层模块中，并复用了实验一的七段译码器。仿真测试表明四个按键功能输出符合要求。

---

## 实验三：数码管扫描点亮电路

### 一、实验目的

本实验基于 EGO1 设计一个简单时序电路。输入 100MHz 系统时钟，循环点亮四个数码管，使四个位置从左到右依次显示 1、2、3、4。

### 二、设计思路

本设计使用计数器对 100MHz 时钟进行分频。计数器计满 `2^HOLD_BITS` 个时钟周期后，扫描状态加 1。`HOLD_BITS` 默认取 26，因此每个数码管点亮时间约为 `2^26×10ns`，约为 0.67s。

扫描状态为 0、1、2、3 时，分别使 DK5、DK6、DK7、DK8 有效，并把待显示的数据置为 1、2、3、4。段选信号由实验一的 `decoder_7seg` 产生。由于每次只打开一个位选信号，所以四个数码管会依次点亮。

为了观察不同扫描频率，只需要把 `lab3_top.v` 顶层参数 `HOLD_BITS` 从 26 改成 16 或 6 后重新综合、实现并下载。

| 扫描状态 | 有效位选 | 显示数字 |
| :---: | :---: | :---: |
| 0 | DK5 | 1 |
| 1 | DK6 | 2 |
| 2 | DK7 | 3 |
| 3 | DK8 | 4 |

### 三、主要代码

下面列出扫描显示顶层代码。

```verilog
module lab3_top #(
    parameter HOLD_BITS = 26
)(
    input  wire       clk,
    output wire [7:0] seg,
    output reg  [7:0] ans
);
    reg [HOLD_BITS-1:0] cnt = {HOLD_BITS{1'b0}};
    reg [1:0] scan = 2'b00;
    reg [3:0] data;

    wire       rbo_n_unused;
    wire [7:0] ans_unused;

    decoder_7seg u_decoder (
        .sw({3'b111, 1'b0, data}),
        .rbo_n(rbo_n_unused),
        .seg(seg),
        .ans(ans_unused)
    );

    always @(posedge clk) begin
        cnt <= cnt + 1'b1;
        if (cnt == {HOLD_BITS{1'b1}}) begin
            scan <= scan + 1'b1;
        end
    end

    always @(*) begin
        case (scan)
            2'd0: begin
                ans  = 8'b0001_0000; // DK5显示1
                data = 4'd1;
            end
            2'd1: begin
                ans  = 8'b0010_0000; // DK6显示2
                data = 4'd2;
            end
            2'd2: begin
                ans  = 8'b0100_0000; // DK7显示3
                data = 4'd3;
            end
            default: begin
                ans  = 8'b1000_0000; // DK8显示4
                data = 4'd4;
            end
        endcase
    end
endmodule
```

### 四、仿真测试

testbench 为了缩短仿真时间，把 `HOLD_BITS` 覆盖为 3。仿真检查每经过 8 个时钟周期，位选和段选是否按 DK5 显示 1、DK6 显示 2、DK7 显示 3、DK8 显示 4 的顺序变化。

| 时间 | 期望位选 | 期望段选 |
| :--- | :--- | :--- |
| 初始状态 | `00010000` | 数字 1 的段码 `00000110` |
| 8 个时钟后 | `00100000` | 数字 2 的段码 `01011011` |
| 16 个时钟后 | `01000000` | 数字 3 的段码 `01001111` |
| 24 个时钟后 | `10000000` | 数字 4 的段码 `01100110` |

### 五、扫描频率观察和分析

`HOLD_BITS=26` 时，每个数码管保持约 0.67s，肉眼可以明显看到 1、2、3、4 依次点亮。

`HOLD_BITS=16` 时，每个数码管保持约 0.655ms，完整扫描四位约 2.62ms。由于人眼视觉暂留，四个数码管看起来基本同时显示 1234。

`HOLD_BITS=6` 时，每个数码管保持约 0.64us，扫描频率更高。肉眼看到的仍然是稳定的 1234，但如果位选和段选切换时序没有留足裕量，可能出现很轻微的串影。本设计中组合逻辑较少，正常情况下显示稳定。

### 六、管脚映射和上板测试

`lab3_top.xdc` 中已经约束 100MHz 时钟 P17，右侧七段段选 `seg[7:0]`，以及 DK1-DK8 位选。本设计实际使用 DK5-DK8。

### 七、实验结论

本实验完成了一个由计数器和扫描状态机组成的时序电路，并复用了实验一的七段译码器。改变计数器位宽可以改变扫描频率，从而观察到单个依次点亮和视觉暂留形成稳定显示的差异。
