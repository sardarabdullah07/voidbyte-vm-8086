# VoidByte VM

VoidByte VM is an interactive CPU simulator written entirely in 16-bit x86 assembly for DOS/emu8086. It implements a small virtual machine — an accumulator machine with its own 14-opcode bytecode instruction set — on top of a real 8086, and exposes the fetch/decode/execute cycle as a keyboard-driven, step-by-step experience. Instead of running a program to completion, you advance it one stage at a time and watch the opcode being read, the decoder explaining what the instruction will do, and the ALU, memory, flags, and call stack changing in response. Four built-in demo programs cover arithmetic, memory addressing, conditional loops, and subroutine calls.

---

## VM Architecture

Two machines run at once: the physical 8086 executes the assembly, and the assembly simulates a virtual accumulator CPU that executes bytecode. The virtual state maps onto the host as follows.

| Virtual component | Host implementation | Notes |
|---|---|---|
| `ACC` (accumulator) | `vm_acc` word variable, loaded into `AX` during execute | Canonical storage; `AX` is clobbered by DOS output calls, so `vm_acc` is the source of truth |
| `PC` (program counter) | `SI` register | Byte offset into the loaded bytecode, always even |
| `SP` (stack pointer) | `vm_sp` byte variable | Starts at 18, grows downward in steps of 2 |
| `FLAGS` | `vm_flags` byte variable | bit 0 = ZF (zero), bit 1 = SF (sign) |
| Data memory | `vm_memory` — 256 bytes | Zeroed on reset; addressed 00h–FFh |
| Call stack | `vm_stack` — 20 bytes | Software stack, holds 16-bit return addresses (9 frames max) |
| Program store | `prog_base` / `prog_len` | Points at the currently selected demo program |

**Instruction format.** Every instruction is exactly 2 bytes: one opcode byte followed by one operand byte. `PC` therefore advances by 2 per instruction, and jump/call operands are given as *instruction numbers*, which the VM multiplies by 2 to obtain the byte offset.

**Flags.** `update_flags` sets ZF when the result is zero and SF when bit 15 of the result is set. `CMP` sets flags directly without touching `ACC`.

**Dispatch.** Execution uses a jump table indexed by `opcode * 2` (`jump_table`), so dispatch is O(1). Decoding uses a separate linear-searched Instruction Descriptor Table (`idt`) holding, per opcode, a 6-character mnemonic and a category byte (0 = Data, 1 = Arithmetic, 2 = Control, 3 = I/O, 4 = System). Opcodes above 0Dh raise an unknown-opcode error and halt the VM.

### Instruction set

| Opcode | Mnemonic | Operand role | Effect |
|---|---|---|---|
| `00h` | `HALT` | unused | Stops the VM and prints the end-of-program summary |
| `01h` | `LOAD n` | immediate | `ACC = n` |
| `02h` | `STORE n` | address | `MEM[n] = ACC` |
| `03h` | `FETCH n` | address | `ACC = MEM[n]` (zero-extended) |
| `04h` | `ADD n` | immediate | `ACC = ACC + n` |
| `05h` | `SUB n` | immediate | `ACC = ACC - n` |
| `06h` | `MUL n` | immediate | `ACC = ACC * n` (via `IMUL`, low word kept) |
| `07h` | `JMP n` | target instr# | `PC = n * 2` |
| `08h` | `JZ n` | target instr# | `PC = n * 2` if ZF = 1, else fall through |
| `09h` | `JNZ n` | target instr# | `PC = n * 2` if ZF = 0, else fall through |
| `0Ah` | `PRINT` | unused | Outputs `ACC` as decimal |
| `0Bh` | `CALL n` | target instr# | Pushes `PC + 2` onto the software stack, then `PC = n * 2` |
| `0Ch` | `RET` | unused | Pops the return address and restores `PC` |
| `0Dh` | `CMP n` | immediate | Compares `ACC` with `n`, sets ZF/SF only |

`CALL` reports a stack overflow (and halts) when fewer than 2 bytes remain; `RET` reports a stack underflow (and halts) when the stack is empty.

---

## Features

- **Stage-by-stage execution.** Fetch, Decode, and Execute are separate, individually triggered operations, or can be run together as one full cycle.
- **Verbose fetch.** Shows the current `PC`, and the opcode and operand bytes read from `byte[PC]` and `byte[PC+1]` in hex.
- **Explanatory decoder.** Prints the opcode, mnemonic, instruction category, operand value, the *role* of that operand (immediate / address / target instruction number / unused), and a plain-English "Will do" description such as `ACC = MEM[operand]`.
- **Visible ALU.** `ADD`, `SUB`, and `MUL` print the full operation as `operand = operand ... result`.
- **Trace mode.** Toggleable. After each execute, prints the cycle number, `ACC` before → after, `PC` before → after, and the resulting ZF and SF.
- **State inspectors.** On-demand dumps of registers (`ACC`, `PC`, `SP`, ZF, SF, trace state), the first 16 bytes of VM memory in hex, and the software call stack decoded into return instruction numbers.
- **Program listing.** The loaded bytecode is printed as an instruction/opcode/operand table before execution starts.
- **Memory and stack narration.** `STORE`/`FETCH` show `MEM[addr] : old -> new`; `CALL`/`RET` show the stack pointer moving and the return address being saved or restored.
- **End-of-program summary.** On `HALT`: instruction count, final `ACC`, final `PC`, and `MEM[0..3]`.
- **User-injected seed value.** The operand of each program's first `LOAD` is patched with a value you enter (1–9), so the same program produces different results per run.
- **Reset without restart.** Clears memory, stack, flags, `PC`, and `ACC`, and re-injects the seed value.

---

## File guide

| File | Role |
|---|---|
| **`voidbyte_vm final_updated.asm`** | **Definitive build — assemble this one.** Complete, self-contained single-file program: VM core, UI, and display layer. |
| `voidbyte_vm finall.asm` | Earlier complete single-file build. Superseded by `final_updated`. |
| `voidbyte_module1_core.asm` | Modular component — VM state, jump table, demo programs, fetch/decode/execute stages, all instruction handlers, `reset_vm`, `update_flags`. |
| `voidbyte_module2_ui.asm` | Modular component — `.model`/`.stack` directives, the `PRT` macro, menu strings, program entry point (`start`), program selection, seed-value injection, key dispatch. |
| `voidbyte_module3_display.asm` | Modular component — the IDT, instruction descriptions, all display strings, register/memory/stack dumps, formatting helpers (`print_num`, `print_hex_byte`), and the closing `end start`. |

**Which file to assemble:** use `voidbyte_vm final_updated.asm`. It is the newest and most correct build. Compared with `voidbyte_vm finall.asm` it adds accumulator restores in the `JMP`, `JZ`, `JNZ`, `CALL`, `RET`, and `HALT` handlers (so `ACC` is no longer corrupted by output routines that clobber `AX`), prompts for a starting value for the subroutine demo as well, and replaces the ANSI `ESC[2J` screen clear with plain newlines for emulators that do not interpret ANSI escapes.

The three `voidbyte_module*.asm` files are a presentational split of the same program into core / UI / display layers, kept for readability and study. They are **not** three independently assemblable programs — each is a fragment. Assembling them requires concatenating them in dependency order (**module 2, then module 1, then module 3**), because module 2 supplies `.model small`, `.stack`, and the `PRT` macro that module 1 depends on, while module 3 supplies the terminating `end start`. They also predate the accumulator fixes in the final builds.

---

## Prerequisites

- A MASM-compatible assembler and linker. The source uses Microsoft/Borland simplified-segment syntax — `.model small`, `.stack 200h`, `.data`, `.code`, `PROC`/`ENDP`, `MACRO`/`ENDM`, `OFFSET`, `DUP`, `EQU`, `mov ax, @data`, and `end start` — so **MASM (`ML.EXE`) or TASM** is required. It will **not** assemble under NASM without a rewrite.
- A 16-bit execution environment: **emu8086** (which the program is written for and names in its banner) or **DOSBox**. The output is a 16-bit DOS `.EXE` and will not run natively on 64-bit Windows, Linux, or macOS.
- Output is via DOS `INT 21h` services (`AH=09h` string print, `AH=02h` character print, `AH=07h` unbuffered key read, `AH=4Ch` exit), so a DOS environment is mandatory.

---

## Assembling and running

### emu8086 (simplest path)

1. Open `voidbyte_vm final_updated.asm` in emu8086.
2. Click **Compile**, then **Run**. emu8086 assembles the simplified-segment source directly and opens its own console for the program's I/O.

### MASM under DOSBox

```
ml /c "voidbyte_vm final_updated.asm"
link voidbyte.obj,voidbyte.exe,,,
voidbyte.exe
```

Or, in one step with MASM 6.x:

```
ml /Fe voidbyte.exe "voidbyte_vm final_updated.asm"
voidbyte.exe
```

### TASM under DOSBox

```
tasm "voidbyte_vm final_updated.asm"
tlink voidbyte.obj
voidbyte.exe
```

Note: the filename contains a space, which 16-bit DOS tools do not accept. Rename it (for example to `VOIDBYTE.ASM`) before assembling inside DOSBox, or mount the directory and use the 8.3 short name.

The program links as a `.EXE` (simplified segments with `mov ax, @data` and a 200h-byte stack), not a `.COM`.

---

## Usage

On launch you get the program selection menu:

| Key | Program |
|---|---|
| `1` | **Arithmetic** — `LOAD ADD SUB MUL PRINT` |
| `2` | **Memory** — `LOAD STORE FETCH ADD` |
| `3` | **Loop** — `SUB`/`JNZ` countdown |
| `4` | **Subroutine** — `CALL`/`RET` demo |
| `Q` | Quit |

You are then prompted for a starting value (1–9), which is patched into the operand of the program's first `LOAD`. The bytecode listing is printed, and the execution menu takes over:

| Key | Action |
|---|---|
| `F` | Fetch the next instruction |
| `D` | Decode the fetched instruction |
| `E` | Execute the decoded instruction |
| `A` | Auto — run fetch, decode, and execute in one go |
| `R` | Show registers (`ACC`, `PC`, `SP`, ZF, SF, trace state) |
| `M` | Dump `MEM[00h–0Fh]` in hex |
| `S` | Show the software call stack |
| `T` | Toggle trace mode |
| `X` | Reset the VM and reload the program |
| `Q` | Return to the program selection menu |

Keys are case-insensitive. `D` and `E` require a preceding `F`; once the VM has halted, only `X` (reset) or `Q` will proceed.

### Sample program

The subroutine demo (`prog4`) is the most illustrative of the four. Its bytecode:

```
#0:  01 07    LOAD  7       ; ACC = 7   (operand replaced by your input)
#1:  0B 06    CALL  6       ; push return addr (#2), jump to instruction #6
#2:  0A 00    PRINT         ; output ACC
#3:  0B 06    CALL  6       ; call the subroutine again
#4:  0A 00    PRINT         ; output ACC
#5:  00 00    HALT
#6:  06 02    MUL   2       ; subroutine: ACC = ACC * 2
#7:  0C 00    RET           ; pop return addr, resume caller
```

With the default input of 7 this prints `14`, then `28`. Pressing `S` between the two calls shows the return address held on the software stack; `R` shows `ACC` doubling and `SP` moving from 18 down to 16 and back.

The other demos: `prog1` performs `n + 3 - 1 * 2`; `prog2` stores two values into `MEM[0]` and `MEM[1]`, fetches and adds them back to reach 30; `prog3` counts down from `n` to 0 in memory using `SUB` and `JNZ`, printing each step and exercising the zero flag.
