# OverTheWire - Leviathan Level 0 -> Level 1

Listing hidden files in the home directory with `ls -la` reveals a `.backup` directory readable by the `leviathan0` group, which contains a large `bookmarks.html` file. Filtering this file using `grep "password" bookmarks.html` isolates a bookmark entry containing the note `the password for leviathan1 is [REDACTED]`, granting access to the next level.

<img width="722" height="314" alt="Screenshot From 2026-12-07 17-06-27" src="https://github.com/user-attachments/assets/6ce8eaff-8a13-4d81-8123-c4f877ae7d00" />
<img width="650" height="34" alt="Screenshot From 2026-12-07 17-06-49" src="https://github.com/user-attachments/assets/33a908c3-4fd7-4c5a-9b1c-4503f361aefe" />
