This page is for new members to learn the general workflows for this project.

# Pull Requests


# Formal Verification 
Formal verification exhaustively proves that hardware properties hold for **all possible inputs** up to a bounded depth. We target four sub-modules that are small enough to prove and critical enough to matter.

**Bounded model checking (BMC)**
Searches for a counterexample within N cycles. Fast — use for most properties. A pass means no bug exists within the depth, not an unconditional proof.

**Inductive proof (prove mode)**
Proves a property holds for all reachable states, not just bounded depth. Slower but unconditional. Use for safety-critical invariants.


[Gentle Intro to Formal Verification](https://www.systemverilog.io/verification/gentle-introduction-to-formal-verification/)

# Universal Verification Methodology (UVM)

