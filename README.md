# Programs writen in TOY-16 ASM
### Abdur Rehman 33607

### Programs

| File                  | Description                                                              |
|------------------------|---------------------------------------------------------------------------|
| [`add_float.toy`](./add_float.toy)         | Takes 2 16-bit floating point values and adds them.                      |
| [`frac_to_float.toy`](./frac_to_float.toy) | Takes a numerator and denominator, divides them, and stores the value as a 16-bit float. |
| [`conversion.toy`](./conversion.toy)       | Converts a signed 16-bit integer to a 16-bit float.                      |

### TOY REFERENCE CARD

#### Instruction Formats

##### | . . . . | . . . . | . . . . | . . . .|
##### Format RR: | opcode  |    d    |    s    |    t   |  (0-6, A-B)
##### Format A:  | opcode  |    d    |       addr       |  (7-9, C-F)

## Arithmetic and Logical Operations

| Opcode | Instruction  | Effect                  |
|--------|--------------|--------------------------|
| 1      | add          | `R[d] <- R[s] + R[t]`   |
| 2      | subtract     | `R[d] <- R[s] - R[t]`   |
| 3      | and          | `R[d] <- R[s] & R[t]`   |
| 4      | xor          | `R[d] <- R[s] ^ R[t]`   |
| 5      | shift left   | `R[d] <- R[s] << R[t]`  |
| 6      | shift right  | `R[d] <- R[s] >> R[t]`  |

## Transfer Between Registers and Memory

| Opcode | Instruction     | Effect               |
|--------|-----------------|------------------------|
| 7      | load address    | `R[d] <- addr`        |
| 8      | load            | `R[d] <- M[addr]`     |
| 9      | store           | `M[addr] <- R[d]`     |
| A      | load indirect   | `R[d] <- M[R[t]]`     |
| B      | store indirect  | `M[R[t]] <- R[d]`     |

## Control

| Opcode | Instruction      | Effect                              |
|--------|------------------|--------------------------------------|
| 0      | halt             | halt                                 |
| C      | branch zero      | `if (R[d] == 0) PC <- addr`         |
| D      | branch positive  | `if (R[d] > 0) PC <- addr`          |
| E      | jump register    | `PC <- R[d]`                        |
| F      | jump and link    | `R[d] <- PC; PC <- addr`            |

## Notes

- Register 0 always reads 0.
- Loads from `M[FF]` come from stdin.
- Stores to `M[FF]` go to stdout.
- 16-bit registers (using two's complement arithmetic)
- 16-bit memory locations
- 8-bit program counter
