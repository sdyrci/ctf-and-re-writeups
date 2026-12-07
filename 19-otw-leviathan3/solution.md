# OverTheWire - Leviathan Level 3 -> Level 4

Checking the home directory reveals a 32-bit SUID binary named `level3` owned by `leviathan4`. While `readelf -p .rodata ./level3` shows the prompt and shell strings without exposing the password in plaintext, tracing library calls with `ltrace ./level3` reveals a decoy `strcmp("h0no33", "kakaka")` followed by `strcmp("231\n", "snlprintf\n")` right after reading user input via `fgets()`. Running `./level3` directly without `ltrace` (to preserve SUID privileges) and entering `snlprintf` spawns a `/bin/sh` shell with `uid=12004(leviathan4)` permissions, allowing us to read `/etc/leviathan_pass/leviathan4`.

<img width="1912" height="344" alt="Screenshot From 2026-12-07 18-42-55" src="https://github.com/user-attachments/assets/3178d368-7379-45b1-b55b-742cb9593123" />
<img width="1912" height="369" alt="Screenshot From 2026-12-07 18-45-13" src="https://github.com/user-attachments/assets/3aa8ceaa-87b6-4dac-8972-26470a21c92a" />
<img width="1912" height="119" alt="Screenshot From 2026-12-07 18-45-37" src="https://github.com/user-attachments/assets/5f9d42f7-0dd3-432e-95ed-f4c83231479c" />
