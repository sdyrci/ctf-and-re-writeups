# OverTheWire - Leviathan Level 5 -> Level 6

Checking the home directory reveals a 32-bit SUID binary named `leviathan5` owned by `leviathan6`[cite: 11]. Both `readelf -p .rodata ./leviathan5` and `ltrace ./leviathan5` show that the program attempts to open `/tmp/file.log` with `fopen("/tmp/file.log", "r")` and exits when the file is missing[cite: 11, 12]. Creating a symbolic link at `/tmp/file.log` pointing to `/etc/leviathan_pass/leviathan6` (`ln -s /etc/leviathan_pass/leviathan6 /tmp/file.log`) and running `./leviathan5` causes the SUID binary to follow the symlink and print the `leviathan6` password.

<img width="1920" height="401" alt="Screenshot From 2026-12-07 19-20-51" src="https://github.com/user-attachments/assets/7c421b91-7cc2-49ac-8691-f2cd52f11d4d" />
<img width="1920" height="290" alt="Screenshot From 2026-12-07 19-21-04" src="https://github.com/user-attachments/assets/369dc3ff-e65f-47cd-a58a-96a56b89fd3a" />
<img width="1920" height="50" alt="Screenshot From 2026-12-07 19-22-12" src="https://github.com/user-attachments/assets/f7726d30-aaf4-474c-a7ce-6276bcfb92a3" />

