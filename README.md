# RTL verification sample: AXI-Lite interconnect

A public methodology sample of my Stream 1 Module Diagnostic, run on third-party open-source RTL. No client material is included.

**Report:** [Sample_Report_AXI.pdf](Sample_Report_AXI.pdf) (document AXI-SR-01, revision D, 5 pages)

## Origin of the design
- Project: verilog-axi by Alex Forencich, https://github.com/alexforencich/verilog-axi
- Pinned commit: `516bd5dadc3365b7f9e225d2af8fe0b8d804fe53`
- Licence: MIT permission text in the upstream `COPYING` file
- Third-party open-source RTL; no endorsement, sponsorship, or review by the original author is implied.
- This repository contains no upstream RTL. The verification harness, mutations and formal properties described in the report are my work.

## Results (scope and limits are in the report)
- 30/30 simulation runs (directed and constrained-random tests, Icarus and Verilator) pass with no check failures
- 30 of 31 injected mutations are caught by the suite under Icarus; the one survivor is M25
- 40/40 formal assertions are proven by SymbiYosys (abc pdr) under the harness's environment assumptions, for one small parameter set

These results apply only to the pinned commit, one small parameter set, and the stated assumptions. This is not a sign-off or a tapeout-readiness statement.

## Contact
S. B. Mahafuj Bondhon, independent RTL verification. GitHub: https://github.com/RealmeBTI
