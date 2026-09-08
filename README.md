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

## Timing

| Variant | FMax | Clock constraint | Slack |
|---|---:|---:|---:|
| Software-scheduled | **58.04 MHz** | 20.00 ns | 2.77 ns |
| Hardware-scheduled | Not recorded in the project report | — | — |

The software-scheduled figure comes directly from the synthesis report (`Hardware/Proj2_report-2.pdf`,
question 1.d). The hardware-scheduled variant's timing wasn't captured in the same document — if
you re-run synthesis and get a number, it belongs here.

## Repository layout

```
Pipeline_Processor-Software-Hardware-Scheduled-5-Stage/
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

- Hardware-scheduled variant's maximum frequency and critical path weren't captured in the
  project report — only the software-scheduled numbers are documented.
- No automated regression flow (`.do` script or CI) runs the `mips/` test programs against both
  variants — verification was done manually per the report.
- The two variants are separate directory trees rather than a single parameterized design; a
  shared component library between `Hardware/` and `Software/` would remove the duplication.

## Contributors

- **Rafat Momin**
- **Tyler Kloser**
