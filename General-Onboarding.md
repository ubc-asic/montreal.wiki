This page is for new members to learn the general workflows for this project.

Setting Up OSS CAD Suite
========================

Installation
------------

Follow the [official instructions](https://github.com/yosyshq/oss-cad-suite-build)
to download OSS CAD Suite.

For the rest of this section we will assume the files have been extracted to
`<path>/oss-cad-suite` on Linux/macOS and `C:\Users\<user>\oss-cad-suite`
on Windows.

### Linux/macOS (including WSL)

Add the following to `~/.profile`:
```sh
export PATH="$PATH:<path>/oss-cad-suite/bin"
```

For example, `export PATH="$PATH:$HOME/oss-cad-suite/bin"`.

Make sure to run `source ~/.profile` or restart your terminal after
updating `$PATH`.

Activating the Environment
--------------------------

Once installed, activate the OSS CAD Suite environment in the terminal.

### Windows

Powershell:
```powershell
. ~\oss-cad-suite\environment.ps1
```

You now have access to tools for RTL synthesis, waveform generation,
UVM simulation, and formal verification.

### Linux/macOS (including WSL)

This is not needed if you already added the OSS CAD Suite binaries to `$PATH`
in the installation section.

Otherwise run the following command in your shell before invoking any
OSS CAD Suite tools:
```sh
# For bash and zsh.
source <path>/oss-cad-suite/environment
```

Working With Pull Requests
==========================

Setup
-----

If using Visual Studio Code, install the **GitHub Pull Requests** extension.

Creating a Branch
-----------------

Since the `master` branch is protected, you must create your own branch before
making changes. Branch names should follow this convention:

`<userid>/<your-feature>`

**Example:** `chat/add-reg-file`

Submitting a Pull Request
-------------------------

Once your changes are ready, create a PR to merge your branch into `master`.
When opening a PR, you can:

- **Draft PR** — Mark your PR as a draft if it's still a work in progress.
  Reviewers will not be assigned until you mark it as ready.
- **Reviewers** — Assign team members to review your changes.
- **Labels** — Tag your PR with relevant labels (e.g. `rtl`, `verif`).
- **Milestone** — Link your PR to a project milestone.

Merging
-------

Once all checks pass and your PR is approved, a reviewer will merge your
changes into `master` and delete your branch.

Formal Verification
===================

Assertions are the *language* — rules about your design written in
SystemVerilog. Formal verification is the *engine* that proves them.

In simulation, an assertion only fires if a testbench triggers it.
In formal, the solver automatically explores every possible input combination
and either proves no violation exists, or gives you a counterexample waveform.

The Three Statement Types
-------------------------

| Statement | Purpose |
|-----------|---------|
| `assert` | "This must always be true." The solver tries to find inputs that violate it. |
| `assume` | "Constrain the inputs to only these." Restricts the solver to legal input sequences. |
| `cover`  | "Find a path where this is true." The solver finds the shortest trace reaching that condition. |

### Bounded Model Checking (BMC)

Searches for a counterexample within N clock cycles.
Fast — use for most properties. A pass means no bug exists within
the bounded depth, not an unconditional proof.

### Inductive Proof (Prove Mode)

Proves a property holds for all reachable states, not just bounded depth.
Slower but unconditional. Use for safety-critical invariants.
Change `mode bmc` to `mode prove` in the `.sby` file to use it.

**Reference:** [Gentle Intro to Formal Verification](https://www.systemverilog.io/verification/gentle-introduction-to-formal-verification/)

Toolchain
---------

We use **SymbiYosys** (open-source, included in OSS CAD Suite) with the
**smtbmc** engine.

Activate the OSS CAD Suite environment before running any formal commands:

```powershell
. ~\Documents\oss-cad-suite\environment.ps1
```

Run a verification job from the directory containing the `.sby` file:

```powershell
sby -f <module>.sby
```

**SymbiYosys reference:** https://yosyshq.readthedocs.io/projects/sby/en/latest/reference.html

File Structure
--------------

Each module under formal verification lives in `verif/formal/<module>/` and contains:

| File | Purpose |
|------|---------|
| `<module>_fv.sv` | Checker module — contains all assertions, assumes, and cover statements |
| `<module>_top_fv.sv` | Wrapper top module — instantiates the DUT and checker side-by-side |
| `<module>.sby` | SymbiYosys config — specifies mode, depth, engine, and source files |
| `README.md` | Verification plan — tracks which properties are implemented vs planned |

### Important Yosys Limitations (open-source, no Verific)

The open-source version of Yosys included in OSS CAD Suite does not include the
Verific frontend. This means:

- Named `property ... endproperty` blocks are **not supported** — use
  always_ff` with `assert` instead
- `bind` is **not supported** — use a wrapper top module (`_top_fv.sv`)
  that instantiates the DUT and checker explicitly
- Internal DUT signals that are not on ports cannot be directly observed in the checker

Writing the Formal Files
------------------------

Use `verif/formal/simple_alu/` as the reference implementation — it is a
working end-to-end example of all three files.

### `<module>_fv.sv` — Checker Module

The checker only **observes** DUT signals. Every port is `input logic`;
it never drives anything. See [`verif/formal/simple_alu/simple_alu_fv.sv`](https://github.com/ubc-asic/superscalar-summer/tree/master/verif/formal/simple_alu/simple_alu_fv.sv)
for a worked example.

Guidelines:
- Declare one input port for every DUT signal you need to observe
  (ports and any internal signals you want to tap)
- Use `initial assume` to constrain the starting state to a legal reset condition
- Write assertions with `always_ff @(posedge clk)` — named `property` blocks
  are not supported in open-source Yosys
- Use `$past(signal)` when asserting on registered outputs, since their value
  reflects the previous cycle
- Add `cover` statements for any condition you want to sanity-check is reachable

### `<module>_top_fv.sv` — Wrapper Top Module

Because `bind` is unsupported in open-source Yosys, the checker is wired to the
DUT through an explicit wrapper. The formal tool is pointed at this wrapper as
the top-level design. See [`verif/formal/simple_alu/simple_alu_top_fv.sv`](https://github.com/ubc-asic/superscalar-summer/tree/master/verif/formal/simple_alu/simple_alu_top_fv.sv)
for a worked example.

Guidelines:
- The wrapper has no outputs — only the DUT's primary inputs appear as ports
- Instantiate the DUT with `.*` for port connections, then wire the checker manually
- Name the checker instance `u_checker` — avoid `checker` as it is a reserved
  SystemVerilog keyword

### `<module>.sby` — SymbiYosys Config

See [`verif/formal/simple_alu/simple_alu.sby`](https://github.com/ubc-asic/superscalar-summer/tree/master/verif/formal/simple_alu/simple_alu.sby)
for a worked example.

Guidelines:
- Run both `bmc` and `cover` as separate tasks so you get counterexample traces
  and reachability traces in one run
- Start with `depth 100` — increase if properties involve long sequences
- List all three source files under both `[script]` and `[files]`;
  paths in `[files]` are relative to the `.sby` file, paths in `[script]`
  are bare filenames
- Point `prep -top` at the wrapper module, not the DUT

Viewing Waveforms
-----------------

When BMC finds an assertion violation, a counterexample trace is written to:
```
<module>_bmc/engine_0/trace.vcd
```

When cover finds a path to a covered condition, one trace is written per
`cover` statement:
```
<module>_cover/engine_0/trace0.vcd
<module>_cover/engine_0/trace1.vcd
```

Open any trace in GTKWave:
```powershell
gtkwave <module>_bmc/engine_0/trace.vcd
```

In GTKWave, expand the signal tree on the left and drag signals into
the waveform view to inspect the counterexample.

Tips
----

- **Use `$past(signal)`** when asserting on registered outputs — the value you
  want to check was computed one cycle earlier and captured by a flip-flop
- **Use `initial assume`** to constrain the starting state and prevent
  the solver from exploring unreachable garbage initial register values
- **Use `cover` before `assert`** — first prove a condition is reachable,
  then assert it behaves correctly when reached
- **SymbiYosys output directories are gitignored** — only source files
  (`.sv`, `.sby`) are committed

Universal Verification Methodology (UVM)
========================================
