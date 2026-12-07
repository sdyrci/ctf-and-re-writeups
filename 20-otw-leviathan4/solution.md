# OverTheWire - Leviathan Level 4 -> Level 5

Inspecting the home directory reveals a hidden `.trash` directory containing a 32-bit SUID binary named `bin` owned by `leviathan5`. Both `readelf -p .rodata .trash/bin` and `ltrace .trash/bin` indicate that the binary reads `/etc/leviathan_pass/leviathan5` via `fopen()`, which fails under `ltrace` due to dropped SUID privileges. Running `.trash/bin` directly outputs the password as 8-bit binary strings, which can be decoded into ASCII text by piping the output into Perl (`perl -lape '$_=pack"(B8)*",@F'`).

<img width="1912" height="180" alt="Screenshot From 2026-12-07 18-55-28" src="https://github.com/user-attachments/assets/02b5baf1-a283-4692-8d53-aadce4a7f467" />
<img width="1149" height="105" alt="Screenshot From 2026-12-07 18-55-48" src="https://github.com/user-attachments/assets/c2c6a797-c490-458e-a6f3-a0fb3dc91148" />
<img width="1201" height="310" alt="Screenshot From 2026-12-07 18-56-17" src="https://github.com/user-attachments/assets/59ef5020-9127-4791-b78b-d11834c209cc" />
