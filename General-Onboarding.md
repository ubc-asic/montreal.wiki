This page is for new members to learn the general workflows for this project.

---

# Setting Up OSS CAD Suite

## Installation
Follow the [official instructions](https://github.com/yosyshq/oss-cad-suite-build) to download OSS CAD Suite.

Install it to `C:\Users\<user>\Documents\oss-cad-suite\` or any directory with easy access.

## Activating the Environment
Once installed, activate the OSS CAD Suite environment in VSCode's terminal (PowerShell):

```powershell
. ~\Documents\oss-cad-suite\environment.ps1
```

You now have access to tools for RTL synthesis, waveform generation, UVM simulation, and formal verification.


---

# Working With Pull Requests

## Setup
If using Visual Studio Code, install the **GitHub Pull Requests** extension.

## Creating a Branch
Since the `master` branch is protected, you must create your own branch before making changes. Branch names should follow this convention:

`<userid>/<your-feature>`

**Example:** `chat/add-reg-file`

## Submitting a Pull Request
Once your changes are ready, create a PR to merge your branch into `master`. When opening a PR, you can:

- **Draft PR** — Mark your PR as a draft if it's still a work in progress. Reviewers will not be assigned until you mark it as ready.
- **Reviewers** — Assign team members to review your changes.
- **Labels** — Tag your PR with relevant labels (e.g. `rtl`, `verif`).
- **Milestone** — Link your PR to a project milestone.

## Merging
Once all checks pass and your PR is approved, a reviewer will merge your changes into `master` and delete your branch.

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

