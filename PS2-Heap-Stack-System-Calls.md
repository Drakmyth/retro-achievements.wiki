While any game can use memory in almost any way they want, most PS2 games have their memory laid out in a specific order:
- Code
- Static Initialized Data (Initialized on startup)
- Static Uninitialized Data (0 on startup)
- Dynamic Data (Heap)
- Stack

In this structure, dynamic data is often referred to via pointers that exist within static data. Follow these steps to identify the address at which Dynamic Data starts:
1. Mount the ISO and browse to the disc
2. Open `SYSTEM.CNF` in a text editor
3. Identify the executable filename
    - This will usually be either `FILENAME.ELF` or a name matching the serial number of the game (e.g. `SLUS_123.45`)
4. Open the executable file in a hex editor (I like https://hexed.it/)
    - This file should start with `ELF`
5. Identify the 32-bit value at address 0x18
    - This 32-bit value is the address at which game execution starts
6. Launch the game in PCSX2
7. Open the debugger and browser to the address identified above
8. Scroll down to find lines in the disassembly stating `syscall ---`
9. Immediately above this line should be instructions setting a number of registers
    - v1 identifies the specific system call being executed
    - A start address of `-1` indicates "End of Memory"
    - Notable syscall ids are:

| id | syscall | a0 | a1 | a2 |
| --- | --- | --- | --- | --- |
| 0x3C | StartOfStack | - | Start address | Size |
| 0x3D | StartOfHeap | Start address | Size | - |