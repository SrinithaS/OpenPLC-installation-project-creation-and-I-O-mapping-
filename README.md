# EX 1: OpenPLC Installation, Project Creation and I/O Mapping

## Aim
To install and explore OpenPLC, create a basic IEC 61131-3 project and verify digital input/output mapping.

## Learning Objectives
- Understand OpenPLC Editor and Runtime roles.
- Create a first Ladder Logic program.
- Map one physical or simulated input to one output.
- Observe the PLC scan/control cycle and test the program.

## Required Components / Software
- PC/laptop
- OpenPLC Editor and Runtime
- Push button or digital input
- LED or digital output indicator
- Optional PLC trainer / simulator

## Theory
OpenPLC is an open-source PLC environment intended for IEC 61131-3 programming.

A typical workflow is: create the control logic in the Editor, compile it, deploy to a Runtime target, start execution and monitor variables.

Modern OpenPLC Runtime v4 is a headless runtime controlled by the Editor.

For teaching, a Windows/Linux PC can be used as the soft-PLC target, while physical I/O can be added later.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| Input | `%IX0.0` / digital input | Push button / simulator input |
| Output | `%QX0.0` / digital output | LED / simulator output |
| Common | 0 V / GND | Reference as required by the hardware |

## Procedure
1. Install OpenPLC Editor and Runtime appropriate to the lab PC/target.
2. Create a new project and select Ladder Logic.
3. Create variables for one digital input and one digital output.
4. Assign the input and output locations according to the selected target.
5. Create a rung: START_INPUT -> OUTPUT.
6. Compile/build the project and download/run it on the Runtime target.
7. Toggle the input and verify that the output follows it.
8. Stop the PLC, change the rung to include a NOT/NC condition, rebuild and repeat.

## Program / Logic

Ladder logic representation for a simple mapped I/O test:

```text
%IX0.0                  %QX0.0
---[ ]-----------------------( )---
Test_Input               Test_LED
```

Typical variable declarations:

```iecst
Test_Input AT %IX0.0 : BOOL;
Test_LED   AT %QX0.0 : BOOL;
```

## Expected Output

| Input | Output |
|---|---|
| OFF | OFF |
| ON | ON |

The exact address syntax and target mapping are platform-dependent; use the I/O mapping shown by the selected OpenPLC target.

## Practical Implementation / Results

### 1. Ladder Logic Program Creation

The basic Ladder Logic rung was created in OpenPLC Editor by connecting a digital input contact to an output coil.
<img width="1913" height="998" alt="17305fab-2eac-48e0-942b-2c143d0c14b2" src="https://github.com/user-attachments/assets/e3579c35-4a35-4d4e-ab64-55390e69a9ed" />

### 2. PLC Program Execution

The program was executed, and the energized Ladder Logic rung was observed in the OpenPLC Editor.

<img width="1000" height="525" alt="download" src="https://github.com/user-attachments/assets/42d734d1-f375-496a-992e-9b7af1a396d8" />

### 3. Input Status Verification

The debugger was used to monitor the input variable during program execution. The input status was observed as TRUE.

<img width="1905" height="1006" alt="e92d7f8d-076a-484e-b44a-e0f80f38a27e" src="https://github.com/user-attachments/assets/dd989118-6ab6-4d82-9d08-06f9ed63f4ce" />


## Result
The student successfully creates, maps and tests a basic OpenPLC program.
