<p align="center">
  <img src="https://i.ibb.co/KzxHtWfS/image.png" alt="Assembled Brainf### logo" />
  <h3 align="center">Assembled Brainf###</h3>
  <p align="center">Brainf### tutorial - but structured</p>
</p>

<h1>Philosophy</h1>
Most people treat Brainf### as an unreadable joke language. Assembled Brainf### treats the infinite Turing tape as a structured virtual RISC processor—locking fixed tape cells into dedicated hardware registers (R0–R15) so you can write clean, modular, 100% hand-written routines without losing track of the pointer.

<h1>Virtual RISC Tape Architecture</h1>

| Brainf### Cell | RISC Register | Meaning |
| -------------- | ------------- | ------- |
| Cell 0         | R0            | Accumulator / Primary Operand (A) |
| Cell 1         | R1            | Secondary Operand (B) |
| Cell 2         | R2            | Destination / Result Register (RES) |
| Cell 3         | R3            | Remainder / Auxiliary Counter (REM) |
| Cell 4         | R4            | Scratch Buffer 1 (TMP1 — non-destructive copies) |
| Cell 5         | R5            | Scratch Buffer 2 (TMP2 — nested loops & swaps) |
| Cell 6         | R6            | Comparison / Condition Flag (FLAG — 0 or 1) |
| Cell 7         | R7            | Program Counter / Main Loop State (PC / RUNNING) |

<h1>Contents</h1>
Legend: (✔) Completed & Verified · (✖) In Progress / Queued

```text
01.Registers
├── move.bf (✕)
├── replace.bf (✕)
├── swap.bf (✕)
├── duplicate.bf (✕)
└── clear.bf (✕)
02.Math
├── add.bf (✕)
├── sub.bf (✕)
├── mul.bf (✕)
├── div.bf (✕)
├── mod.bf (✕)
└── sqrt.bf (✕)
03.Operators
├── and.bf (✕)
├── nand.bf (✕)
├── or.bf (✕)
├── nor.bf (✕)
├── xor.bf (✕)
├── xnor.bf (✕)
└── not.bf (✕)
04.Comparisons
├── eq.bf (✕)
├── neq.bf (✕)
├── gt-lt.bf (✕)
└── if-else.bf (✕)
05.Functions
├── while.bf (✕)
└── repeat.bf (✕)
06.IO
├── ascii-to-text.bf (✕)
├── text-to-ascii.bf (✕)
└── print-string.bf (✕)
07.Apps & Programs
└── (COMING SOON)
```

<h1>License</h1>
If you use this structured RISC Brainf### specification or any hand-written modules in your own projects, please cite this repository via the Cite this repository button (CITATION.cff) or:

```text
Seka, O. (Coolpushun). Assembled Brainf###: Structured RISC Architecture & Tutorial. ORCID: 0009-0006-4993-050X
```
<h1>Author</h1>

<p align="center">Oleksandr Seka (<code>Coolpushun</code>) · ORCID: 0009-0006-4993-050X</p>
