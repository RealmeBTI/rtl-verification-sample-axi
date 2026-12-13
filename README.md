# RTL Formal Verification & Mutation Testing: Public Samples

Public, reproducible evidence of the verification work offered by **S. B. Mahafuj Bondhon, RTL Formal Verification & Mutation Testing Services**. Everything here is run on third-party open-source RTL. No client material is included.

The service gives hardware teams two things: proof that an RTL block does what its specification says, and measured evidence that their own tests and properties actually catch bugs. The work is done on unmodified RTL with open-source tools, and every reported figure can be re-run.

## Documents

| Document | What it is | Pages |
| --- | --- | --- |
| [Capability_Statement.pdf](Capability_Statement.pdf) | Services, public proof of work, engagement options and commercial terms | 1 |
| [CV32E20_Formal_Case_Study.pdf](CV32E20_Formal_Case_Study.pdf) | Formal verification of OpenHW's CV32E20 RISC-V core, contributed to OpenHW | 2 |
| [Sample_Report_AXI.pdf](Sample_Report_AXI.pdf) | Verification effectiveness assessment of an open-source AXI-Lite interconnect (AXI-SR-01, Revision E) | 5 |

## Results at a glance

| Project | Key results | Limits |
| --- | --- | --- |
| OpenHW CV32E20 RISC-V core (cve2) | 0 RTL files modified. Decoder and CSR unit proven unbounded by k-induction. Full core: bounded model check to depth 20 PASS, 22/22 cover points reached. 18/18 injected mutants detected, 2/2 controls pass. All 8 jobs pass in about 15 minutes on a laptop. | Full-core result is bounded; immediate assertions, not concurrent SVA. Submitted to OpenHW as [PR #80](https://github.com/openhwfoundation/cv32e20-dv/pull/80); not yet merged, and no endorsement by OpenHW is implied. |
| AXI-Lite interconnect (verilog-axi, pinned) | 30/30 simulation runs pass. 40/40 formal assertions proven by ABC PDR. 30 of 31 injected mutations detected; the survivor (M25) exposes a gap that the passing regression did not show. | One small parameter set and stated harness assumptions. k-induction ended UNKNOWN. Not a sign-off. |

## Method

1. **Checkers without touching the design.** SystemVerilog checker modules are attached with `bind`, so the design RTL is read in place and never edited.
2. **Proof where it matters.** Bounded model checking for whole cores, and unbounded proofs (k-induction, PDR) for blocks.
3. **Mutation testing for non-vacuity.** Deliberate faults are injected into a copy of the RTL. A property set or test suite that misses them is not yet doing its job, and the surviving mutation shows exactly where.
4. **Evidence records.** Each result is recorded with its command, exit code, tool versions and SHA-256 file hashes, so a client's team can reproduce it.

**Toolchain:** Yosys and YoWASP Yosys, SymbiYosys, z3, ABC, Icarus Verilog, Verilator and cocotb. No commercial licences are needed, so the checks can stay in a client's own regression.

## AXI-Lite sample: design origin

- Project: verilog-axi by Alex Forencich, https://github.com/alexforencich/verilog-axi
- Pinned commit: `516bd5dadc3365b7f9e225d2af8fe0b8d804fe53`
- Files in scope: `rtl/axil_interconnect.v`, `rtl/arbiter.v`, `rtl/priority_encoder.v`
- Licence: MIT permission text in the upstream `COPYING` file
- Third-party open-source RTL, credited to its author and used under its licence. No endorsement, sponsorship or review by the original author is implied.
- The upstream README marks verilog-axi as deprecated in favour of fpganinja/taxi (checked 2 December 2026). This sample is deliberately tied to the pinned commit for reproducibility.
- This repository contains no upstream RTL.

## Working together

| Option | Scope | Effort |
| --- | --- | --- |
| 1. Formal & Mutation Audit | One block, fixed scope: checkers, mutation non-vacuity check and a reproducible report | 12 to 20 engineering hours from receipt of the agreed RTL |
| 2. Subsystem Formal Ownership & CI Gate | A subsystem's checkers, kept green in the client's CI as a merge gate | 2 to 4 weeks |
| 3. Fractional Formal Lead | Ongoing formal planning, property review and sign-off support | Scoped in writing |

**Commercial terms**

- A free scope screen comes first. It needs no confidential RTL.
- Fixed price per audit, agreed in a short statement of work with acceptance criteria before work starts.
- Invoiced in USD and paid by international bank transfer after the delivered report is accepted. Escrow is available on request.
- Supported input: synthesizable Verilog and Verilator-supported SystemVerilog. UVM work is scoped separately.

**Confidentiality and data handling**

- Mutual NDA; the client's own NDA is welcome.
- The client keeps all rights to its RTL. Client RTL is never used to train models, and AI-assisted analysis is used only with the client's written consent.
- Confidential files are never placed in public repositories or public CI. Where RTL must not leave the client's premises, work can be done on a client-provided remote machine.

## Starting a scope screen

A short, non-confidential description is enough to begin:

- Block or interface type, top-module name and approximate size
- RTL language, and any vendor primitives, encrypted files or UVM dependencies
- Simulator and tool versions, and the build command
- The interface specification or the behaviours you most want proven
- Your milestone date

A written scope and a fixed quote follow.

## Disclaimer

These are public methodology samples on open-source designs. They are not client reports, certifications, sign-offs or tape-out readiness statements, and they give no assurance against design defects or silicon failure. Results apply only to the pinned sources, configurations, tools and assumptions described in each document.

## Contact

S. B. Mahafuj Bondhon, Principal Verification Engineer
RTL Formal Verification & Mutation Testing Services, Dhaka, Bangladesh (UTC+6)
Email: sbmahafujbondhon@gmail.com
GitHub: https://github.com/RealmeBTI
