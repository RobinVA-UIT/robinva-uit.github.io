---
title: Wannagame Freshman 2026 - Reverse Engineering  # Tên bài viết sẽ hiện to đùng
date: 2026-12-13 08:48:00 +0700      # Thời gian đăng (Quan trọng: +0700 là giờ VN)
categories: [CTF, Tournaments, Wannagame Freshman 2026, Reverse Engineering]         # Danh mục lớn, danh mục con
tags: [ctf, reverse engineering]     # Tag để tìm kiếm (viết thường)
author: RobinVA
math: true
---

# Wannagame Freshman 2026 - Reverse Engineering 

Writeup's author: Lương Công Tiến Sơn - 25521594

Team: UIT-B4dWr1t3.G00dByt3

---

## gdb is free bro !!

Author: `devobass`, `vtnam`

### Description

do you know how to use gdb ?

### Artfact(s)

[Here](https://github.com/RobinVA-UIT/robinva-uit.github.io/tree/main/assets/artifacts/WannagameFreshman2026/rev/gdb_is_free_bro)

### Tool(s) used:

- Ghidra

- GDB (with pwndbg plugin)

### Analysis

We need to enter our flag first:

![prompt](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_1.jpg)

Let's jump into `compare` function:

![compare](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_2.jpg)

Rewrite the function:

```c

undefined4 compare(undefined8 flag_arr,char *input)
{
	size_t len = strlen(input);

	if(len == 0x33){
		for(int i = 0; i < 0x34; ++i){
			char c = decrypt_at_offset(flag_arr, i);

			if(c != input[i]){
				return 1;
			}
		}
	}
	else return 1;

	return 0;
}
```

Our input string must have the length of 0x33 = 51 bytes.

It takes a character returned from `decrypt_at_offset`, then compare to ours.

=> Our goal is to set a breakpoint where this function returns.

Have a look at its assembly code:

```asm
00101b57 48 8b 7d f0     MOV        RDI,qword ptr [RBP + local_18]
00101b5b 48 8b 75 e0     MOV        RSI,qword ptr [RBP + local_28]
00101b5f e8 0c f6        CALL       decrypt_at_offset                                undefined decrypt_at_offset()
         ff ff
00101b64 88 45 df        MOV        byte ptr [RBP + local_29],AL

```

The return value will be set in `$rax` (x64), so we break right after the `CALL` command, at 0x00101b64. However, the program seems to
read only `$al` (the lowest 1-byte part of `$rax`), we do not need to read `$rax`, but only `$al`

To debug and set breakpoint, we need to know the base address of the binary on Ghidra and on RAM (using pwndbg).

- Ghidra:

![base_ghidra](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_4.jpg)

The base address in Ghidra is 0x100000.

- RAM:

![base_pwndbg](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_3.jpg)

The base adddress on RAM is 0x555555554000 

Calculate the offset from the command to the base in Ghidra:

$$0x00101b64 - 0x100000 = 0x1b64$$

So the command address on RAM will be:

$$0x555555554000 + 0x1b64 = 0x555555555b64$$

Enter this in pwndbg:

```bash
pwndbg> b*0x555555555b64
```

Enter `c` (continue). Then, when the program asks you to enter the flag, enter a bunch of random characters, as long as it has 51 bytes of length.

![gdb_break1](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_5.jpg)

After the debugger breaks, read `$al` using `printf "%c\n", $al`:

![read_al1](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_6.jpg)

Enter `c` again. If your character at `i` is correct, the checking loop continues; else, it breaks. 

After each loop, use `printf "%c\n", $al` to read the next character of the flag.
Keep doing it until you complete the flag.

### Result

![gdb_res](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_flag.jpg)

![gdb_submit](/assets/img/CTF_tournament/WannagameFreshman2026/gdb_submit.jpg)

---

## EzRev

Author: `ryou`

### Description 

Download the challenge at /chall and submit your answer at /submit. A tick is 30 seconds long, but what changes between ticks?

### Artifact(s)

[Here](https://github.com/RobinVA-UIT/robinva-uit.github.io/tree/main/assets/artifacts/WannagameFreshman2026/rev/ezrev)

### Tool(s) used:

- Ghidra

- curl

### Analysis

Download the binary:

```bash
curl -o chall <ip:port>/chall
```

- `-o <file>`: Write output to file instead of stdout. [Source](https://www.warp.dev/terminus/curl-post-request)

<br>

Firstly, the program prompts us to enter a 128-byte-length password in `local_88`. However, the correct password length is 32 bytes.

![prompt](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_1.jpg)

![wrong_length](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_2.jpg)


`local_88` must be an array of chars here, but the decompiler did not recognize it:

![wrong_array_decompiler](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_3.jpg)

So I changed the data type to `byte[32]`, and renamed it.

![rename_input](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_4.jpg)

Okay, let's come to the main logic. Here it copies every single byte of our input into a kind of buffer. 

![copy_input](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_5.jpg)

Then it performs a do-while loop:

![do-while_1](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_6.jpg)

![do-while_2](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_7.jpg)

![do-while_3](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_8.jpg)

Its stop condition is when `pcVar6` reaches 0x1020fe. After each loop, `pcVar6` is added two more bytes:

![stop_cond_and_pcVar6_addition](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_9.jpg)

But what `pcVar6` actually has before our loop begins? Have a look back there:

![pcVar6](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_10.jpg)

It is assigned the address of a global variable (correct me if I'm wrong) named `ops`. Let's go have a look:

![ops](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_11.jpg)

A bunch of nonsense bytes. I have no idea what they are used for. Maybe we have to dig in further inside the loop.

Right at the beginning of the do-while loop, `cVar1` is assigned the value at `pcVar6`, and `bVar2` has the value right next to `cVar1`.

![assign_ops](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_12.jpg)

After that, there are three branches of condition below.

1. `cVar1 == '\x02'` (I don't know what `\x` means here)

![cvar=02](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_13.jpg)

Here it performs addition on our input bytes (in the buffer), with `bVar2`.

Consider this as `input_str[i] += bVar2`.

2. `cVar1 == '\x01'`

![cvar=01](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_14.jpg)

This branch performs XOR operation.

=> `input_str[i] ^= bVar2`

3. `cVar1 == '\x03'`

![cvar=03](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_15.jpg)

The last branch performs subtraction.

=> `input_str[i] -= bVar2`

<br>

So basically, `cVar1` a.k.a `pcVar6[0]` is the factor that determines the type of operation being used, and `bVar2` a.k.a `pcVar6[1]` is 
the operand.

=> `ops` is probably an array of operator-operand pairs.

```cpp
struct ops {
    uint8_t type;
    uint8_t operand;
};
```

I choose `uint8_t` here, because the operation may make our input bytes negative, which may lead to unprintable characters.

The `ops`'s starting address is at 0x1020a0 (according to Ghidra and my binary):

![ops_beginning_addr](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_16.jpg)

The loop ends when `pcVar6` reaches 0x1020fe, as mentioned earlier. Let's come to this address:

![error_0x1020fe](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_17.jpg)

Uh oh, seems like the address here is not valid. Let's step back a hex (0x1020fd) to see the last address that `pcVar6` could have:

![0x1020fd](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_18.jpg)

This address still have data, so it is a valid address.

Let's do some maths:

- `ops` begins at 0x1020a0 = 1056928;

- The loop concludes at 0x1020fe = 1057022;

$$1057022 - 1056928 = 94$$

There's 94 addresses.

Each operation costs two addresses (one for operation type, one for operand), so the total amount of operations is:

$$94 \div 2 = 47$$

After finishing all of the operations, it copies the result to our `input_str`:

![copies_res](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_19.jpg)

... and compare it to the expected answer at 0x102080:

![compare](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_20.jpg)

![answer](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_21.jpg)

While still playing in the tournament, I did copy every single operations and answer to my script by hand (why banned AI TwT).

```cpp

#include <cstdint>
#include <iostream>
using namespace std;

struct ops {
    uint8_t type;
    uint8_t operand;
};

int main() {
    uint8_t res[32] = {0xdb, 0xc3, 0x36, 0xc3, 0xef, 0x01, 0x21, 0x36,
                       0x85, 0xe5, 0x14, 0x2b, 0x4f, 0xd5, 0x2b, 0x58,
                       0x34, 0x4e, 0x74, 0xd7, 0xe0, 0x0b, 0xee, 0xb2,
                       0x6b, 0xc7, 0xb9, 0xbb, 0x34, 0x4f, 0x58, 0x6d};

    ops a[47];

    a[0].type = 2;
    a[0].operand = 0x32;

    a[1].type = 2;
    a[1].operand = 0x65;

    a[2].type = 1;
    a[2].operand = 0x5b;

    a[3].type = 3;
    a[3].operand = 0x3d;

    a[4].type = 1;
    a[4].operand = 0x50;

    a[5].type = 3;
    a[5].operand = 0xf1;

    a[6].type = 3;
    a[6].operand = 0x75;

    a[7].type = 2;
    a[7].operand = 0x94;

    a[8].type = 1;
    a[8].operand = 0xf6;

    a[9].type = 3;
    a[9].operand = 0xba;

    a[10].type = 3;
    a[10].operand = 0xaa;

    a[11].type = 2;
    a[11].operand = 0x84;

    a[12].type = 3;
    a[12].operand = 0x74;

    a[13].type = 2;
    a[13].operand = 0x90;

    a[14].type = 2;
    a[14].operand = 0x6e;

    a[15].type = 1;
    a[15].operand = 0x4b;

    a[16].type = 1;
    a[16].operand = 0x9a;

    a[17].type = 2;
    a[17].operand = 0xee;

    a[18].type = 3;
    a[18].operand = 0x21;

    a[19].type = 1;
    a[19].operand = 0xc5;

    a[20].type = 3;
    a[20].operand = 0xf5;

    a[21].type = 1;
    a[21].operand = 0xe8;

    a[22].type = 2;
    a[22].operand = 0xd8;

    a[23].type = 1;
    a[23].operand = 0x26;

    a[24].type = 2;
    a[24].operand = 0xd3;

    a[25].type = 1;
    a[25].operand = 0xb9;

    a[26].type = 3;
    a[26].operand = 0xc1;

    a[27].type = 1;
    a[27].operand = 0x2b;

    a[28].type = 1;
    a[28].operand = 0xb3;

    a[29].type = 3;
    a[29].operand = 0x05;

    a[30].type = 2;
    a[30].operand = 0x9d;

    a[31].type = 3;
    a[31].operand = 0xf2;

    a[32].type = 3;
    a[32].operand = 0xc6;

    a[33].type = 1;
    a[33].operand = 0x03;

    a[34].type = 2;
    a[34].operand = 0xe7;

    a[35].type = 3;
    a[35].operand = 0xbc;

    a[36].type = 2;
    a[36].operand = 0xc7;

    a[37].type = 1;
    a[37].operand = 0x59;

    a[38].type = 1;
    a[38].operand = 0x9a;

    a[39].type = 2;
    a[39].operand = 0xb5;

    a[40].type = 1;
    a[40].operand = 0x1e;

    a[41].type = 1;
    a[41].operand = 0x4a;

    a[42].type = 3;
    a[42].operand = 0x7c;

    a[43].type = 1;
    a[43].operand = 0xd0;

    a[44].type = 3;
    a[44].operand = 0x4b;

    a[45].type = 2;
    a[45].operand = 0xa9;

    a[46].type = 3;
    a[46].operand = 0x22;

    for (int i = 46; i > -1; --i) {
        if (a[i].type == 1) {
            for (int j = 0; j < 32; ++j) {
                res[j] = (uint8_t)(res[j] ^ a[i].operand);
            }
        } else if (a[i].type == 2) {
            for (int j = 0; j < 32; ++j) {
                res[j] = (uint8_t)(res[j] - a[i].operand);
            }
        } else {
            for (int j = 0; j < 32; ++j) {
                res[j] = (uint8_t)(res[j] + a[i].operand);
            }
        }
    }

    for (int i = 0; i < 32; ++i) {
        cout << (char)(res[i]);
    }

    return 0;
}

```

And the result comes perfectly correct:

![script_res](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_23.jpg)

I did submit it on the infra but seems like the answer was wrong:

![wrong_ans](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_24.jpg)

Right after a while, I got a hint from the author:

![hint](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_25.jpg)

So this is why the description said: "A tick is 30 seconds long, but what changes between ticks?". Maybe the operations and answer 
change between each version of binary, so my answer is wrong since it does not match the concurrent version.

I downloaded another version for comparision purpose. 

The beginning address of `expected` does not change, at 0x102080, but the data is changed:

![new_expected](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_31.jpg)

The starting address of `ops` is still the same, at 0x1020a0, but like `expected`, the data is completely different:

![new_ops](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_26.jpg)

...and the ending address of `ops` also differs:

![new_cond](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_27.jpg)

![new_end_ops](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_28.jpg)

- Starting at 0x1020a0 = 1056928;

- Ending at 0x1020f6 = 1057014;

$$1057014 - 1056928 = 86$$

The number of operations:

$$86 \div 2 = 43$$

Even the number of operations is different also. So how can we know the exact end of each `ops` version?

Have a look and these pics:

![gnu_1](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_29.jpg)

![gnu_2](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_30.jpg)

Right down of the end of `ops` of each binary is something called `__GNU_EH_FRAME_HDR`. Based on this information, we can know if we reach the end of `ops` or not.

### Concluding overview and solution path

#### What changes between versions of binary

- The data of `ops` and `expected`;

- The ending address of `ops` a.k.a the number of operations.

#### Solution path

- Download the binary from the infra;

- Read `expected` and `ops` (when it reaches `__GNU_EH_FRAME_HDR`, stop reading);

- Do the operations reversely: `expected[i] = expected[i] <ops[i].type> ops[i].operand`;

- Submit the result to the infra.

### Solution script

At this point, I ask AI to make one for me. Sorry, I'm bad at scripting.

```python
#!/usr/bin/env python3
import argparse
import re
import struct
import sys
from pathlib import Path


PT_LOAD = 1
SHT_SYMTAB = 2


def _vaddr_to_offset(vaddr: int, segments: list[tuple[int, int, int]]) -> int:
    for p_offset, p_vaddr, p_filesz in segments:
        if p_vaddr <= vaddr < p_vaddr + p_filesz:
            return p_offset + (vaddr - p_vaddr)
    raise ValueError(f"Virtual address {vaddr:#x} not found in any PT_LOAD segment")


def extract_from_elf(data: bytes) -> tuple[bytes, list[tuple[int, int]], dict]:
    """
    Extract `expected` bytes and `ops` [(type, operand), ...] list from an ELF64 binary.
    Supports both unstripped binaries (via .symtab) and stripped binaries (via instruction
    pattern matching in .text or .rodata section boundaries).
    """
    if len(data) < 64 or data[:4] != b"\x7fELF":
        raise ValueError("Not a valid ELF file")
    if data[4] != 2 or data[5] != 1:
        raise ValueError("Expected 64-bit little-endian ELF (ELF64 LSB)")

    (
        _e_ident,
        _e_type,
        _e_machine,
        _e_version,
        _e_entry,
        e_phoff,
        e_shoff,
        _e_flags,
        _e_ehsize,
        e_phentsize,
        e_phnum,
        e_shentsize,
        e_shnum,
        e_shstrndx,
    ) = struct.unpack_from("<16sHHIQQQIHHHHHH", data, 0)

    # Parse PT_LOAD segments for virtual-address -> file-offset translation
    segments: list[tuple[int, int, int]] = []
    for i in range(e_phnum):
        off = e_phoff + i * e_phentsize
        p_type, _p_flags, p_offset, p_vaddr, _p_paddr, p_filesz, _p_memsz, _p_align = (
            struct.unpack_from("<IIQQQQQQ", data, off)
        )
        if p_type == PT_LOAD:
            segments.append((p_offset, p_vaddr, p_filesz))

    sections = []
    if e_shoff and e_shnum:
        for i in range(e_shnum):
            off = e_shoff + i * e_shentsize
            sections.append(struct.unpack_from("<IIQQQQIIQQ", data, off))

    # 1. Primary strategy: read exact address & size of `expected` and `ops` from .symtab
    for sh in sections:
        sh_name, sh_type, _sh_flags, _sh_addr, sh_offset, sh_size, sh_link, *_ = sh
        if sh_type == SHT_SYMTAB and 0 <= sh_link < len(sections):
            str_sh = sections[sh_link]
            strtab = data[str_sh[4] : str_sh[4] + str_sh[5]]
            entsize = sh[9] or 24
            found: dict[bytes, tuple[int, int]] = {}
            for pos in range(sh_offset, sh_offset + sh_size, entsize):
                st_name, _st_info, _st_other, _st_shndx, st_value, st_size = (
                    struct.unpack_from("<IBBHQQ", data, pos)
                )
                end = strtab.find(b"\x00", st_name)
                name = strtab[st_name:end] if end != -1 else b""
                if name in (b"expected", b"ops"):
                    found[name] = (st_value, st_size)

            if b"expected" in found and b"ops" in found:
                exp_vaddr, exp_size = found[b"expected"]
                ops_vaddr, ops_size = found[b"ops"]
                exp_off = _vaddr_to_offset(exp_vaddr, segments)
                ops_off = _vaddr_to_offset(ops_vaddr, segments)
                expected = data[exp_off : exp_off + exp_size]
                ops_raw = data[ops_off : ops_off + ops_size]
                ops = [(ops_raw[i], ops_raw[i + 1]) for i in range(0, len(ops_raw) - 1, 2)]
                meta = {
                    "method": "symtab",
                    "expected_vaddr": exp_vaddr,
                    "expected_offset": exp_off,
                    "expected_size": exp_size,
                    "ops_vaddr": ops_vaddr,
                    "ops_offset": ops_off,
                    "ops_size": ops_size,
                }
                return expected, ops, meta

    # 2. Secondary strategy (if stripped): match RIP-relative LEA instructions in executable segment
    # Pattern for ops:
    #   48 8d 15 <disp32>          lea rdx, [rip + disp32]
    #   48 8d 72 <disp8>           lea rsi, [rdx + disp8]
    #   or 48 8d b2 <disp32>       lea rsi, [rdx + disp32]
    ops_pat = re.compile(
        rb"\x48\x8d\x15(.{4})(?:\x48\x8d\x72(.)|\x48\x8d\xb2(.{4}))",
        re.DOTALL,
    )
    # Pattern for expected in memcmp(..., expected, len):
    #   ba <len32>                 mov edx, len
    #   48 8d 35 <disp32>          lea rsi, [rip + disp32]
    exp_pat = re.compile(rb"\xba(.{4})\x48\x8d\x35(.{4})", re.DOTALL)

    for p_offset, p_vaddr, p_filesz in segments:
        chunk = data[p_offset : p_offset + p_filesz]
        m_ops = ops_pat.search(chunk)
        m_exp = exp_pat.search(chunk)
        if m_ops and m_exp:
            ops_rip = p_vaddr + m_ops.start() + 7
            ops_disp = struct.unpack("<i", m_ops.group(1))[0]
            ops_vaddr = ops_rip + ops_disp
            if m_ops.group(2) is not None:
                ops_size = struct.unpack("<b", m_ops.group(2))[0]
            else:
                ops_size = struct.unpack("<i", m_ops.group(3))[0]

            exp_len = struct.unpack("<I", m_exp.group(1))[0]
            exp_rip = p_vaddr + m_exp.start() + 12
            exp_disp = struct.unpack("<i", m_exp.group(2))[0]
            exp_vaddr = exp_rip + exp_disp

            if ops_size > 0 and 0 < exp_len <= 4096:
                exp_off = _vaddr_to_offset(exp_vaddr, segments)
                ops_off = _vaddr_to_offset(ops_vaddr, segments)
                expected = data[exp_off : exp_off + exp_len]
                ops_raw = data[ops_off : ops_off + ops_size]
                ops = [(ops_raw[i], ops_raw[i + 1]) for i in range(0, len(ops_raw) - 1, 2)]
                meta = {
                    "method": "code_pattern",
                    "expected_vaddr": exp_vaddr,
                    "expected_offset": exp_off,
                    "expected_size": exp_len,
                    "ops_vaddr": ops_vaddr,
                    "ops_offset": ops_off,
                    "ops_size": ops_size,
                }
                return expected, ops, meta

    # 3. Last-resort fallback: fixed addresses 0x2080 (expected) and 0x20a0..end of .rodata
    if sections and 0 <= e_shstrndx < len(sections):
        shstr_sh = sections[e_shstrndx]
        shstrtab = data[shstr_sh[4] : shstr_sh[4] + shstr_sh[5]]
        for sh in sections:
            sh_name, _sh_type, _sh_flags, sh_addr, sh_offset, sh_size, *_ = sh
            end = shstrtab.find(b"\x00", sh_name)
            sec_name = shstrtab[sh_name:end] if end != -1 else b""
            if sec_name == b".rodata" and sh_addr <= 0x2080 and sh_addr + sh_size > 0x20A0:
                exp_off = sh_offset + (0x2080 - sh_addr)
                ops_off = sh_offset + (0x20A0 - sh_addr)
                ops_size = (sh_addr + sh_size) - 0x20A0
                expected = data[exp_off : exp_off + 32]
                ops_raw = data[ops_off : ops_off + ops_size]
                ops = [(ops_raw[i], ops_raw[i + 1]) for i in range(0, len(ops_raw) - 1, 2)]
                meta = {
                    "method": "rodata_fallback",
                    "expected_vaddr": 0x2080,
                    "expected_offset": exp_off,
                    "expected_size": 32,
                    "ops_vaddr": 0x20A0,
                    "ops_offset": ops_off,
                    "ops_size": ops_size,
                }
                return expected, ops, meta

    raise RuntimeError("Could not locate `expected` and `ops` in binary")


def forward_transform(buf: bytes, ops: list[tuple[int, int]]) -> bytes:
    out = bytearray(buf)
    for op_type, operand in ops:
        if op_type == 1:  # pxor
            for i in range(len(out)):
                out[i] ^= operand
        elif op_type == 2:  # paddb
            for i in range(len(out)):
                out[i] = (out[i] + operand) & 0xFF
        elif op_type == 3:  # psubb
            for i in range(len(out)):
                out[i] = (out[i] - operand) & 0xFF
    return bytes(out)


def invert_transform(expected: bytes, ops: list[tuple[int, int]]) -> bytes:
    res = bytearray(expected)
    for op_type, operand in reversed(ops):
        if op_type == 1:  # inverse of XOR is XOR
            for i in range(len(res)):
                res[i] ^= operand
        elif op_type == 2:  # inverse of ADD (type 2) is SUB
            for i in range(len(res)):
                res[i] = (res[i] - operand) & 0xFF
        elif op_type == 3:  # inverse of SUB (type 3) is ADD
            for i in range(len(res)):
                res[i] = (res[i] + operand) & 0xFF
    return bytes(res)


def solve_elf_bytes(data: bytes) -> tuple[bytes, dict]:
    expected, ops, meta = extract_from_elf(data)
    recovered = invert_transform(expected, ops)
    if forward_transform(recovered, ops) != expected:
        raise RuntimeError("Verification failed: forward_transform(recovered) != expected")
    meta["num_ops"] = len(ops)
    return recovered, meta


def solve_binary(path: str | Path) -> bytes:
    recovered, _ = solve_elf_bytes(Path(path).read_bytes())
    return recovered


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Extract ops & expected bytes from ezrev binary and recover the password/flag."
    )
    parser.add_argument("binary", help="Path to the target ELF binary (e.g. ./chall_2)")
    parser.add_argument(
        "-v",
        "--verbose",
        action="store_true",
        help="Print extraction details to stderr",
    )
    args = parser.parse_args()

    data = Path(args.binary).read_bytes()
    recovered, meta = solve_elf_bytes(data)

    if args.verbose:
        print(
            f"[+] Method   : {meta['method']}\n"
            f"[+] expected : vaddr={meta['expected_vaddr']:#x}, "
            f"offset={meta['expected_offset']:#x}, size={meta['expected_size']} bytes\n"
            f"[+] ops      : vaddr={meta['ops_vaddr']:#x}, "
            f"offset={meta['ops_offset']:#x}, size={meta['ops_size']} bytes "
            f"({meta['num_ops']} pairs)",
            file=sys.stderr,
        )

    sys.stdout.buffer.write(recovered + b"\n")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```

Then use this bash command to get the flag:

```bash
curl -o chall <ip:port>/chall; curl -X POST <ip:port>/submit -d "$(./script.py ./chall)"
```

- `-X <method>`: Specify the request method to use when communicating with an HTTP server;

- `-d <data>`: Send data in POST request.

[Source](https://www.warp.dev/terminus/curl-post-request)

### Result

![ezrev_flag](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_flag.jpg)

![ezrev_submit](/assets/img/CTF_tournament/WannagameFreshman2026/ezrev_submit.jpg)
