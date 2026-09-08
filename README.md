# Pipeline_Processor — Software & Hardware Scheduled 5-Stage MIPS

A 32-bit, 5-stage pipelined MIPS processor implemented twice in structural VHDL — once with
software-inserted NOPs for hazard scheduling, once with a hardware Hazard Detection Unit and
forwarding network — sharing the same instruction set and datapath structure.

![VHDL](https://img.shields.io/badge/VHDL-structural-2563EB?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulator-ModelSim%20%2F%20QuestaSim-2563EB?style=flat-square)
![Course](https://img.shields.io/badge/CprE%20381-Iowa%20State%20University-2563EB?style=flat-square)

Team project for CprE 381 (Computer Organization and Assembly-Level Programming), Iowa State
University. Built with **Tyler Kloser**.

---

## What this is

Two complete 5-stage MIPS pipelines (`IF → ID → EX → MEM → WB`), each in its own top-level
directory:

- **`Software/`** — the compiler (in this case, the programmer) is responsible for hazards.
  Correctness comes from inserting the right number of NOPs between dependent instructions; the
  datapath itself has no forwarding or stalling logic.
- **`Hardware/`** — the processor resolves hazards itself. A `Hazard_Detection_Unit` and
  `Forward_Unit` sit on the datapath and handle RAW hazards without help from the assembly code.

Both variants implement the same instruction set (arithmetic, logic, memory, and control-flow
MIPS instructions) and share the same component library (ALU, register file, barrel shifter,
pipeline registers, etc.) — the difference is entirely in how hazards get handled.

## Pipeline structure

```mermaid
flowchart LR
    IF["IF<br/>Instruction Fetch"] --> IFID["IF/ID"]
    IFID --> ID["ID<br/>Decode + Register Read"]
    ID --> IDEX["ID/EX"]
    IDEX --> EX["EX<br/>ALU / Branch Compare"]
    EX --> EXMEM["EX/MEM"]
    EXMEM --> MEM["MEM<br/>Data Memory"]
    MEM --> MEMWB["MEM/WB"]
    MEMWB --> WB["WB<br/>Register Writeback"]

    HDU["Hazard Detection Unit<br/>(Hardware variant only)"] -.stall PC + IF/ID<br/>flush ID/EX.-> ID
    FWD["Forward Unit<br/>(Hardware variant only)"] -.forward EX/MEM, MEM/WB.-> EX
    WB -.writeback.-> ID
```

### Hazard handling (from the project report)

| Hazard | Resolution |
|---|---|
| RAW (ALU result → later ALU use) | Forwarded from `EX/MEM` or `MEM/WB` directly into the ALU inputs. |
| RAW (ALU result → branch compare) | Forwarded into the branch equality comparator. |
| Load-use (`lw` → immediate consumer) | Not forwardable — data isn't ready until the end of `MEM`. The Hazard Detection Unit checks `ID/EX.MemRead` against the consuming instruction's source registers, stalls the PC and `IF/ID`, and flushes `ID/EX` for one cycle. |
| `j`, `jal` | Resolved in `ID`; 0 stall cycles, no flush needed. |
| `jr` | Resolved in `EX` (register value through the ALU); 1 stall cycle. |
| `beq`, `bne` | Resolved in `EX`; 1 stall cycle, flushes `IF/ID` and `ID/EX` once the branch outcome is known. |

Hazard coverage was exercised with dedicated test cases (`beq_hazard`, `bne_hazard`,
`jump_hazard`, `ex_forwarding`) and MIPS test programs in `mips/` (`fibonacci.s`, `simplebranch.s`,
`proj2_bubblesort.s`, `lab3Seq.s`, among others).

## Datapath

![Pipeline datapath schematic](processor_diagram.png)

Hand-drawn datapath schematic covering the register file, ALU, sign extension, and the pipeline
registers/forwarding muxes between stages.

## Timing and benchmark results

![Performance comparison across single-cycle, software-scheduled, and hardware-scheduled designs](Processor_performance.png)

| Design | Max clock | Benchmark | Instructions | Cycles | CPI |
|---|---:|---|--:|--:|--:|
| Software-scheduled | **58.04 MHz** | Base tests | 57 | 69 | 1.211 |
| Software-scheduled | 58.04 MHz | Grendel (topological sort) | 5,519 | 5,780 | 1.047 |
| Software-scheduled | 58.04 MHz | BubbleSort | 1,592 | 1,698 | 1.067 |
| Hardware-scheduled | **53.27 MHz** | Base tests | 19 | 36 | 1.895 |
| Hardware-scheduled | 53.27 MHz | Grendel (topological sort) | 3,658 | 4,386 | 1.199 |
| Hardware-scheduled | 53.27 MHz | BubbleSort | 1,166 | 1,308 | 1.122 |

The 58.04 MHz software-scheduled figure is cross-validated by two independent sources in this
repo: the synthesis report (`Hardware/Proj2_report-2.pdf`, question 1.d: 58.04 MHz, 20.00 ns
constraint, 2.77 ns slack) and the benchmark spreadsheet above. The 53.27 MHz hardware-scheduled
figure only appears in the spreadsheet — the written report's question 2.f (asking for this exact
number) was left unanswered in the PDF.

Hardware-scheduled CPI is higher than software-scheduled on every benchmark here (e.g. 1.895 vs.
1.211 on the base tests) despite running at a lower clock — the extra stall cycles the Hazard
Detection Unit inserts cost more than the software-scheduled version's hand-placed NOPs save on
these particular test programs. That's the opposite of what you'd want a hardware-scheduling
scheme to buy you, and it's worth digging into *why* rather than treating hardware-scheduled as
strictly better because it doesn't need manual NOP placement.

## Repository layout

```
Pipeline_Processor-Software-Hardware-Scheduled-5-Stage/
├── processor_diagram.png       Hand-drawn datapath schematic
├── Processor_performance.png   Benchmark spreadsheet: cycles/CPI/FMax across all three designs
├── Hardware/                   Hardware-scheduled variant
│   ├── src/
│   │   ├── TopLevel/           MIPS_Processor.vhd (top-level entity), mem.vhd
│   │   ├── Hazard_Detection_Unit.vhd
│   │   ├── Forward_Unit.vhd
│   │   ├── IF_ID_Registers.vhd, ID_EX_Registers.vhd, EX_MEM_Registers.vhd, MEM_WB_Reigsters.vhd
│   │   ├── alu.vhd, barrelshifter.vhd, control_data.vhd, Register_File.vhd, ...
│   │   └── MIPS_types.vhd      shared type declarations (compiled first)
│   ├── test/                   Per-component testbenches (tb_alu, tb_control_data, tb_Register_File, ...)
│   ├── mips/                   Hand-written MIPS test programs (.s)
│   └── Proj2_report-2.pdf      Design report: datapath signals, hazard analysis, timing
└── Software/                   Software-scheduled variant (same structure as Hardware/)
```

## Build & run

Both variants use ModelSim/QuestaSim's standard structural-VHDL flow. From either `Hardware/src`
or `Software/src`:

1. Compile `MIPS_types.vhd` first — every other file depends on its type declarations.
2. Compile the remaining component files in `src/`, then `src/TopLevel/MIPS_Processor.vhd`.
3. Compile the testbenches in `../test/` against the compiled components.
4. `vsim` the testbench you want (e.g. `tb_Register_File`, `tb_pipeline_register`) to check a
   single component, or `vsim` `MIPS_Processor` directly and step a `.s` program from `mips/`
   through instruction memory to exercise the full pipeline.

There is no top-level Makefile or `.do` automation script in this repo — compilation and
simulation are driven manually through ModelSim/QuestaSim, matching how the original coursework
was run.

## Limitations & next steps

- Hardware-scheduled CPI is consistently worse than software-scheduled on the three benchmarks
  measured here — worth root-causing (stall frequency, forwarding coverage gaps) rather than
  leaving as an unexplained result.
- No automated regression flow (`.do` script or CI) runs the `mips/` test programs against both
  variants — verification was done manually per the report and the benchmark spreadsheet.
- The critical path (which components it runs through) isn't documented for either variant, only
  the resulting FMax numbers.
- The two variants are separate directory trees rather than a single parameterized design; a
  shared component library between `Hardware/` and `Software/` would remove the duplication.

## Contributors

- **Rafat Momin**
- **Tyler Kloser**
