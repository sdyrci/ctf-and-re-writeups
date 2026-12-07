# OverTheWire - Leviathan Level 2 -> Level 3

Inspecting the home directory reveals a 32-bit SUID binary named `printfile` owned by `leviathan3`. Tracing library calls with `ltrace ./printfile /etc/hosts` shows that the binary checks read permissions using `access()` on the full path argument, formats `/bin/cat %s` via `snprintf()`, and executes it unquoted through `system()`. By creating a symbolic link `./attempt` pointing to `/etc/leviathan_pass/leviathan3` alongside a real empty file named `"attempt file"` in `/tmp/sdyr_lev2`, running `~/printfile "/tmp/sdyr_lev2/attempt file"` passes the `access()` check while causing `system()` to split the argument on the space and print the `leviathan3` password[cite: 12, 13].

<img width="1912" height="547" alt="Screenshot From 2026-12-07 18-29-56" src="https://github.com/user-attachments/assets/4376837d-17e9-4e9a-8141-48ca8c661a63" />
<img width="1251" height="28" alt="Screenshot From 2026-12-07 18-28-57" src="https://github.com/user-attachments/assets/9cdadd7f-ee49-4a54-87b9-7fb6352c6aac" />
