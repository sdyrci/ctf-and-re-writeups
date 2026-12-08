<div align="center">

# 🔍 CTF & Reverse Engineering Write-ups

**Taking binaries apart to understand how they really work.**

<picture><img alt="GDB" src="https://img.shields.io/badge/GDB-Debugging-A42E2B?style=for-the-badge"></picture>
<picture><img alt="radare2" src="https://img.shields.io/badge/radare2-Disassembly-2B2B2B?style=for-the-badge"></picture>
<picture><img alt="Focus" src="https://img.shields.io/badge/Focus-Reverse_Engineering-1F6FEB?style=for-the-badge"></picture>

</div>

---

A growing archive of my solutions and notes for CrackMe binaries, CTF challenges, and wargames.

## Workflow

My general toolkit, from first look to solution. Not every challenge needs every tool.

```mermaid
flowchart LR
    A[Triage<br/>file] --> B[Recon<br/>strings]
    B -.-> C[Static analysis<br/>radare2]
    C -.-> D[Dynamic analysis<br/>gdb]
    D --> E[Solution &<br/>write-up]
```

## Contents

### CrackMe & Reverse Engineering

| #  | Challenge | Write-up |
|----|-----------|----------|
| 01 | thefirsttest | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/01-thefirsttest) |
| 02 | nasm_crack | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/02-nasm_crack) |
| 03 | easyAF | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/03-easyAF) |
| 04 | crackme0x00 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/04-crackme0x00) |
| 05 | crackme0x01 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/05-crackme0x01) |
| 06 | crackme0x02 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/06-crackme0x02) |
| 07 | crackme0x03 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/07-crackme0x03) |
| 08 | crackme0x04 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/08-crackme0x04) |
| 09 | crackme0x05 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/09-crackme0x05) |
| 10 | crackme0x06 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/10-crackme0x06) |
| 11 | crackme0x07 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/11-crackme0x07) |
| 12 | crackme0x08 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/12-crackme0x08) |
| 13 | crackme0x09 | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/13-crackme0x09) |
| 14 | passguess | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/14-passguess) |
| 15 | blah | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/15-blah) |

### Wargames

| Series | Description | Write-ups |
|--------|-------------|-----------|
| Phoenix | Solution walkthroughs | [View](https://github.com/sdyrci/ctf-and-re-writeups/tree/main/phoenix) |

## Tools Used

| Tool | Purpose |
|------|---------|
| `file` | Identifying file type and architecture |
| `strings` | Extracting printable strings from binaries |
| `radare2` | Disassembly and binary analysis |
| `gdb` | Dynamic analysis and debugging |

## Disclaimer

All write-ups in this repository are shared strictly for educational purposes. Apply these techniques only to software and systems you own or have explicit permission to test.

**Spoiler warning:** These write-ups contain full solutions. Try solving each challenge on your own first.
