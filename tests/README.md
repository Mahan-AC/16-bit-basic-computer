# Test Programs and Results

The files in `programs/` are hexadecimal memory images intended to be loaded into the computer's RAM. Files in `results/` contain the corresponding saved memory-image output where one was included.

| Program | Purpose / operation represented by the file name | Result recorded |
|---|---|---|
| `12+18.txt` | Addition | `0x002A` (42) |
| `10Mul15.txt` | Multiplication | `0x0096` (150), visible in the saved memory dump |
| `123Mul321.txt` | Multiplication | `0x9A3B` (39483), visible in the saved result image |
| `aaafOR02fa.txt` | Bitwise OR | `0xAAFA` |
| `ffff+2.txt` | 16-bit addition / wraparound | `0x0001` |
| `shiftr.txt` | Right shift | `0x007F` |
| `Subtraction_image.txt` | Subtraction | `0x006A` |

## Loading a test

1. Open `basic-computer.circ` in Logisim Evolution.
2. Locate the RAM component in the main computer.
3. Use the memory component's load-image option to load a file from `programs/`.
4. Run the circuit according to its clock/control setup.
5. Compare the resulting memory contents or output-register value with the corresponding file in `results/`.

The result files are kept in the formats supplied with the project. Some are short raw images, while others are full addressed memory dumps.

## Scope and limitations

These are sample functional tests, not a complete verification suite. The table summarizes the result values visible in the supplied result files.
