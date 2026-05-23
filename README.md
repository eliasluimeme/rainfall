# 42-Rainfall

An exploration of binary exploitation, reverse engineering, and privilege escalation in a 32-bit Linux environment.

## 🌧️ About The Project

**Rainfall** is an intermediate-level system security project from the 42 curriculum. The goal is to traverse through 14 distinct levels (10 standard levels and 4 bonus challenges) by discovering and exploiting vulnerabilities in provided C and C++ binaries.

Each stage provides a `setuid` binary. By exploiting it, you execute code with the privileges of the next user in line, ultimately retrieving the password (the "flag") to log in and advance to the next level.

## 🧠 Concepts Covered

This repository contains detailed walkthroughs for every single challenge, thoroughly documenting the thought process, dynamic/static analysis, and exploit development. The challenges cover a wide spectrum of classic vulnerabilities:

- **Stack-based Buffer Overflows:** Smashing the stack to hijack the Instruction Pointer (EIP).
- **Heap-based Exploitation:** Overwriting adjacent heap metadata, struct pointers, and C++ Virtual Method Tables (vtables).
- **Format String Vulnerabilities:** Abusing `printf` primitives for arbitrary read and write operations, including Global Offset Table (GOT) hijacking.
- **Integer Overflows:** Bypassing validation checks through signed arithmetic wrapping.
- **Return-to-libc (ret2libc):** Reusing standard library functions like `system()` without needing to inject custom shellcode.
- **Logic Bugs:** Discovering and weaponizing subtle programming flaws, such as unsafe null-byte injections.

## 📁 Repository Structure

The project is divided into directories for each level. Inside each directory, you will find:
- `walkthrough`: A comprehensive, step-by-step markdown document explaining the vulnerability, the analysis phase, and the final working exploit.
- `source` (or `source.c`): The decompiled or reversed C/C++ source code of the vulnerable binary.
- `flag`: The password for the current or next level.

```text
.
├── level0/
├── level1/
├── ...
├── level9/
├── bonus0/
├── bonus1/
├── bonus2/
└── bonus3/
```

## 🛠️ Tools Used

- **GDB & PEDA / pwndbg:** For dynamic analysis, stepping through execution, and inspecting memory state.
- **Objdump & Checksec:** For static assembly analysis and auditing binary protections (NX, RELRO, PIE, Canaries).
- **Ltrace:** For observing library calls in real-time.
- **Dogbolt / Hex-Rays:** For decompiling x86 assembly back into legible C/C++ pseudocode.

## ⚠️ Disclaimer

This repository is for educational purposes only. The techniques demonstrated here are intended to help developers understand secure coding practices by exploring how memory corruption and logic vulnerabilities work in a controlled, academic environment.