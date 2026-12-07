# OverTheWire - Leviathan Level 6 -> Level 7

Inspecting the home directory reveals a 32-bit SUID binary named `leviathan6` owned by `leviathan7`. Both `readelf -p .rodata leviathan6` and `ltrace ./leviathan6` show that the program expects a 4-digit code as a command-line argument and converts it into an integer via `atoi()` before validating it. Brute-forcing all 4-digit combinations using a Bash loop (`for i in {0000..9999}; do ./leviathan6 $i; done`) hits the valid PIN (`7123`), spawning a `/bin/sh` shell with `leviathan7` privileges to read `/etc/leviathan_pass/leviathan7`.

<img width="1920" height="422" alt="Screenshot From 2026-12-07 19-34-05" src="https://github.com/user-attachments/assets/5e053ddc-8763-4e55-a9cb-e8b533881c7e" />
<img width="1920" height="110" alt="Screenshot From 2026-12-07 19-34-25" src="https://github.com/user-attachments/assets/2d0febdb-6dfb-4654-a3cf-a70d18197ee1" />
<img width="1920" height="33" alt="Screenshot From 2026-12-07 19-34-34" src="https://github.com/user-attachments/assets/766ba0e7-be7f-4cfa-8774-b6c7bc957290" />
