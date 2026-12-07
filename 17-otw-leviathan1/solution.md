# OverTheWire - Leviathan Level 1 -> Level 2

Listing the home directory with `ls -la` reveals a 32-bit SUID binary named `check` owned by `leviathan2`. Inspecting its `.rodata` section via `readelf` indicates that the program prompts for a password and executes `/bin/sh` upon success, while tracing library calls with `ltrace ./check` reveals a `strcmp` check comparing the first three input characters against the hardcoded password `[REDACTED]`. Running `./check` directly without a debugger and entering `[REDACTED]` spawns a shell with `leviathan2` privileges (`uid=12002`), allowing us to read the next level's password from `/etc/leviathan_pass/leviathan2`.

<img width="1920" height="356" alt="Screenshot From 2026-12-07 17-37-57" src="https://github.com/user-attachments/assets/64e60c54-41ef-48eb-b824-ed83f5e92606" />
<img width="1251" height="226" alt="Screenshot From 2026-12-07 17-48-25" src="https://github.com/user-attachments/assets/5d35fd4e-56f7-448e-994a-dc189b8e981d" />
<img width="1259" height="87" alt="Screenshot From 2026-12-07 17-48-10" src="https://github.com/user-attachments/assets/ec0022b1-bcd6-4a15-ba0d-61d5e004519e" />
<img width="1251" height="28" alt="Screenshot From 2026-12-07 18-08-33" src="https://github.com/user-attachments/assets/f7e825af-e689-4f7e-8d96-cdcb408269f9" />
