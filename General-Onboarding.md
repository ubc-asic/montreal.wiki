This page is for new members to learn the general workflows for this project.

---

# Downloading OSS CAD SUITE

[Follow the instructions here to download](https://github.com/yosyshq/oss-cad-suite-build)





---

# Working With Pull Requests

Download the following extension (if using VSC): "GitHub Pull Requests"

As the master branch is protected, you will first have to create your own local branch and submit a pull request (PR) to merge your local changes into the master branch. Make sure your branch follows the following naming: <userid>/<your-feature> e.g. chat/add-reg-file

You can now create a PR request to merge your branch into master. If you are still working on your branch, you have the option to create a draft PR so that reviewers will not be assigned to your PR yet. You can assign reviewers, add labels (rtl/verif/etc.), assign your PR to a milestone. Once your changes pass all checkers and reviewed, your changes will be merged and the reviewer will delete that branch.

---

# Formal Verification 
Formal verification exhaustively proves that hardware properties hold for **all possible inputs** up to a bounded depth. We target four sub-modules that are small enough to prove and critical enough to matter.

**Bounded model checking (BMC)**
Searches for a counterexample within N cycles. Fast — use for most properties. A pass means no bug exists within the depth, not an unconditional proof.

**Inductive proof (prove mode)**
Proves a property holds for all reachable states, not just bounded depth. Slower but unconditional. Use for safety-critical invariants.


[Gentle Intro to Formal Verification](https://www.systemverilog.io/verification/gentle-introduction-to-formal-verification/)

---

# Universal Verification Methodology (UVM)

