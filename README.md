# 16-bit Basic Computer

A 16-bit basic computer designed and implemented in **Logisim Evolution**.

This repository contains the Logisim circuit, component-level screenshots, and sample memory-image test programs with their available execution outputs. The implementation is organized as interconnected subcircuits for the datapath, registers, memory, control logic, and input/output.

## Overview

The computer uses a 16-bit datapath and includes:

- An arithmetic logic unit (ALU) and accumulator (AC).
- General-purpose and control registers, including AR, DR, IR, TR, and PC.
- A common internal bus for transferring data between components.
- Control logic and a sequence counter/timing circuit for coordinating operations.
- A 4096 × 16 RAM module.
- Input and output registers (INPR and OUTR).
- Flip-flop circuits for status and interrupt-related signals.

The circuit file is `basic-computer.circ`. It was created with Logisim Evolution 3.8.0.

## Circuit screenshots

### ALU and accumulator

![ALU and AC](imgs/alu-and-ac.png)

### Computer components

![Computer components](imgs/computer-components.png)

## Repository structure

```text
.
├── basic-computer.circ
├── docs/
│   └── architecture.md
├── imgs/
│   ├── alu-and-ac.png
│   └── computer-components.png
├── tests/
│   ├── programs/
│   └── results/
├── LICENSE
└── README.md
```

## Running the circuit

1. Install [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution).
2. Open `basic-computer.circ`.
3. Select the `main` circuit to view the complete computer.
4. Use the RAM component's memory-image loading feature to load one of the files in `tests/programs/`.
5. Run the circuit using the clock and control inputs provided by the design. Follow the relevant test's expected behavior in `tests/README.md`.

The test files use Logisim's hexadecimal memory-image format. The exact interaction sequence may depend on the state of the circuit and the test being run.

## Tests

Sample programs and the corresponding result files available in this repository are stored under `tests/`. The test descriptions and observed result values are summarized in [`tests/README.md`](tests/README.md).

The test programs are provided as `.txt` memory images. Result files are retained in their original memory-image formats, including full memory dumps where available.

## Documentation

See [`docs/architecture.md`](docs/architecture.md) for a component-level overview of the implementation.

## Notes

- This is an educational project implemented as a Logisim Evolution circuit.
- The circuit structure and screenshots in this repository are from this implementation.
- The sample programs and outputs document the tests included with this project. They are not intended to be a complete formal verification suite.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
