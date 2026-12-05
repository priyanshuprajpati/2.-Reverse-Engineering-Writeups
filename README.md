
<img width="959" height="539" alt="Screenshot 2026-12-05 230801" src="https://github.com/user-attachments/assets/164f1e49-6504-48b4-b5b8-eb037a3532ff" />



# B64crk - Crackmes.one Writeup

- **Challenge:**  https://crackmes.one/crackme/6b0173312c7537120cbe8c73
- **My Crackmes.one Profile:** https://crackmes.one/user/priyanshu
- **Platform:** Windows x64 (C++)
- **Tool:** Ghidra

---

## How I Solved It (Static Analysis)

I wanted to solve this binary completely statically in **Ghidra** without running it first.

### 1. Checking Imports
First, I opened `B64crk.exe` in Ghidra and checked the **Import Table**:
- Saw `LIBSTDC++-6.DLL` and `LIBGCC_S_SEH-1.DLL`, which told me it was compiled with MinGW/GCC (C++).
- No network or file-dropper APIs were present, just standard console functions along with `memcmp` and `strlen` from `MSVCRT.DLL`. So it's clearly comparing user input against a stored value.

### 2. Finding Strings & XREFs
Next, I checked **Defined Strings** in `.rdata` and noticed a few interesting lines right next to each other:
- `ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/` (Base64 alphabet at `0x14001b1f8`)
- `"Easy base64 !!!"` (`0x14001ba09`)
- `"Good job !!!"` (`0x14001ba1a`)
- `"Please try again"` (`0x14001ba28`)

I double-clicked on `"Good job !!!"` and followed its **XREF** (`0x140019a25`), which jumped straight into the main check function `FUN_140019620`.

### 3. Reading the Assembly & Decompiler (`FUN_140019620`)
Looking at the disassembly around `0x140019a08`, the program compares two buffers using `memcmp` and uses `JNZ` to jump to `"Please try again"` if they don't match:

```asm
140019a08: MOV  RDX, qword ptr [RSP + local_88]
140019a10: MOV  RCX, qword ptr [RSP + local_a8]
140019a18: CALL MSVCRT.DLL::memcmp
140019a1d: TEST EAX, EAX
140019a1f: JNZ  LAB_140019948
140019a25: LEA  RAX, [s_Good_job_!!!]
```

In the decompiler view, I saw how the target data is loaded: a loop (`lVar20` running 24 times, from `0` to `0x17`) reads 4-byte integers sequentially from `.data` starting at `0x14001a000`:

```c
uVar4 = (&DAT_14001a000)[lVar20];
```

### 4. Extracting the Flag from `.data` (`0x14001a000`)
I jumped to `0x14001a000` in the Listing view. Instead of a normal ASCII string, the author stored each character as a 4-byte integer (with `00 00 00` padding between characters), which is why the flag didn't show up directly in Defined Strings.

Reading the 24 hex bytes from `0x14001a000` to `0x14001a05c`:
```text
43 4D 4F 7B 41 41 79 5F 31 69 72 35 74 5F 40 31 67 30 72 69 74 68 6D 7D
```

Converting those hex values to ASCII gives the flag:
```text
CMO{AAy_1ir5t_@1g0rithm}
```

Submitted it on Crackmes.one and got the 100 points!
