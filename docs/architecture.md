# Architecture Overview

## 1. Design overview

The project implements a 16-bit basic computer in Logisim Evolution. The circuit is divided into subcircuits so that the datapath, control logic, storage elements, and input/output components can be examined separately.

The main circuit connects these components to form the complete computer. The implementation file contains subcircuits for the ALU, accumulator, address and data registers, instruction register, program counter, temporary register, RAM, bus control, sequence counter, and input/output.

## 2. Datapath

### Arithmetic Logic Unit (ALU)

The ALU receives data from the computer's registers and produces a 16-bit result on `ALU_Out`. Its implementation includes a full-adder circuit and selection logic controlled by ALU operation signals. The ALU screenshot shows the operation-selection subcircuit and the individual data paths used to form the result.

### Accumulator (AC)

The accumulator is a 16-bit register connected to the ALU and internal data paths. Its subcircuit includes an adder path and selection logic for loading, incrementing, and clearing the register.

### Common bus

The internal bus provides a shared path for transferring data among the computer's registers and other components. Bus-control logic selects which component is allowed to place data on the bus, while individual register-control circuits determine when values are loaded.

## 3. Registers and memory

The circuit includes the following named registers:

| Register | Role |
|---|---|
| AR | Address Register |
| PC | Program Counter |
| DR | Data Register |
| AC | Accumulator |
| IR | Instruction Register |
| TR | Temporary Register |
| INPR | Input Register |
| OUTR | Output Register |

The RAM subcircuit is labeled **4096 × 16**, providing 4096 words of 16 bits each. The address and RAM control subcircuits coordinate access to memory.

## 4. Control and timing

The control section contains instruction/control logic, bus control, and a sequence-counter/timing circuit. These subcircuits generate and distribute the control signals used to coordinate register transfers and computer operations.

The circuit also contains flip-flop subcircuits for signals such as interrupt enable and input/output status. Their names in the implementation include `IEN_FF`, `E_FF`, `S_FF`, `FGI_FF`, and `FGO_FF`.

## 5. Input and output

The `INPR` and `OUTR` subcircuits provide the computer's input and output registers. The output path is connected to the internal bus and controlled through the corresponding output-control logic.

## 6. Implementation reference

The circuit is stored in `basic-computer.circ` and was saved using Logisim Evolution 3.8.0. The screenshots in the repository show the ALU/AC design and the wider collection of computer components.

This document describes the organization visible in the circuit. For exact signal behavior and instruction encodings, refer to the circuit itself and the test memory images rather than assuming a generic implementation.
