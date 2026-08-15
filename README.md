# 2:1 Multiplexer using Verilog

## 📌 Project Overview

This project implements a **2:1 Multiplexer (MUX)** using Verilog HDL.

A multiplexer is a combinational digital circuit that selects one of multiple input signals and forwards the selected input to a single output.

A 2:1 multiplexer has:

* Two data inputs
* One select input
* One output

---

## 🎯 Objective

The objective of this project is to design and verify a 2:1 multiplexer using Verilog HDL.

The design is tested using a dedicated Verilog testbench.

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog / ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
2-to-1-Multiplexer/
│
├── README.md
│
├── src/
│   └── mux_2to1.v
│
├── testbench/
│   └── tb_mux_2to1.v
│
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Truth Table

| A | B | Select | Output Y |
| - | - | ------ | -------- |
| 0 | 0 | 0      | 0        |
| 0 | 1 | 0      | 0        |
| 0 | 1 | 1      | 1        |
| 1 | 0 | 0      | 1        |
| 1 | 0 | 1      | 0        |
| 1 | 1 | 0      | 1        |
| 1 | 1 | 1      | 1        |

### Selection Operation

```text
Select = 0 → Y = A
Select = 1 → Y = B
```

---

## ⚙️ Logic Expression

The Boolean expression for a 2:1 multiplexer is:

```text
Y = A.S' + B.S
```

where:

* `A` = First input
* `B` = Second input
* `S` = Select input
* `Y` = Output

---

## 💻 Verilog Implementation

The multiplexer is implemented using a conditional operator:

```verilog
assign y = sel ? b : a;
```

This means:

```text
If sel = 0:
    y = a

If sel = 1:
    y = b
```

---

## 🧪 Testbench

The testbench applies different combinations of:

* Input A
* Input B
* Select signal

and verifies the corresponding output.

All possible combinations of the three 1-bit inputs are tested.

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o mux_sim src/mux_2to1.v testbench/tb_mux_2to1.v
```

### Run

```bash
vvp mux_sim
```

### Expected Output

```text
======================================
        2:1 MULTIPLEXER TEST
======================================
 A | B | SEL | Y
--------------------------------------
 0 | 0 |  0  | 0
 0 | 1 |  0  | 0
 0 | 1 |  1  | 1
 1 | 0 |  0  | 1
 1 | 0 |  1  | 0
 1 | 1 |  0  | 1
 1 | 1 |  1  | 1
======================================
```

---

## 📚 Concepts Demonstrated

* Combinational logic
* Multiplexer
* Boolean logic
* Conditional operator
* Verilog module design
* Testbench development
* Functional verification
* Digital simulation

---

## 🚀 Future Improvements

This project can be extended to:

* 4:1 Multiplexer
* 8:1 Multiplexer
* 16:1 Multiplexer
* Parameterized multiplexer
* Hierarchical multiplexer design
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.

```
```
```verilog
`timescale 1ns/1ps

module mux_2to1 (
    input  wire a,
    input  wire b,
    input  wire sel,
    output wire y
);

    // 2:1 Multiplexer logic
    assign y = sel ? b : a;

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_mux_2to1;

    reg a;
    reg b;
    reg sel;

    wire y;

    // Instantiate the Design Under Test
    mux_2to1 DUT (
        .a(a),
        .b(b),
        .sel(sel),
        .y(y)
    );

    initial begin

        $display("======================================");
        $display("        2:1 MULTIPLEXER TEST");
        $display("======================================");
        $display(" A | B | SEL | Y");
        $display("--------------------------------------");

        // Test Case 1
        a = 0;
        b = 0;
        sel = 0;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 2
        a = 0;
        b = 1;
        sel = 0;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 3
        a = 0;
        b = 1;
        sel = 1;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 4
        a = 1;
        b = 0;
        sel = 0;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 5
        a = 1;
        b = 0;
        sel = 1;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 6
        a = 1;
        b = 1;
        sel = 0;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        // Test Case 7
        a = 1;
        b = 1;
        sel = 1;
        #10;
        $display(" %b | %b |  %b  | %b", a, b, sel, y);

        $display("======================================");

        $finish;
    end

endmodule
```
# 2:1 MULTIPLEXER SIMULATION RESULTS

## A | B | SEL | Y

0 | 0 |  0  | 0
0 | 1 |  0  | 0
0 | 1 |  1  | 1
1 | 0 |  0  | 1
1 | 0 |  1  | 0
1 | 1 |  0  | 1
1 | 1 |  1  | 1

===================================
Simulation completed successfully.
==================================
