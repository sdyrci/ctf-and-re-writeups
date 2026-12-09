## Overview
- **Binary:** `ZEXORv1_wayland` (x86-64 ELF, GTK3 GUI)
- **Tools:** IDA, GDB (`pwndbg`), `strings`, `file`

## Analysis
- **Callback Isolation:** Instead of stepping through the `gtk_main` event loop, inspecting symbols and cross-references (`xrefs`) leads directly to `btn_clicked` at `0x1345`.
- **Input & Branching:** Inside `btn_clicked`, user input is read from `input_box` via `gtk_entry_get_text` and passed to `valid(char const*)` (`0x1319`), branching either to `"Congrats! You actually did it!"` or jumping to `loc_1460` (`"Wrong key dude. Keep trying! (no cheatin'..."`).
- **Validation Logic:** Reversing `valid()` reveals a byte-by-byte XOR transformation against an embedded target buffer in `.rodata`.

## Solution
Extracting the target bytes from `.rodata` and applying the inverse XOR mask reconstructs the valid ASCII key without patching the binary.
