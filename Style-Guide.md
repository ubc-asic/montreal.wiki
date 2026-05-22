Coding Style Guides
===================

For RTL code in Verilog/SystemVerilog, we have adopted the
[lowRISC Verilog Coding Style Guide](https://github.com/lowRISC/style-guides/blob/master/VerilogCodingStyle.md).

For design verification in SystemVerilog, we have adopted the
[lowRISC SystemVerilog Coding Style Guide for Design Verification](https://github.com/lowRISC/style-guides/blob/master/DVCodingStyle.md).

Both style guides have been copied below, verbatim.

<details open>
<summary><strong>Table of Contents</strong></summary>

- [lowRISC Verilog Coding Style Guide](#lowrisc-verilog-coding-style-guide)
  - [Basics](#basics)
    - [Summary](#summary)
    - [Terminology Conventions](#terminology-conventions)
    - [Default to C-like Formatting](#default-to-c-like-formatting)
    - [Style Guide Exceptions](#style-guide-exceptions)
    - [Which Verilog to Use](#which-verilog-to-use)
  - [Verilog/SystemVerilog Conventions](#verilogsystemverilog-conventions)
    - [Summary](#summary-1)
    - [File Extensions](#file-extensions)
    - [General File Appearance](#general-file-appearance)
      - [Characters](#characters)
      - [POSIX File Endings](#posix-file-endings)
      - [Line Length](#line-length)
      - [No Tabs](#no-tabs)
      - [No Trailing Spaces](#no-trailing-spaces)
    - [Begin / End](#begin--end)
    - [Indentation](#indentation)
      - [Indented Sections](#indented-sections)
      - [Line Wrapping](#line-wrapping)
      - [Preprocessor Directives](#preprocessor-directives)
    - [Spacing](#spacing)
      - [Comma-delimited Lists](#comma-delimited-lists)
      - [Tabular Alignment](#tabular-alignment)
      - [Expressions](#expressions)
      - [Array Dimensions in Declarations](#array-dimensions-in-declarations)
      - [Parameterized Types](#parameterized-types)
      - [Labels](#labels)
      - [Case items](#case-items)
      - [Function And Task Calls](#function-and-task-calls)
      - [Macro Calls](#macro-calls)
      - [Line Continuation](#line-continuation)
      - [Space Around Keywords](#space-around-keywords)
    - [Parentheses](#parentheses)
      - [Ternary Expressions](#ternary-expressions)
    - [Comments](#comments)
    - [Declarations](#declarations)
    - [Basic Template](#basic-template)
  - [Naming](#naming)
    - [Summary](#summary-2)
    - [Constants](#constants)
      - [Parameterized Objects (modules, etc.)](#parameterized-objects-modules-etc)
    - [Macro Definitions](#macro-definitions)
    - [Suffixes](#suffixes)
    - [Enumerations](#enumerations)
    - [Signal Naming](#signal-naming)
      - [Use descriptive names](#use-descriptive-names)
      - [Prefixes](#prefixes)
      - [Hierarchical consistency](#hierarchical-consistency)
    - [Clocks](#clocks)
    - [Resets](#resets)
  - [Language Features](#language-features)
    - [Preferred SystemVerilog Constructs](#preferred-systemverilog-constructs)
    - [Package Dependencies](#package-dependencies)
    - [Module Declaration](#module-declaration)
    - [Module Instantiation](#module-instantiation)
    - [Constants](#constants-1)
    - [Signal Widths](#signal-widths)
      - [Always be explicit about the widths of number literals.](#always-be-explicit-about-the-widths-of-number-literals)
      - [Port connections on module instances must always match widths correctly.](#port-connections-on-module-instances-must-always-match-widths-correctly)
      - [Do not use multi-bit signals in a boolean context.](#do-not-use-multi-bit-signals-in-a-boolean-context)
      - [Bit Slicing](#bit-slicing)
      - [Handling Width Overflow](#handling-width-overflow)
    - [Blocking and Non-blocking Assignments](#blocking-and-non-blocking-assignments)
    - [Delay Modeling](#delay-modeling)
    - [Sequential Logic (Latches)](#sequential-logic-latches)
    - [Sequential Logic (Registers)](#sequential-logic-registers)
    - [Don't Cares (`X`'s)](#dont-cares-xs)
      - [Catching errors where invalid values are consumed](#catching-errors-where-invalid-values-are-consumed)
      - [Specific Guidance on Case Statements and Ternaries](#specific-guidance-on-case-statements-and-ternaries)
      - [Dynamic Array Indexing](#dynamic-array-indexing)
    - [Combinational Logic](#combinational-logic)
    - [Case Statements](#case-statements)
      - [Wildcards in case items](#wildcards-in-case-items)
    - [Generate Constructs](#generate-constructs)
    - [Signed Arithmetic](#signed-arithmetic)
    - [Number Formatting](#number-formatting)
    - [Functions and Tasks](#functions-and-tasks)
    - [Problematic Language Features and Constructs](#problematic-language-features-and-constructs)
      - [Floating begin-end blocks](#floating-begin-end-blocks)
      - [Hierarchical references](#hierarchical-references)
  - [Design Conventions](#design-conventions)
    - [Summary](#summary-3)
    - [Declare all signals](#declare-all-signals)
    - [Use `logic` for synthesis](#use-logic-for-synthesis)
    - [Logical vs. Bitwise](#logical-vs-bitwise)
    - [Packed Ordering](#packed-ordering)
    - [Unpacked Ordering](#unpacked-ordering)
    - [Finite State Machines](#finite-state-machines)
    - [Active-Low Signals](#active-low-signals)
    - [Differential Pairs](#differential-pairs)
    - [Delays](#delays)
    - [Wildcard import of packages](#wildcard-import-of-packages)
    - [Assertion Macros](#assertion-macros)
      - [A Note on Security Critical Applications](#a-note-on-security-critical-applications)
  - [Appendix - Condensed Style Guide](#appendix---condensed-style-guide)
    - [Basic Style Elements](#basic-style-elements)
    - [Construct Naming](#construct-naming)
    - [Suffixes for signals and types](#suffixes-for-signals-and-types)
    - [Language features](#language-features-1)
- [lowRISC SystemVerilog Coding Style Guide for Design Verification](#lowrisc-systemverilog-coding-style-guide-for-design-verification)
  - [Introduction](#introduction)
  - [Naming and Style](#naming-and-style)
  - [Directory Structure and Packages](#directory-structure-and-packages)
    - [UVM Agent Directory Structure](#uvm_agent-directory-structure)
    - [UVM Env Directory Structure](#uvm_env-directory-structure)
  - [UVM Guidelines](#uvm-guidelines)
    - [Class Definitions](#class-definitions)
    - [UVM new functions](#uvm-new-functions)
    - [uvm_scoreboard usage](#uvm_scoreboard-usage)
    - [uvm_agent usage](#uvm_agent-usage)
    - [uvm_driver usage](#uvm_driver-usage)
    - [Macro Usage](#macro-usage)
      - [Guidelines for UVM library macros](#guidelines-for-uvm-library-macros)
      - [Guidelines for macros within dv_macros.svh](#guidelines-for-macros-within-dv_macrossvh)
      - [General macro use guidelines](#general-macro-use-guidelines)
      - [Typical gotchas with macro usage](#typical-gotchas-with-macro-usage)
    - [Factory](#factory)
    - [Configuration Mechanism](#configuration-mechanism)
    - [Sequences](#sequences)
    - [Sequence Items](#sequence-items)
    - [RAL Usage](#ral-usage)
    - [Objections and Coordinating End of Test](#objections-and-coordinating-end-of-test)
    - [Logging and Print Messages](#logging-and-print-messages)
    - [DPI and C Connections](#dpi-and-c-connections)
  - [SystemVerilog Language Features](#systemverilog-language-features)
    - [Function Declarations](#function-declarations)
    - [Randomization](#randomization)
    - [Enums](#enums)
    - [Interfaces, Clocking Blocks, Modports](#interfaces,-clocking-blocks,-modports)
    - [Loop Operators](#loop-operators)
    - [Code Within Asserts](#code-within-asserts)
    - [Wait and Fork](#wait-and-fork)
    - [Wait And Non-Forever Loop](#wait-and-non-forever-loop)
    - [Void Casts](#void-casts)
    - [Associative Arrays](#associative-arrays)
    - [Bind Statements](#bind-statements)
    - [Simulator Specific Code](#simulator-specific-code)
    - [Forbidden System Tasks and Functions](#forbidden-system-tasks-and-functions)
    - [Backdoor Force and Probe in Chip-level](#backdoor-force-and-probe-in-chip-level)
    - [Functional coverage](#functional-coverage)
  - [SystemVerilog Assertions](#systemverilog-assertions)
</details>

lowRISC Verilog Coding Style Guide
----------------------------------

### Basics

#### Summary

Verilog is the main logic design language for lowRISC Comportable IP.

Verilog and SystemVerilog (often generically referred to as just "Verilog" in
this document) can be written in vastly different styles, which can lead to code
conflicts and code review latency.  This style guide aims to promote Verilog
readability across groups.  To quote the
[Google C++ style guide](https://google.github.io/styleguide/cppguide.html):
"Creating common, required idioms and patterns makes code much easier to
understand."

This guide defines the Comportable style for Verilog. The goals are to:

*   promote consistency across hardware development projects
*   promote best practices
*   increase code sharing and re-use

This style guide defines style for both Verilog-2001 and SystemVerilog compliant
code. Additionally, this style guide defines style for both synthesizable and
test bench code.

See the [Appendix](#appendix---condensed-style-guide) for a condensed tabular
representation of this style guide.

#### Terminology Conventions

Unless otherwise noted, the following terminology conventions apply to this
style guide:

*   The word ***must*** indicates a mandatory requirement. Similarly, ***do
    not*** indicates a prohibition. Imperative and declarative statements
    correspond to ***must***.
*   The word ***recommended*** indicates that a certain course of action is
    preferred or is most suitable. Similarly, ***not recommended*** indicates
    that a course of action is unsuitable, but not prohibited. There may be
    reasons to use other options, but the implications and reasons for doing so
    must be fully understood.
*   The word ***may*** indicates a course of action is permitted and optional.
*   The word ***can*** indicates a course of action is possible given material,
    physical, or causal constraints.

#### Default to C-like Formatting

***Where appropriate, format code consistent with
https://google.github.io/styleguide/cppguide.html***

Verilog is a C-like language, and where appropriate, we default to being
consistent with
[Google's C++ Style Guide](https://google.github.io/styleguide/cppguide.html).

In particular, we inherit these specific formatting guidelines:

*   Generally, [names](#naming) should be descriptive and avoid abbreviations.
*   Non-ASCII characters are forbidden.
*   Indentation uses spaces, no tabs. Indentation is two spaces for nesting,
    four spaces for line continuation.
*   Place a space between `if` and the parenthesis in
    [conditional expressions](https://google.github.io/styleguide/cppguide.html#Conditionals).
*   Use horizontal whitespace around operators, and avoid trailing
    whitespace at the end of lines.
*   Maintain consistent and good
    [punctuation, spelling, and grammar](https://google.github.io/styleguide/cppguide.html#Punctuation,_Spelling_and_Grammar)
    (within comments).
*   Use standard formatting for [comments](#comments), including C-like formatting for [TODO](https://google.github.io/styleguide/cppguide.html#TODO_Comments) and [deprecation](https://google.github.io/styleguide/cppguide.html#Deprecation_Comments).

#### Style Guide Exceptions

***Justify all exceptions with a comment.***

No style guide is perfect. There are times when the best path to a working
design, or for working around a tool issue, is to simply cut the Gordian Knot
and create code that is at variance with this style guide. It is always okay to
deviate from the style guide by necessity, as long as that necessity is clearly
justified by a brief comment, as well as a lint waiver pragma where appropriate.

#### Which Verilog to Use

***Prefer SystemVerilog-2017.***

All RTL and tests should be developed in SystemVerilog, following the
[IEEE 1800-2017 (SystemVerilog-2017) standard](https://ieeexplore.ieee.org/document/8299595), except for [prohibited features](#problematic-language-features-and-constructs).

The standards document is available free of cost through [IEEE GET](https://ieeexplore.ieee.org/browse/standards/get-program/page/series?id=80) (a registration is required).

### Verilog/SystemVerilog Conventions

#### Summary

This section addresses primarily aesthetic aspects of style: line length,
indentation, spacing, etc.

#### File Extensions

***Use the `.sv` extension for SystemVerilog files (or `.svh` for files
that are included via the preprocessor).***

File extensions have the following meanings:

*   `.sv` indicates a SystemVerilog file defining a module or package.
*   `.svh` indicates a SystemVerilog header file intended to be included in
    another file using a preprocessor `` `include`` directive.
*   `.v` indicates a Verilog-2001 file defining a module or package.
*   `.vh` indicates a Verilog-2001 header file.

Only `.sv` and `.v` files are intended to be compilation units. `.svh` and `.vh`
files may only be `` `include``-ed into other files.

With exceptions of netlist files, each .sv or .v file should contain only one
module, and the name should be associated. For instance, file `foo.sv` should
contain only the module `foo`.

#### General File Appearance

##### Characters

***Use only ASCII characters with UNIX-style line endings(`"\n"`).***

##### POSIX File Endings

***All lines on non-empty files must end with a newline (`"\n"`).***

##### Line Length

***Wrap the code at 100 characters per line.***

The maximum line length for style-compliant Verilog code is 100 characters per
line.

Exceptions:

-   Any place where line wraps are impossible (for example, an include path
    might extend past 100 characters).

[Line-wrapping](#line-wrapping) contains additional guidelines on how to wrap
long lines.

##### No Tabs

***Do not use tabs anywhere.***

Use spaces to indent or align text. See [Indentation](#indentation) for rules
about indentation and wrapping.

To convert tabs to spaces on any file, you can use the
[UNIX `expand`](http://linux.die.net/man/1/expand) utility.

##### No Trailing Spaces

***Delete trailing whitespace at the end of lines.***

#### Begin / End

***Use `begin` and `end` unless the whole statement fits on a single line.***

If a statement wraps at a block boundary, it must use `begin` and `end.` Only if
a whole semicolon-terminated statement fits on a single line can `begin` and
`end` be omitted.

&#x1f44d;
```systemverilog {.good}
// Wrapped procedural block requires begin and end.
always_ff @(posedge clk) begin
  q <= d;
end
```

&#x1f44d;
```systemverilog {.good}
// The exception case, where begin and end may be omitted as the entire
// structure fits on a single line.
always_ff @(posedge clk) q <= d;
```

&#x1f44e;
```systemverilog {.bad}
// Incorrect because a wrapped statement must have begin and end.
always_ff @(posedge clk)
  q <= d;
```

`begin` must be on the same line as the preceding keyword, and ends the line.
`end` must start a new line. `end else begin` must be together on one line. The
only exception is if `end` has a label, a following `else` should be on a new
line.

&#x1f44d;
```systemverilog {.good}
// "end else begin" are on the same line.
if (condition) begin
  foo = bar;
end else begin
  foo = bum;
end
```

&#x1f44d;
```systemverilog {.good}
// begin/end are omitted because each semicolon-terminated statement fits on
// a single line.
if (condition) foo = bar;
else foo = bum;
```

&#x1f44e;
```systemverilog {.bad}
// Incorrect because "else" must be on the same line as "end".
if (condition) begin
  foo = bar;
end
else begin
  foo = bum;
end
```

&#x1f44d;
```systemverilog {.good}
// An exception is made for labeled blocks.
if (condition) begin : a
  foo = bar;
end : a
else begin : b
  foo = bum;
end : b
```

The above style also applies to individual case items within a case statement.
`begin` and `end` may be omitted if the entire case item (the case expression
and the associated statement) fits on a single line. Otherwise, use the `begin`
keyword on the same line as the case expression.

&#x1f44d;
```systemverilog {.good}
// Consistent use of begin and end for each case item is good.
unique case (state_q)
  StIdle: begin
    state_d = StA;
  end
  StA: begin
    state_d = StB;
  end
  StB: begin
    state_d = StIdle;
    foo = bar;
  end
  default: begin
    state_d = StIdle;
  end
endcase
```

&#x1f44d;
```systemverilog {.good}
// Case items that fit on a single line may omit begin and end.
unique case (state_q)
  StIdle: state_d = StA;
  StA: state_d = StB;
  StB: begin
    state_d = StIdle;
    foo = bar;
  end
  default: state_d = StIdle;
endcase
```

&#x1f44e;
```systemverilog {.bad}
unique case (state_q)
  StIdle:           // These lines are incorrect because we should not wrap
    state_d = StA;  // case items at a block boundary without using begin
  StA:              // and end.  Case items should fit on a single line, or
    state_d = StB;  // else the procedural block must have begin and end.
  StB: begin
    foo = bar;
    state_d = StIdle;
  end
  default: begin
    state_d = StIdle;
  end
endcase
```

#### Indentation

***Indentation is two spaces per level.***

Use spaces for indentation. Do not use tabs. You should set your editor to emit
spaces when you hit the tab key.

##### Indented Sections

Always add an additional level of indentation to the enclosed sections of all
paired keywords. Examples of SystemVerilog keyword pairs: `begin / end`,
`module / endmodule`, `package / endpackage`, `class / endclass`,
`function / endfunction`.

##### Line Wrapping

When wrapping a long expression, indent the continued part of the expression by
four spaces, like this:

&#x1f44d;
```systemverilog {.good}
assign zulu = enabled && (
    alpha < bravo &&
    charlie < delta
);

assign addr = addr_gen_function_with_many_params(
    thing, other_thing, long_parameter_name, x, y,
    extra_param1, extra_param2
);

assign structure = '{
    src: src,
    dest: dest,
    default: '0
};
```

Or, if it improves readability, align the continued part of the expression with
a grouping open parenthesis or brace, like this:

:+1:
```systemverilog {.good}
assign zulu = enabled && (alpha < bravo &&
                          charlie < delta);

assign addr = addr_gen_function(thing, other_thing,
                                long_parameter_name,
                                x, y);

assign structure = '{src: src,
                     dest: dest,
                     default: '0};
```

Operators in a wrapped expression can be placed at either the end or the
beginning of each line, but this must be done consistently within a file.

Open syntax characters such as `{` or `(` that end one line of a multi-line
expression should be terminated with close characters (`}`, `)`) on their
own line. Examples:

:+1:
```systemverilog {.good}
assign bus_concatenation = {
    bus_valid,
    bus_parity[7:0],
    bus_valid[63:0]
};

inst_type inst_name1 (
  .clk_i       (clk),
  .data_valid_i(data_valid),
  .data_value_i(data_value),
  .data_ready_o(data_ready)
);
```

##### Preprocessor Directives

***Keep branching preprocessor directives left-aligned and un-indented.***

Keep branching preprocessor directives (`` `ifdef``, `` `ifndef``, `` `else``,
`` `elsif``, `` `endif``) aligned to the left, even if they are nested. Indent
the conditional branches of text as if the preprocessor directives were absent.
Non-branching preprocessor directives must follow the same indentation rules as
the regular code.

&#x1f44d;
```systemverilog {.good}
package foo;
`ifdef FOO              // good: branching directive left-aligned
  `include "foo.sv";    // normal indentation for non-branching directives
  parameter bit A = 1;  // normal indentation for the regular code
`ifdef BAR              // good: branching directive left-aligned
  parameter bit A = 2;
`else
  parameter bit A = 3;
`endif
`endif
endpackage : foo
```

Un-indented branching preprocessor directives disrupt the flow of reading to
emphasize that there is conditional text. Leaving conditional branch text
un-indented will result in post-preprocessed text looking properly indented.

#### Spacing

##### Comma-delimited Lists

***For multiple items on a line, one space must separate the comma and
the next character.***

Additional whitespace is allowed for readability.

&#x1f44d;
```systemverilog {.good}
bus = {addr, parity, data};
a = myfunc(lorem, ipsum, dolor, sit, amet, consectetur, adipiscing, elit,
           rhoncus);
mymodule mymodule(.a(a), .b(b));
```

&#x1f44e;
```systemverilog {.bad}
{parity,data} = bus;
a = myfunc(a,b,c);
mymodule mymodule(.a(a),.b(b));
```

##### Tabular Alignment

Tabular alignment groups two or more similar lines so that the identical parts are directly above one another.
This alignment makes it easy to see which characters are the same and which characters are different between lines.

***The use of tabular alignment is generally encouraged.***

***The use of tabular alignment is required for some constructs as detailed in the corresponding subsection of this guide.***

Constructs which require tabular alignment:

* [Port expressions in module instantiations](#module-instantiation)

Each block of code, separated by an empty line, is treated as separate "table".

Use spaces, not tabs.

For example:

:+1:
```systemverilog
logic [7:0]  my_interface_data;
logic [15:0] my_interface_address;
logic        my_interface_enable;

logic       another_signal;
logic [7:0] something_else;
```

:+1:
```systemverilog
mod u_mod (
  .clk_i,
  .rst_ni,
  .sig_i          (my_signal_in),
  .sig2_i         (my_signal_out),
  // comment with no blank line maintains the block
  .in_same_block_i(my_signal_in),
  .sig3_i         (something),

  .in_another_block_i(my_signal_in),
  .sig4_i            (something)
);
```

##### Expressions

***Include whitespace on both sides of all binary operators.***

Use spaces around binary operators. Add sufficient whitespace to aid
readability.

For example:

&#x1f44d;
```systemverilog {.good}
assign a = ((addr & mask) == My_addr) ? b[1] : ~b[0];  // good
```

is better than

&#x1f44e;
```systemverilog {.bad}
assign a=((addr&mask)==My_addr)?b[1]:~b[0];  // bad
```

**Exception:** when declaring a bit vector, it is acceptable to use the compact
notation. For example:

&#x1f44d;
```systemverilog {.good}
wire [WIDTH-1:0] foo;   // this is acceptable
wire [WIDTH - 1 : 0] foo;  // fine also, but not necessary
```

When splitting alternation expressions into multiple lines, use a format that is
similar to an equivalent if-then-else line. For example:

&#x1f44d;
```systemverilog {.good}
assign a = ((addr & mask) == `MY_ADDRESS) ?
           matches_value :
           doesnt_match_value;
```

##### Array Dimensions in Declarations

Add a space around packed dimensions.

Do not add a space:

-   between identifier and unpacked dimensions.
-   between multiple dimensions.

Applies to packed and unpacked arrays as well as dynamic arrays, associative
arrays, and queues.

&#x1f44d;
```systemverilog {.good}
logic [7:0][3:0] data[128][2];
typedef logic [31:0] word_t;
bit bit_array[512];
data_t some_array[];
data_t some_map[addr_t];
data_t some_q[$];
```

&#x1f44e;
```systemverilog {.bad}
// There must not be a space between dimensions.
logic [7:0] [3:0] data[128] [2];
// There must be a space around packed dimensions.
typedef logic[31:0]word_t;
// There must not be a space between identifier and unpacked dimension.
bit bit_array [512];
// Dynamic, associative, and queue "dimensions" are treated the same as unpacked
// dimensions.  There must not be a space.
data_t some_array [];
data_t some_map [addr_t];
data_t some_q [$];
```

##### Parameterized Types

***Add one space before type parameters, except when the type is part
of a qualified name.***

A qualified name contains at least one scope `::` operator connecting its
segments. A space in a qualified name would break the continuity of a reference
to one symbol, so it must not be added. Parameter lists must follow the
[space-after-comma](#comma-delimited-lists) rule.

&#x1f44d;
```systemverilog {.good}
my_fifo #(.WIDTH(4), .DEPTH(2)) my_fifo_nibble ...

class foo extends bar #(32, 8);  // unqualified base class
  ...
endclass

foo_h = my_class#(.X(1), .Y(0))::type_id::create("foo_h");  // static method call

my_pkg::x_class#(8, 1) bar;  // package-qualified name
```

&#x1f44e;
```systemverilog {.bad}
my_fifo#(.WIDTH(4), .DEPTH(2)) my_fifo_2by4 ...

class foo extends bar#(32, 8);  // unqualified base class
  ...
endclass

foo_h = my_class #(.X(1), .Y(0))::type_id::create("foo_h");  // static method call

my_pkg::x_class #(8, 1) bar;  // package-qualified name
```

##### Labels

***When labeling code blocks, add one space before and after the colon.***

For example:

&#x1f44d;
```systemverilog {.good}
begin : foo
end : foo
```

&#x1f44e;
```systemverilog {.bad}
end:bar            // There must be a space before and after the colon.
endmodule: foobar  // There must be a space before the colon.
```

##### Case items

There must be no whitespace before a case item's colon; there must be at least
one space after the case item's colon.

The `default` case item must include a colon.

For example:

&#x1f44d;
```systemverilog {.good}
unique case (my_state)
  StInit:   $display("Shall we begin");
  StError:  $display("Oh boy this is Bad");
  default: begin
    my_state = StInit;
    interrupt = 1;
  end
endcase
```

&#x1f44e;
```systemverilog {.bad}
unique case (1'b1)
  (my_state == StError)  : interrupt = 1; // Excess whitespace before colon
  default:begin end                       // Missing space after colon
endcase
```

##### Function And Task Calls

***Function and task calls must not have any spaces between the function
name or task name and the open parenthesis.***

For example:

&#x1f44d;
```systemverilog {.good}
process_packet(pkt);
```

&#x1f44e;
```systemverilog {.bad}
process_packet (pkt);  // There must not be a space before "("
```

##### Macro Calls

***Macro calls must not have any spaces between the macro name and the
open parenthesis.***

For example:

&#x1f44d;
```systemverilog {.good}
`uvm_error(ID, "you fail")
`ASSERT(name, a & b, clk, rst)
```

&#x1f44e;
```systemverilog {.bad}
`uvm_error (ID, "you fail")  // There must not be a space before "("
`ASSERT (name, a & b, clk, rst)
```

##### Line Continuation

***It is mandatory to right-align line continuations.***

Aligning line continuations ('`\ `' character) helps visually mark the end of a
multi-line macro. The position of alignment only needs to be beyond the
rightmost extent of a multi-line macro by at least one space, when a space does
not split a token, but should not exceed the maximum line length.

```systemverilog
`define REALLY_LONG_MACRO(arg1, arg2, arg3) \
    do_something(arg1);                     \
    do_something_else(arg2);                \
    final_action(arg3);
```

##### Space Around Keywords

***Include whitespace before and after SystemVerilog keywords.***

Do not include a whitespace:

-   before keywords that immediately follow a group opening, such as an open
    parenthesis.
-   before a keyword at the beginning of a line.
-   after a keyword at the end of a line.

For example:

```systemverilog
// Normal indentation before if.  Include a space after if.
if (foo) begin
end
// Include a space after always, but not before posedge.
always_ff @(posedge clk) begin
end
```

#### Parentheses

***Use parentheses to make operations unambiguous.***

In any instance where a reasonable human would need to expend thought or refer
to an operator precedence chart, use parentheses instead to make the order of
operations unambiguous.

##### Ternary Expressions

***Ternary expressions nested in the true condition of another ternary
expression must be enclosed in parentheses.***

For example:

&#x1f44d;
```systemverilog {.good}
assign foo = condition_a ? (condition_a_x ? x : y) : b;
```

While the following nested ternary has only one meaning to the compiler, the
meaning can be unclear and error-prone to humans:

&#x1f44e;
```systemverilog {.bad}
assign foo = condition_a ? condition_a_x ? x : y : b;
```

***Parentheses may be omitted if the code formatting conveys the same
information, for example when describing a priority mux.***

&#x1f44d;
```systemverilog {.good}
assign foo = condition_a ? a :
             condition_b ? b : not_a_nor_b;
```

#### Comments

***C++ style comments (`// foo`) are preferred. C style comments
(`/* bar */`) can also be used.***

A comment on its own line describes the code that follows. A comment on a line
with code describes that line of code.

For example:

```systemverilog
// This comment describes the following module.
module foo;
  ...
endmodule : foo

localparam bit ValBaz = 1;  // This comment describes the item to the left.
```

It can sometimes be useful to structure the code using header-style comments in
order to separate different functional parts (like FSMs, the main datapath or
registers) within a module. In that case, the preferred style is a single-line
section name, framed with `//` C++ style comments as follows:

```systemverilog
module foo;

  ////////////////
  // Controller //
  ////////////////
  ...

  ///////////////////////
  // Main ALU Datapath //
  ///////////////////////
  ...

endmodule : foo
```

If the designer would like to use comments to mark the beginning/end of a
particular section for better readability (e.g. in nested for loop blocks), the
preferred way is to use a single-line comment with no extra delineators, as
shown in the examples below.

&#x1f44d;
```systemverilog {.good}
// begin: iterate over foobar
for (...) begin
...
end
// end: iterate over foobar
```

&#x1f44d;
```systemverilog {.good}
for (...) begin // iterate over foobar
...
end // iterate over foobar
```

&#x1f44e;
```systemverilog {.bad}
//-------------------------- iterate over foobar -------------------------------
for (...) begin
...
end
//-------------------------- iterate over foobar -------------------------------
```

&#x1f44e;
```systemverilog {.bad}
///////////////////////////////
// begin iterate over foobar //
///////////////////////////////
for (...) begin
...
end
///////////////////////////////
// end iterate over foobar   //
///////////////////////////////
```


#### Declarations

***Signals must be declared before they are used. This means that
implicit net declarations must not be used.***

Within modules, it is **recommended** that signals, types, enums, and
localparams be declared close to their first use. This makes it easier for the
reader to find the declaration and see the signal type.

#### Basic Template

***A template that demonstrates many of the items is given below.***

Template:

```systemverilog
// Copyright lowRISC contributors.
// Licensed under the Apache License, Version 2.0, see LICENSE for details.
// SPDX-License-Identifier: Apache-2.0
//
// One line description of the module

module my_module #(
  parameter Width = 80,
  parameter Height = 24
) (
  input              clk_i,
  input              rst_ni,
  input              req_valid_i,
  input  [Width-1:0] req_data_i,
  output             req_ready_o,
  ...
);

  logic [Width-1:0] req_data_masked;

  submodule u_submodule (
    .clk_i,
    .rst_ni,
    .req_valid_i,
    .req_data_i (req_data_masked),
    .req_ready_o(req_ready),
    ...
  );

  always_comb begin
    req_data_masked = req_data_i;
    case (fsm_state_q)
      ST_IDLE: begin
        req_data_masked = req_data_i & MASK_IDLE;
        ...
  end

  ...

endmodule
```

### Naming

#### Summary

| Construct                            | Style                   |
| ------------------------------------ | ----------------------- |
| Declarations (module, class, package, interface) | `lower_snake_case` |
| Instance names                       | `lower_snake_case`      |
| Signals (nets and ports)             | `lower_snake_case`      |
| Variables, functions, tasks          | `lower_snake_case`      |
| Named code blocks                    | `lower_snake_case`      |
| \`define macros                      | `ALL_CAPS`              |
| Tunable parameters for parameterized modules, classes, and interfaces | `UpperCamelCase` |
| Constants                            | `ALL_CAPS` or `UpperCamelCase` |
| Enumeration types                    | `lower_snake_case_e`    |
| Other typedef types                  | `lower_snake_case_t`    |
| Enumerated value names               | `UpperCamelCase`        |

#### Constants

***Declare global constants using parameters in the project package file.***

In this context, **constants** are distinct from tuneable parameters for objects
such as parameterized modules, classes, etc.

Explicitly declare the type for constants.

When declaring a constant:

*   within a package use `parameter`.
*   within a module or class use `localparam`.

The preferred method of defining constants is to declare a `package` and declare
all constants as a `parameter` within that package. If the constants are to be
used in only one file, it is acceptable to keep them defined within that file
rather than a separate package.

Define project-wide constants in the project's main package.

Other packages may also be declared with their own `parameter` constants to
facilitate the creation of IP that may be re-used across many projects.

The preferred naming convention for all immutable constants is to use `ALL_CAPS`, but there are times when the use of `UpperCamelCase` might be considered more natural.

| Constant Type | Style Preference | Conversation |
| ---- | ---- | ---- |
| \`define            | `ALL_CAPS`       | Truly constant |
| module parameter    | `UpperCamelCase` | truly modifiable by instantiation, not constant |
| derived localparam  | `UpperCamelCase` | while not modified directly, still tracks module parameter |
| tuneable localparam | `UpperCamelCase` | while not expected to change upon final RTL version, is used by designer to explore the design space conveniently |
| true localparam constant | `ALL_CAPS`  | Example `localparam OP_JALR = 8'hA0;` |
| enum member true constant | `ALL_CAPS` | Example `typedef enum ... { OP_JALR = 8'hA0;` |
| enum set member | `ALL_CAPS` or `UpperCamelCase`     | Example `typedef enum ... { ST_IDLE, ST_FRAME_START, ST_DYN_INSTR_READ ...`, `typedef enum ... { StIdle, StFrameStart, StDynInstrRead...`. A collection of arbitrary values, could be either convention. |

The units for a constant should be described in the symbol name, unless the
constant is unitless or the units are "bits." For example, `FooLengthBytes`.

Example:

&#x1f44d;
```systemverilog {.good}
// package-scope
package my_pkg;

  parameter int unsigned NUM_CPU_CORES = 64;
  // reference elsewhere as my_pkg::NUM_CPU_CORES

endpackage
```

##### Parameterized Objects (modules, etc.)

***Use `parameter` to parameterize, and `localparam` to declare
module-scoped constants. Within a package, use `parameter`.***

You can create parameterized modules, classes, and interfaces to facilitate
design re-use.

Use the keyword `parameter` within the `module` declaration of a parameterized
module to indicate what parameters the user is expected to tune at
instantiation. The preferred naming convention for all parameters is
`UpperCamelCase`. Some projects may choose to use `ALL_CAPS` to differentiate
tuneable parameters from constants.

Derived parameters within the `module` declaration should use `localparam`.
An example is shown below.

```systemverilog
module modname #(
  parameter  int Depth  = 2048,         // 8kB default
  localparam int Aw     = $clog2(Depth) // derived parameter
) (
  ...
);

endmodule
```

`` `define`` and `defparam` should never be used to parameterize a module.

Use [package parameters](#constants) to transmit global constants through a
hierarchy instead of parameters. To declare a constant whose scope is internal
to the particular SystemVerilog module, [use `localparam` instead](#constants).

Examples of when to use parameterized modules:

-   When multiple instances of a module will be instantiated, and need to be
    differentiated by a parameter.
-   As a means of specializing a module for a specific bus width.
-   As a means of documenting which global parameters are permitted to change
    within the module.

Explicitly declare the type for parameters.

Use the type of the parameter to help constrain the legal range. E.g. `int
unsigned` for general non-negative integer values, `bit` for boolean values.
Any further restrictions on tuneable parameter values must be documented with
assertions.

Tuneable parameter values should always have reasonable defaults.

For additional reading, see [New Verilog-2001 Techniques for Creating
Parameterized
Models](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-884-complex-digital-systems-spring-2005/related-resources/parameter_models.pdf).

#### Macro Definitions

***Macros should be ALL\_CAPITALS with underscores.***

Macros should be all capitals with underscores.

A **global define** is a tick-defined macro in a header file that is shared by
all source files in a project. To reduce namespace collisions, global defines
should be prefixed by the name of a group of related macros, followed by a pair
of underscores:

```systemverilog
// The following two constants are in the FOO namespace of the
// SN chip.
`define SN_FOO__ALPHA_BETA  5
`define SN_FOO__GAMMA_OMEGA 6
```

A **local define** is a tick-defined macro that should only be used within the
scope of a single local file. It must be explicitly undefined after use, to
avoid polluting the global macro namespace. To indicate that a macro is only
meant to be used in the local scope, the macro name should be prefixed with a
single underscore.

To ensure that local defines stay local, be careful not to `` `include`` other
files between the macro definition and `` `undef``.

Example:

```systemverilog
`define _MAKE_THING(_x) \
    thing i_thing_##_x (.clk(clk), .i(i##_x) .o(o##_x));
`_MAKE_THING(a)
`_MAKE_THING(b)
`_MAKE_THING(c)
`undef _MAKE_THING
```

#### Suffixes

Suffixes are used in several places to give guidance to intent. The following
table lists the suffixes that have special meaning.

| Suffix(es)        | Arena | Intent |
| ---               | :---: | ---    |
| `_e`              | typedef     | Enumerated types |
| `_t`              | typedef     | Other typedefs, including signal clusters |
| `_n`              | signal name | Active low signal |
| `_n`, `_p`        | signal name | Differential pair, active low and active high |
| `_d`, `_q`        | signal name | Input and output of register |
| `_q2`,`_q3`, etc  | signal name | Pipelined versions of signals; `_q` is one cycle of latency, `_q2` is two cycles, `_q3` is three, etc |
| `_i`, `_o`, `_io` | signal name | Module inputs, outputs, and bidirectionals |

When multiple suffixes are necessary use the following guidelines:

* Guidance suffixes are added together and not separated by additional `_`
  characters (`_ni` not `_n_i`)
* If the signal is active low `_n` will be the first suffix
* If the signal is a module input/output the letters will come last.
* It is not mandatory to propagate `_d` and `_q` to module boundaries.

Example:

&#x1f44d;
```systemverilog {.good}
module simple (
  input        clk_i,
  input        rst_ni,              // Active low reset

  // writer interface
  input [15:0] data_i,
  input        valid_i,
  output       ready_o,

  // bi-directional bus
  inout [7:0]  driver_io,         // Bi directional signal

  // Differential pair output
  output       lvds_po,           // Positive part of the differential signal
  output       lvds_no            // Negative part of the differential signal
);

  logic valid_d, valid_q, valid_q2, valid_q3;
  assign valid_d = valid_i; // next state assignment

  always_ff @(posedge clk_i or negedge rst_ni) begin
    if (!rst_ni) begin
      valid_q  <= '0;
      valid_q2 <= '0;
      valid_q3 <= '0;
    end else begin
      valid_q  <= valid_d;
      valid_q2 <= valid_q;
      valid_q3 <= valid_q2;
    end
  end

  assign ready_o = valid_q3; // three clock cycles delay

endmodule // simple
```

#### Enumerations

***Name enumeration types `snake_case_e`.  Name enumeration values `ALL_CAPS` or
`UpperCamelCase`.***

Always name `enum` types using `typedef`. The storage type of any enumerated
type must be specified. For synthesizable enums, the storage type must be a
4-state data type (`logic` rather than `bit`).

Anonymous `enum` types are not allowed as they make it harder to use the type in
other places throughout the project and across projects.

Enumeration type names should contain only lower-case alphanumeric characters
and underscores. You must suffix enumeration type names with `_e`.

Enumeration value names (constants) should typically be `ALL_CAPS`, for example,
`READY_TO_SEND`, to reflect their constant nature, especially for truly unchangeable
values like defined opcode assignments.  There are times when `UpperCamelCase`
might be preferred, when the enumerated type's assigned value is effectively a
don't care to the designer, like state machine values.  See the conversation on
[constants](#constants) for a discussion on how to think of this recommendation.

&#x1f44d;
```systemverilog {.good}
typedef enum logic [7:0] {  // 8-bit opcodes
  OP_JALR = 8'hA0,
  OP_ADDI = 8'h47,
  OP_LDW  = 8'h0B
} opcode_e;
opcode_e op_val;
```

&#x1f44d;
```systemverilog {.good}
typedef enum logic [1:0] {  // A 2-bit enumerated type
  ACC_WRITE,
  ACC_READ,
  ACC_PAUSE
} access_e; // new named type is created
access_e req_access, resp_access;
```

&#x1f44d;
```systemverilog {.good}
typedef enum logic [1:0] {  // A 2-bit enumerated type
  AccWrite,
  AccRead,
  AccPause
} access_e; // new named type is created
access_e req_access, resp_access;
```

&#x1f44e;
```systemverilog {.bad}
enum {  // Typedef is missing, storage type is missing.
  Write,
  Read
} req_access, resp_access; // anonymous enum type
```

#### Signal Naming

***Use `lower_snake_case` when naming signals.***

In this context, a **signal** is meant to mean a net, variable, or port within a
SystemVerilog design.

Signal names may contain lowercase alphanumeric characters and underscores.

Signal names should never end with an underscore followed by a number (for
example, `foo_1`, `foo_2`, etc.). Many synthesis tools map buses into nets using
that naming convention, so similarly named nets can lead to confusion when
examining a synthesized netlist.

Reserved [Verilog](http://www.xilinx.com/support/documentation/sw_manuals/xilinx13_1/ite_r_verilog_reserved_words.htm) or SystemVerilog keywords may never be used as names.

When interoperating with different languages, be mindful not to use keywords
from other languages.

##### Use descriptive names

***Names should describe what a signal's purpose is.***

Use whole words. Avoid abbreviations and contractions except in the most common
places. Favor descriptive signal names over brevity.

##### Prefixes

Use common prefixes to identify groups of signals that operate together. For
example, all elements of an AXI-S interface would share a prefix: `foo_valid`,
`foo_ready`, and `foo_data`.

Additionally, prefixes should be used to clearly label which signal is in which
clock group for any module with multiple clocks. See the section on [clock
domains](#clocks) for more details.

Examples:

-   Signals associated with controlling a blockram might share a `bram_` prefix.
-   Signals that are synchronous with `clk_dram` rather than `clk` should share
    a `dram_` prefix.

Code example:

&#x1f44d;
```systemverilog {.good}
module fifo_controller (
  input         clk_i,
  input         rst_ni,

  // writer interface
  input [15:0]  wr_data_i,
  input         wr_valid_i,
  output        wr_ready_o,

  // reader interface
  output [15:0] rd_data_o,
  output        rd_valid_o,
  output [7:0]  rd_fullness_o,
  input         rd_ack_i,

  // memory interface:
  output [7:0]  mem_addr_o,
  output [15:0] mem_wdata_o,
  output        mem_we_o,
  input  [15:0] mem_rdata_i
);
```

This naming convention makes it easier to map port names onto similar signal
names using simple and consistent rules. See the section on [Hierarchical
Consistency](#hierarchical-consistency) for more information.

##### Hierarchical consistency

***The same signal should have the same name at any level of the hierarchy.***

A signal that connects to a port of an instance should have the same name as
that port. By proceeding in this manner, signals that are directly connected
should maintain the same name at any level of hierarchy.

Exceptions to this convention are expected, such as:

*   When connecting a port to an element of an array of signals.

*   When mapping a generic port name to something more specific to the design.
    For example, two generic blocks, one with a `host_bus` port and one with a
    `device_bus` port might be connected by a `foo_bar_bus` signal.

In each exceptional case, care should be taken to make the mapping of port names
to signal names as unambiguous and consistent as possible.

#### Clocks

***All clock signals must begin with `clk`.***

The main system clock for a design must be named `clk`. It is acceptable to use
`clk` to refer to the default clock that the majority of the logic in a module
is synchronous with.

If a module contains multiple clocks, the clocks that are not the system clock
should be named with a unique identifier, preceded by the `clk_` prefix. For
example: `clk_dram`, `clk_axi`, etc. Note that this prefix will be
used to identify other signals in that clock domain.

#### Resets

***Resets are active-low and asynchronous. The default name is `rst_n`.***

Chip wide all resets are defined as active low and asynchronous. Thus they are
defined as tied to the asynchronous reset input of the associated standard
cell registers.

The default name is `rst_n`. If they must be distinguished by their clock, the
clock name should be included in the reset name like `rst_domain_n`.

SystemVerilog allows either of the following syntax styles, but the style
guide prefers the former.

```systemverilog
// preferred
always_ff @(posedge clk or negedge rst_n) begin
  if (!rst_n) begin
    q <= 1'b0;
  end else begin
    q <= d;
  end
end

// legal but not preferred
always_ff @(posedge clk, negedge rst_n) begin
  if (!rst_n) begin
    q <= 1'b0;
  end else begin
    q <= d;
  end
end
```

### Language Features

#### Preferred SystemVerilog Constructs

Use these SystemVerilog constructs instead of their Verilog-2001 equivalents:

-   `always_comb` is required over `always @*`.
-   `logic` is preferred over `reg` and `wire`.
-   Top-level `parameter` declarations are preferred over `` `define`` globals.


#### Package Dependencies

***Packages must not have cyclic dependencies.***

Package files may depend on constants and types in other package files, but
there must not be any cyclic dependencies. That is: if package A depends on a
constant from package B, package B must not depend on anything from package A.
While cyclic dependencies are permitted by the SystemVerilog language
specification, their use can break some tools.

For example:

```systemverilog
package foo;

  // Package "bar" must not depend on anything in "foo":
  parameter int unsigned PageSizeBytes = 16 * bar::Kibi;

endpackage
```

#### Module Declaration

***Use the Verilog-2001 full port declaration style, and use the format
below.***

Use the Verilog-2001 combined port and I/O declaration style. Do not use the
Verilog-95 list style. The port declaration in the module statement should fully
declare the port name, type, and direction.

The opening parenthesis should be on the same line as the module declaration,
and the first port should be declared on the following line.

The closing parenthesis should be on its own line, in column zero.

Indentation for module declaration follows the standard indentation
rule of two space indentation.

The clock port(s) must be declared first in the port list, followed by any and
all reset inputs.

Example without parameters:

&#x1f44d;
```systemverilog {.good}
module foo (
  input              clk_i,
  input              rst_ni,
  input [7:0]        d_i,
  output logic [7:0] q_o
);
```

Example with parameters:

&#x1f44d;
```systemverilog {.good}
module foo #(
  parameter int unsigned Width = 8,
) (
  input                    clk_i,
  input                    rst_ni,
  input [Width-1:0]        d_i,
  output logic [Width-1:0] q_o
);
```

Do not use Verilog-95 style:

&#x1f44e;
```systemverilog {.bad}
// WRONG:
module foo(a, b, c d);
input wire [2:0] a;
output logic b;
...
```

#### Module Instantiation

***Use named ports to fully specify all instantiations.***

When connecting signals to ports for an instantiation, use the named port style,
like this:

```systemverilog
my_module i_my_instance (
  .clk_i (clk_i),
  .rst_ni(rst_ni),
  .d_i   (from_here),
  .q_o   (to_there)
);
```

If the port and the connecting signal have the same name, you can use the
`.port` syntax (without parentheses) to indicate connectivity. For example:

```systemverilog
my_module i_my_instance (
  .clk_i,
  .rst_ni,
  .d_i   (from_here),
  .q_o   (to_there)
);
```

All declared ports must be present in the instantiation blocks. Unconnected
outputs must be explicitly written as no-connects (for example:
`.output_port()`), and unused inputs must be explicitly tied to ground (for
example: `.unused_input_port(8'd0)`)

`.*` is not permitted.

Do not use positional arguments to connect signals to ports.

Instantiate ports in the same order as they are defined in the module.

Align port expressions in [tabular style](#tabular-alignment).
Do not include whitespace before the opening parenthesis of the longest port name.
Do not include whitespace after the opening parenthesis, or before the closing parenthesis enclosing the port expression.

:-1:
```systemverilog
mod u_mod(
  .clk_i,
  .rst_ni,

  // Not allowed: avoid leading/trailing whitespace in expressions.
  .sig_1_i( sig_1 ),
  .sig_2_i( sig_2 )
);

mod u_mod(
  .clk_i,
  .rst_ni,

  .short_sig_i                       (sig_1),
  // Not allowed: avoid whitespace between the longest signal name and the opening parenthesis.
  .a_very_long_signal_name_indeed_i  (sig_2)
);
```

***Use named parameters for all instantiations.***

When parameterizing an instance, specify the parameter using the named parameter
style. An exception is if there is only one parameter that is obvious such as
register width, then the instantiation can be implicit.

Indentation for module instantiation follows the standard indentation
rule of two space indentation.

```systemverilog
my_module #(
  .Height(5),
  .Width(10)
) my_module (
  // ...
);

my_reg #(16) my_reg0 (
  .clk_i,
  .rst_ni,
  .d_i   (data_in),
  .q_o   (data_out)
);
```
Do not specify parameters positionally, unless there is only one parameter and
the intent of that parameter is obvious, such as the width for a register
instance.

Do not use `defparam`.

***Do not instantiate recursively.***

Modules may not instantiate themselves recursively.

#### Constants

***It is recommended to use symbolicly named constants instead of
raw numbers.***

Try to give commonly used constants symbolic names rather than repeatedly typing
raw numbers.

Local constants should always be declared using `localparam`.

Global constants should always be declared in a separate `.vh` or `.svh` include
file.

For SystemVerilog code, global constants should always be declared as package
parameters. For Verilog-2001 compatible code, top-level parameters are not
supported and `` `define`` macros must be used instead.

Include the units for a constant as a suffix in the constant's symbolic name.
The exceptions to this rule are for constants that are inherently unitless, or
if the constant is describing the default unit type, "bits."

Example:

```systemverilog
localparam int unsigned INTERFACE_WIDTH = 64;  // Bits
localparam int unsigned INTERFACE_WIDTH_BYTES = (INTERFACE_WIDTH + 7) / 8;
localparam int unsigned INTERFACE_WIDTH_64B_WORDS = (INTERFACE_WIDTH + 63) / 64;
localparam int unsigned IMAGE_WIDTH_PIXELS = 640;
localparam int unsigned MEGA = 1000 * 1000;  // Unitless
localparam int unsigned MEBI = 1024 * 1024;  // Unitless
localparam int unsigned SYSTEM_CLOCK_HZ = 200 * MEGA;
```

#### Signal Widths

***Be careful about signal widths.***

##### Always be explicit about the widths of number literals.

Examples:

&#x1f44d;
```systemverilog {.good}
localparam logic [3:0] bar = 4'd4;

assign foo = 8'd2;
```

&#x1f44e;
```systemverilog {.bad}
localparam logic [3:0] bar = 4;

assign foo = 2;
```

Exceptions:

*   When using parameterized widths, it is acceptable to simply use `1'b1` (e.g.
    when incrementing) rather than contrivances such as
    `{{(Bus_width-1){1'b0}}, 1'b1}`. Alternately it could be written as `Bus_width'(1)`.
*   It is acceptable to use the '0 construct to create an automatic correctly
    sized zero.
*   Literals assigned to integer variants (e.g. byte, shortint, int, integer,
    and longint) do not need an explicit width.

##### Port connections on module instances must always match widths correctly.

It is recommended to use explicit widths, rather than relying on Verilog's
implicit zero-extension and truncation operations, whenever practical.

Examples:

&#x1f44d;
```systemverilog {.good}
my_module i_module (
  .thirty_two_bit_input({16'd0, sixteen_bit_word})
);
```

&#x1f44e;
```systemverilog {.bad}
my_module i_module (
  // Incorrectly implicitly extends from 16 bit to 32 bit
  .thirty_two_bit_input(sixteen_bit_word)
);
```

##### Do not use multi-bit signals in a boolean context.

Rather than letting boolean operations and if expressions reduce a multi-bit
signal to a single bit, explicitly compare the multi-bit signal to 0. The
implicit conversion can hide subtle logic bugs.

Examples;

&#x1f44d;
```systemverilog {.good}
logic [3:0] a, b;
logic out;

assign out = (a != '0) && (b == '0);

always_comb begin
  if (a != '0)
    ...
  else
    ...
end
```

&#x1f44e;
```systemverilog {.bad}
logic [3:0] a, b;
logic out;

// Incorrect because it implicitly converts 4-bit signals to 1-bit before AND.
// Also, !b is different from ~b and can be hard to catch.
assign out = a && !b;

// Incorrect use of a multi-bit signal in an if expression
always_comb begin
  if (a)
    ...
  else
    ...
end
```

##### Bit Slicing

Only use the bit slicing operator when the intent is to refer to a portion of a
bit vector.

Examples:

&#x1f44d;
```systemverilog {.good}
logic [7:0] a, b;
logic [6:0] c;

assign a = 8'd7;       // good

assign a[7:1] = 7'd5;  // good - it's partial assignment.
assign a = b;          // good - the parser would warn on width mismatch.
```

&#x1f44e;
```systemverilog {.bad}
logic [7:0] a, b;

assign a[7:0] = 8'd7;  // BAD - redundant and can mask linter warnings.
assign a = b[7:0];     // BAD - redundant and masks linter warnings.
```

##### Handling Width Overflow

Beware of shift operations, which can produce a result wider than the operand.
Bit-selection and concatenation may be clearer than shifting by a constant
amount.

Addition and negation operations produce a result one bit wider than the
operands, due to carry. An allowable exception to the rule about matching widths
is to silently drop the carry on assignment.

Example:

```systemverilog
logic [3:0] cnt_d, cnt_q;
assign cnt_d = cnt_q + 4'h1;
```

Or you may explicitly express dropping the carry by using size casting.

```systemverilog
assign cnt_d = 4'(cnt_q + 4'h1);
```

#### Blocking and Non-blocking Assignments

***Sequential logic must use non-blocking assignments.  Combinational
blocks must use blocking assignments.***

Never mix assignment types within a block declaration.

A sequential block (a block that latches state on a clock edge) must exclusively
use non-block assignments, as defined in the Sequential Logic section below.

Purely combinational blocks must exclusively use blocking assignments.

This is one of Cliff Cumming's [Golden Rules of
Verilog](http://www.ece.cmu.edu/~ece447/s13/lib/exe/fetch.php?media=synth-verilog-cummins.pdf).

#### Delay Modeling

***Do not use `#delay` in synthesizable design modules.***

Synthesizable design modules must be designed around a zero-delay simulation
methodology. All forms of `#delay`, including `#0`, are not permitted.

See Cliff Cumming's [Verilog Nonblocking Assignments With Delays, Myths &
Mysteries](http://www.sunburst-design.com/papers/CummingsSNUG2002Boston_NBAwithDelays.pdf)
for details.

#### Sequential Logic (Latches)

***The use of latches is discouraged - use flip-flops when possible.***

Unless absolutely necessary, use flops/registers instead of latches.

If you must use a latch, use `always_latch` over `always`, and use non-blocking
assignments (`<=`). Never use blocking assignments (`=`).

#### Sequential Logic (Registers)

***Use the standard format for declaring sequential blocks.***

In a sequential always block, only use non-blocking assignments (`<=`). Never
use blocking assignments (`=`).

Designs that mix blocking and non-blocking assignments for registers simulate
incorrectly because some simulators process some of the blocking assignments in
an always block as occurring in a separate simulation event as the non-blocking
assignment. This process makes some signals jump registers, potentially leading
to total protonic reversal. That's bad.

Sequential statements for state assignments should only contain reset values and
a next-state to state assignment, use a separate combinational-only block to
generate that next-state value.

A correctly implemented 8-bit register with an initial value of "0xAB" would be
implemented:

&#x1f44d;
```systemverilog {.good}
logic foo_en;
logic [7:0] foo_q, foo_d;

always_ff @(posedge clk or negedge rst_ni) begin
  if (!rst_ni) begin
    foo_q <= 8'hab;
  end else if (foo_en) begin
    foo_q <= foo_d;
  end
end
```

Do not allow multiple non-blocking assignments to the same bit.

Example:

&#x1f44e;
```systemverilog {.bad}
if (cond1) begin
  abc <= 4'h1;
end

if (cond2) begin
  abc <= 4'h2;
end
```

If both cond1 and cond2 are true, the Verilog standard says that the second
assignment will take effect, but this is a style violation.

Even if `cond1` and `cond2` are mutually exclusive, make the second `if` into an
`else if`.

Exception: It is fine to set default values first, then specific values.
However, it is preferred to do this work in a separate combinational block with
explicit blocking assignments.

Example:

```systemverilog
always_ff @(posedge clk or negedge rst_ni) begin
  if (!rst_ni) begin
    state_q <= StIdle;
  end else begin
    state_q <= state_d;
  end
end

always_comb begin
  state_d = state_q;    // default assignment next state is present state
  unique case (state_q)
    StIdle: state_d = StInit;       // Idle State move to Init
    StInit: begin                   // Initialize calculation
      if (conditional) begin
        state_d = StIdle;
      end else begin
        state_d = StCalc;
      end
    end
    StCalc: begin                   // Perform calculation
      if (conditional) begin
        state_d = StResult;
      end
    end
    StResult: state_d = Idle;
    default: ;
  endcase
end
```

Keep work in sequential blocks simple. If a sequential block becomes
sufficiently complicated, consider splitting the combinational logic into a
separate combinational (`always_comb`) block. Ideally, sequential blocks should
contain only a register instantiation, with perhaps a load enable or an
increment.

#### Don't Cares (`X`'s)

***The use of `X` literals in RTL code is strongly discouraged. RTL must not
assert `X` to indicate "don't care" to synthesis in any case.  In order to flag
and detect invalid conditions, rather than assign and propagate `X` values,
designs should fully define all signal values and make extensive use of SVAs to
indicate the invalid conditions.***

If not strictly controlled, the use of `X` assignments in RTL to flag invalid or
don't care conditions can lead to simulation/synthesis mismatches.

Instead of assigning and propagating `X` in order to flag and detect invalid
conditions, it is encouraged to make **extensive use of SVAs**. The added
benefits of this design practice are that:

- No special code style is required to properly propagate `X` conditions,
- The chance of accidentally introducing simulation/synthesis mismatches is
  systematically reduced,
- Simulation fails quickly and less signal backtracking is needed to root-cause
  bugs,
- In several cases, formal property verification (FPV) can be used to prove
  whether these SVAs can always be fulfilled,
- In a security context, deterministic/defined behavior is desired, even for
  illegal/invalid/unreachable input combinations (sometimes stated more tersely
  as "for security-critical designs, there are no don't-cares").

The solution presented here has similarities with the approaches presented in
["Being Assertive With Your X"](http://www.lcdm-eng.com/papers/snug04_assertiveX.pdf)
by Don Mills.

Note that although don't cares can be used to indicate possible optimization
opportunities to the synthesis tool, it is debatable whether the gains in logic
reduction are significant enough to outweigh the possible simulation/synthesis
mismatch issues that the use of `X` literals may entail (especially with the
gate-counts available in today's technologies).


##### Catching errors where invalid values are consumed

For an internally-generated signal that could be invalid (but not driven to `X`)
and is used to trigger some action (such as a register write-enable), it is
recommened to add an assert to check that when the enable is true, the signal is
valid. This triggers a simple to diagnose failure when an invalid value has been
accidentally used.

```systemverilog

logic reg_addr;
logic reg_wr_en;

// internal logic which generates reg_addr/reg_wr_en reg_en_addr will never
// be X but must be ignored if reg_wr_en == 0
assign reg_addr = ...
assign reg_wr_en = ...

...

// trigger some specific action when a certain register is written
logic special_reg_en;

assign special_reg_en = (reg_addr == SPECIAL_REG_ADDR) & reg_wr_en;

// Aim to keep RHS of implication as broad as possible
`ASSERT(NoSpecialRegEnWithoutRegEn, special_reg_en |-> reg_wr_en);
```

Where the value and its validity signal are generated by a DV environment which
will drive `X` on invalid signals an `` `ASSERT_KNOWN `` suffices.

```systemverilog
module mymod (
  input [7:0] external_addr_i,
  input       external_wr_en_i
);

  logic special_action_en;

  assign special_action_en =
      (external_addr_i == SPECIAL_ADDR) & external_wr_en_i;

  `ASSERT_KNOWN(special_action_en)

endmodule
```

##### Specific Guidance on Case Statements and Ternaries

To comply with this style, RTL must place `` `ASSERT_KNOWN`` assertions on all
module outputs, with the exception of signals that may implicitly be `X` at the
beginning of the simulation, such as FIFO, SRAM or register file outputs.

```systemverilog
module mymod (
  input        ina_i,
  input        inb_i,
  output logic out_o
);
  assign out_o = ina_i ^ inb_i;
  `ASSERT_KNOWN(OutKnown_A, out_o, clk_i, !rst_ni)
endmodule : mymod
```

Further, it is encouraged to add assertions to the signals forming conditions of
case statements, ternaries or if/else statements. The assertion style is at the
designer's discretion, and can range from simple `` `ASSERT_KNOWN``  to fully
functional assertions, as shown in the following examples:

```systemverilog
typedef enum logic [1:0] {mode0, mode1, mode2} state_e;
state_e sel;

// encouraged
`ASSERT_KNOWN(SelKnown_A, sel)
always_comb begin
  out0 = '0;
  out1 = '0;
  unique case (sel)
    mode1: out0 = foo;
    mode2: out1 = bar;
    default: ;
  endcase
end

// optional, but more explicit
// not always applicable
`ASSERT(MainFsmCase_A, sel inside {mode0, mode1, mode2}, clk_i, !rst_ni)
always_comb begin
  out0 = '0;
  out1 = '0;
  unique case (sel)
    mode1: out0 = foo;
    mode2: out1 = bar;
    default: ;
  endcase
end
```

In the context of ternary statements, the following are encouraged examples:

```systemverilog
// encouraged
`ASSERT_KNOWN(ModeKnown_A, mode_i, clk_i, !rst_ni)
`ASSERT_KNOWN(LenKnown_A, len_i, clk_i, !rst_ni)
// assign '0 for all other combinations
assign val = (mode_i == ENC)                    ? 8'h01 :
             (mode_i == DEC && len_i == LEN128) ? 8'h36 :
             (mode_i == DEC && len_i == LEN192) ? 8'h80 :
             (mode_i == DEC && len_i == LEN256) ? 8'h40 : 8'h00;

// optional, but more explicit
`ASSERT(ValSelValid_A, mode_i == ENC || mode_i == DEC &&
    len_i inside {LEN128, LEN192, LEN256}, clk_i, !rst_ni)
// using one of the valid outputs for other combinations (saves logic)
assign val = (mode_i == ENC)                    ? 8'h01 :
             (mode_i == DEC && len_i == LEN128) ? 8'h36 :
             (mode_i == DEC && len_i == LEN192) ? 8'h80 :
             (mode_i == DEC && len_i == LEN256) ? 8'h40 : 8'h01;
```

Note that there are cases where the input into a case or ternary could be `X`
but only under circumstances where it doesn't matter as the output will be
ignored as some valid signal that qualifies the input is not set. For example
the input may be fed directly from a memory or from a top-level input that a DV
environment drives to `X`. A plain `` `ASSERT_KNOWN `` will not work under these
circumstances and it is appropriate to use an assert with some qualifying valid
instead:

```systemverilog
`ASSERT(AddrKnownIfValid, addr_valid |-> !$isunknown(addr))
always_comb begin
  out = '0
  unique case (addr[1:0])
    ConstAddr1: out = foo;
    ConstAddr2: out = bar;
    default:    out = baz;
  endcase
end
```

The aim should be to make the qualifying valid signal as wide reaching as
possible rather than narrowing down the `X` check more than is required:

&#x1f44e;
```systemverilog {.bad}
`ASSERT(AddrKnownIfValid,
  addr_valid & internal_condition_1 & internal_condition_2 |->
  !$isunknown(addr))
```

##### Dynamic Array Indexing

It should be noted that dynamic array indexing operations can implicitly lead to
`X`. This should be avoided if possible by either aligning indexed arrays to
powers of 2 or by adding guarding if statements around the indexing operation.
These solutions are illustrated in the following examples.


&#x1f44e;
```systemverilog {.bad}
logic selected;
logic [3:0] idx;
logic [11:0] foo; // problematic

assign foo = {12'b1010_1111_0000};
assign selected = foo[idx];
```

&#x1f44d;
```systemverilog {.good}
logic selected;
logic [3:0] idx;
logic [15:0] foo; // aligned to powers of two

assign foo = {4'b0000, 12'b1010_1111_0000};
assign selected = foo[idx];
```

&#x1f44d;
```systemverilog {.good}
logic selected;
logic [3:0] idx;
logic [11:0] foo;

assign foo = {12'b1010_1111_0000};

// guarding if statement
assign selected = (idx < $bits(foo)) ? foo[idx] : 1'b0;
```

#### Combinational Logic

***Avoid sensitivity lists, and use a consistent assignment type.***

Use `always_comb` for SystemVerilog combinational blocks. Use `always @*` if
only Verilog-2001 is supported. Never explicitly declare sensitivity lists for
combinational logic.

Prefer assign statements wherever practical.

Example:

```systemverilog
assign final_value = xyz ? value_a : value_b;
```

Where a case statement is needed, enclose it in its own `always_comb` block.

Synthesizable combinational logic blocks should only use blocking assignments.

Do not use three-state logic (`Z` state) to accomplish on-chip logic such as
muxing.

Do not infer a latch inside a function, as this may cause a
simulation/synthesis mismatch.

#### Case Statements

***Avoid case-modifying pragmas. `unique case` is the best
practice. Always define a default case.***

Never use either the `full_case` or `parallel_case` pragmas. These pragmas can
easily cause simulation/synthesis mismatches.

Here is an example of a style-compliant full case statement:

```systemverilog
always_comb begin
  unique casez (select)
    3'b000: operand = accum0 >> 0;
    3'b001: operand = accum0 >> 1;
    3'b010: operand = accum1 >> 0;
    3'b011: operand = accum1 >> 1;
    3'b1??: operand = regfile[select[1:0]];
    default: operand = '0; // assign a default
  endcase
end
```

The `unique` prefix is recommended before all case statements, as it creates
simulation assertions that can catch certain mistakes. In some cases, `priority`
may be used instead of `unique`, though in such cases, cascaded ternary
structures should be the preferred way of representing priority encoders as
they are a more readable representation for priority encoders.

Be sure to use `unique case` correctly. In particular, make sure that:

  - a `default:` statement is **always** included in order to avoid accidental
  inference of latches, even if all cases are covered. In simulation, a case
  expression that evaluates to `X` will not match any case and will behave as a
  latch, leading to different behavior than synthesis if no default is specified.

  - if no default assignments are given before the case statement as shown in
  the example above, any variables assigned in one case item must be assigned in
  all case items, including the `default:`. Failing to do this can lead to a
  simulation/synthesis mismatch as described in [Don Mills' paper][yalagp].

The following is a different example showing a style-compliant case statement
variant that is frequently used for describing the next-state logic of a finite
state machine. What is different from the previous example is that the default
assignments are put before the `unique case` block, thus making it possible to
omit common assignments in the individual cases further below. If it weren't for
the common default assignments before the case statement, all variables would
have to be assigned a value in all cases and in the `default:` in order to
prevent simulation/synthesis mismatches.

```systemverilog
always_comb begin
  // common default assignments
  state_d = state_q;
  outa = 1'b0;
  outb = 1'b0;
  outc = 1'b0;

  unique case (state_q)
    Idle: begin
      state_d = Work;
      outa = in0;
    end
    Work: begin
      state_d = Wait;
      outb = in1;
    end
    Wait: begin
      state_d = Idle;
      outc = in2;
    end
    // always include a default case
    // empty default permissible due to defaults before case block
    default: ;
  endcase
end
```

##### Wildcards in case items

Use `case` if wildcard operator behavior is not needed.
Use `case inside` if wildcard operator behavior is needed.
Use `casez` if wildcard operator behavior is needed and Verilog-2001 compatibility is required.

When expressing a wildcard in a case item, use the '?' character since it more
clearly expresses the intent.

`casex` should not be used. `casex` implements a symmetric wildcard operator
such that an `X` in the case expression may match one or more case items.
`casez` only treats high-impedance states (`Z` or `?`) as a wildcard, and
performs exact matches for undriven `X` inputs. While this does not completely
fix the problems with symmetric wildcard matching, it is harder to accidentally
produce a `Z` input than an `X` input, so this form is preferred.
`case inside` does not treat either `X` or `Z` in the case expression as a
wildcard, so this form is preferred over `casez`.

References:

*   Don Mills, [Yet Another Latch and Gotchas Paper][yalagp]
*   Clifford Cummings, [full\_case parallel\_case, the Evil Twins of Verilog Synthesis][twinevils]
*   Clifford Cummings, [SystemVerilog's priority & unique][priuniq]
*   Sutherland, Mills, and Spear, [Gotcha Again: More Subtleties in the Verilog and SystemVerilog Standards That Every Engineer Should Know][gotagain]

[yalagp]: http://www.lcdm-eng.com/papers/snug12_Paper_final.pdf
[twinevils]: http://www.sunburst-design.com/papers/CummingsSNUG1999Boston_FullParallelCase_rev1_1.pdf
[priuniq]: http://www.sunburst-design.com/papers/CummingsSNUG2005Israel_SystemVerilog_UniquePriority.pdf
[gotagain]: http://www.lcdm-eng.com/papers/snug07_Verilog%20Gotchas%20Part2.pdf

#### Generate Constructs

***Always name your generated blocks.***

When using a generate construct, always explicitly name each block of generated
code. Name each possible outcome of the generating if statement, and name the
iterated block of a generating for statement.

This ensures that generated hierarchical signal names are consistent across
different tools.

Generate and all named code blocks should use `lower_snake_case`. A space should
be placed between `begin` and the code block name.

Example of a conditional generate construct:

&#x1f44d;
```systemverilog {.good}
if (TypeIsPosedge) begin : posedge_type
  always_ff @(posedge clk) foo <= bar;
end else begin : negedge_type
  always_ff @(negedge clk) foo <= bar;
end
```

Example of a loop generate construct:

&#x1f44d;
```systemverilog {.good}
for (genvar ii = 0; ii < NumberOfBuses; ii++) begin : my_buses
  my_bus #(.index(ii)) i_my_bus (.foo(foo), .bar(bar[ii]));
end
```

Do not wrap a generate construct with an additional `begin` block.

Do not use generate regions {`generate`, `endgenerate`}.

#### Signed Arithmetic

***Use the available signed arithmetic constructs wherever signed
arithmetic is used.***

When it's necessary to convert from unsigned to signed, use the `signed'` cast
operator (`$signed` in Verilog-2001).

If any operand in a calculation is unsigned, Verilog implicitly casts all
operands to unsigned and generates a warning. There should not be any
signed-to-unsigned warnings from either the simulation or synthesis tools if all
unsigned variables are properly casted.

Example of implicit signed-to-unsigned casting:

```systemverilog
logic signed [7:0]  a;
logic               incr;
logic signed [15:0] sum1, sum2, sum3;
initial begin
  a = 8'sh80;                        // a = -128
  incr = 1'b1;
  sum1 = a + incr;                   // bad:  sum1 = 16'h0081 ( 129)
  sum2 = a + signed'({1'b0, incr});  // good: sum2 = 16'hFF81 (-127)
  sum3 = a + 8'sh01;                 // good: sum3 = sum2 (more straightforward)
end
```

In the above example, the fact that `incr` is unsigned causes `a` to be
evaluated as unsigned as well. The `sum1` evaluation is surprising and is
flagged by a warning that should not be ignored.

#### Number Formatting

***Prefix printed binary numbers with `0b`. Prefix printed hexadecimal
numbers with `0x`. Do not use prefixes for decimal numbers.***

When formatting text representations of numbers for log files, make it clear
what data you are including.

Make the base of a printed number clear. Only print decimal numbers without
modifiers. Use a `0x` prefix for hexadecimal and `0b` prefix for binary.

Decode individual fields of large structures individually, instead of expecting
the user to manually decode raw values.

&#x1f44d;
```systemverilog {.good}
$display("0x%0x", some_hex_value);
$display("0b%0b", some_binary_value);
$display("%0d",   some_decimal_value);
```

&#x1f44e;
```systemverilog {.bad}
$display("%0x",   some_hex_value);
$display("%0b",   some_binary_value);
$display("0d%0d", some_decimal_value);
```

When assigning constant values, it is preferred to use underscore notation for
hex or binary bit strengths of length beyond 8 for better readability. Zero
prepending is not required unless it improves readability. Declare constants in
the format (binary, hex, decimal) they are typically displayed in.


&#x1f44d;
```systemverilog {.good}
logic [15:0] val0, val1, val2;
logic [39:0] addr0, addr1;

always_comb begin
  val0 = 16'h0;
  if (condition1) begin
    val1  = 16'b0010_0011_0000_1101;
    val2  = 16'b0010_1100_0000_0000;
    addr1 = 40'h00_1fc0_0000;
    addr2 = 40'h00_efc0_0000;
  end else begin
    val0  = 16'hffff;
    val1  = 16'b1010_0011_0110_1001;
    val2  = 16'b1110_1100_1111_0110;
    addr1 = 40'h40_8000_0000;
    addr2 = 40'h41_c000_0000;
  end
end
```

#### Functions and Tasks

The following section applies to synthesizable RTL only. See the [Coding Style
Guide for Design Verification](DVCodingStyle.md) for DV usage.

***In synthesizable RTL the use of functions is allowed, provided they are declared
`automatic`. Tasks should not be used.***

Functions must be declared in either a package or inside a module. A package is
appropriate where the function relates to other definitions in the package and
could be useful to multiple modules (even if it's currently only used by one). A
module is appropriate where the function specifically relates to the internals
of that module.

Functions should aim to conceptually represent a reusable block of combinational
logic.

Storage types must be explicitly declared for all arguments and the function
return value. All types must be 4-state data types, either `logic` or types
derived from `logic` (such as appropriate `struct`, `enum` or `typedef` types).

Do not use `output`, `inout`, or `ref` on function arguments. All functions
should only consume inputs and produce one output. `input` is the default and is
not required on the function arguments.


&#x1f44e;
```systemverilog {.bad}
// - Doesn't have explicit storage type on `a` or `b` or return type
// - `b` being used as `output` argument
// - `input` not required on `a`
function automatic [2:0] foo(input [2:0] a, [2:0] b);
  b = b + 1;
  return a + b;
endfunction
```

&#x1f44e;
```systemverilog {.bad}
// - Doesn't have explicit storage type on `a`, `b` or `c`
// - Uses `output` on `c`
// - `input` not required on `a` and `b`
function automatic logic [2:0] foo(input [2:0] a, input [2:0] b, output [2:0] c);
  c = a - b;
  return a + b;
endfunction
```

&#x1f44e;
```systemverilog {.bad}
// - Uses 2-state data type `int` for `a`
function automatic logic [2:0] foo(int a, logic [2:0] b);
  return a + b;
endfunction
```

&#x1f44d;
```systemverilog {.good}
function automatic logic [2:0] foo(logic [2:0] a, logic [2:0] b);
 return a ^ b;
endfunction
```

&#x1f44d;
```systemverilog {.good}
typedef logic [2:0] bar_t;

typedef struct packed {
  logic [2:0] field;
} baz_t;

function automatic logic [2:0] foo(bar_t a, baz_t b);
  return a + b.field;
endfunction
```

Data should be returned from a function using an explicit `return result` style.
Do not use a `function_name = result` style.

&#x1f44e;
```systemverilog {.bad}
function automatic logic [2:0] foo(logic [2:0] a, logic [2:0] b);
  if (a == 3'd2) begin
    foo = b;
  end else begin
    foo = a ^ b;
  end
endfunction
```

&#x1f44d;
```systemverilog {.good}
function automatic logic [2:0] foo(logic [2:0] a, logic [2:0] b);
  logic [2:0] result;

  if (a == 3'd2) begin
    result = b;
  end else begin
    result = a ^ b;
  end

  return result;
endfunction
```

All local variables must be assigned in all code paths, either through an
initial assignment or through the use of `else` and `default:` for `if` and
`case` statements.

&#x1f44d;
```systemverilog {.good}
function automatic logic [2:0] foo(logic [2:0] a, logic [2:0] b);
  logic [2:0] local_var_1;
  logic [2:0] local_var_2;

  local_var_1 = 3'd0;

  if (a == 0) begin
    local_var_1 = 3'd2;
  end

  unique case(b)
    3'd0:    local_var_2 = 3'd1;
    3'd1:    local_var_2 = 3'd3;
    default: local_var_2 = 3'd0;
  endcase

  return local_var_1 + local_var_2;
endfunction
```

&#x1f44e;
```systemverilog {.bad}
function automatic logic [2:0] foo(logic [2:0] a, logic [2:0] b);
  logic [2:0] local_var_1;
  logic [2:0] local_var_2;

  if (a == 0) begin
    local_var_1 = 3'd2;
  end

  unique case(b)
    3'd0:    local_var_2 = 3'd1;
    3'd1:    local_var_2 = 3'd3;
  endcase

  return local_var_1 + local_var_2;
endfunction
```

Functions should not reference any non-local signals or variables outside their
scope. Avoiding non-local references improves readability and helps reduce
simulation/synthesis mismatches. Accessing non-local parameters and constants
is allowed.

&#x1f44e;
```systemverilog {.bad}
// - Incorrect because `mem` is not local to get_mem()
// - Incorrect because `in_i` is not local to get_mem()
module mymod (
  input   logic [7:0] in_i,
  output  logic [7:0] out_o
);

logic [7:0] mem[256];

function automatic logic [7:0] get_mem();
  return mem[in_i];
endfunction

assign out_o = get_mem();

endmodule
```

&#x1f44d;
```systemverilog {.good}
// - Correct because `MagicValue` is a parameter
// - Correct because `my_pkg::OtherMagicValue` is a parameter
// - Correct because `in_i` passed as an argument
module mymod (
  input   logic [7:0] in_i,
  output  logic [7:0] out_o
);

localparam [7:0] MagicValue = 1;

function automatic logic is_magic(logic [7:0] v);
  return (v == MagicValue) || (v == my_pkg::OtherMagicValue);
endfunction

assign out_o = is_magic(in_i);

endmodule
```

#### Problematic Language Features and Constructs

These language features are considered problematic and their use is discouraged
unless otherwise noted:

-   Interfaces.
-   The `alias` statement.

##### Floating begin-end blocks

The use of generate blocks other than `for` loop, `if`, or `case` generate
constructs is not LRM compliant. While such usage might be accepted by some
tools, this guide prohibits such "bare" generate blocks. Note that the similar
"sequential block" construct is LRM compliant and allowed.

&#x1f44e;
```systemverilog {.bad}
module foo (
  input bar,
  output foo
);
  begin // illegal generate block
    assign foo = bar;
  end
endmodule
```

##### Hierarchical references

The use of hierarchical references in synthesizable RTL code is prohibited.
Certain synthesis tools indeed support hierarchical references, while some
tools error out and others may silently ignore them potentially leading to
simulation/synthesis mismatches.

An exemption to this is the case where the hierarchical references are guarded
by macros to remove them for synthesis, e.g., as part of SystemVerilog
assertions (SVAs).

&#x1f44e;
```systemverilog {.bad}

module mymod_int (
  input        in0_i,
  input        in1_i,
  input        in2_i,
  output logic out_o
);

  logic int;
  assign int   = in0_i & in1_i;
  assign out_o = in2_i | int;

endmodule

module mymod (
  ...
);

  mymod_int u_mymod_int (
    .in0_i,
    .in1_i,
    .in2_i,
    .out_o
  );

  // Hierarchical references are prohibited in synthesizable RTL code.
  assign int_o = u_mymod_int.int;

endmodule
```

### Design Conventions

#### Summary

The key ideas in this section include:

*   Declare all signals and use `logic`: `logic foo;`
*   Packed arrays are little-endian: `logic [7:0] byte;`
*   Unpacked arrays are big-endian: `byte_t arr[0:N-1];`
*   Prefer to register module outputs.
*   Declare FSMs consistently.

#### Declare all signals

***Do not rely on inferred nets.***

All signals **must** be explicitly declared before use. All declared signals
must specify a data type. A correct design contains no inferred nets.

#### Use `logic` for synthesis

***Use `logic` for synthesis. `wire` is allowed when necessary.***

All signals in synthesizable RTL must be implemented in terms of 4-state data
types. This means that all signals must ultimately be constructed of nets with
the storage type of `logic`. While SystemVerilog does provide other data
primitives with 4-state storage (ie. `integer`), those primitives are prone to
misunderstandings and misuse.

For example:

&#x1f44d;
```systemverilog {.good}
logic signed [31:0] x_velocity;  // say what you mean: a signed 32-bit integer.
typedef logic [7:0] byte_t;
```

&#x1f44e;
```systemverilog {.bad}
bit signed [63:0] stars_in_the_sky;  // 2-state logic doesn't belong in RTL
int grains_of_sand;  // Or wait, did I mean integer?  Easy to confuse!
```

It is permissible to use wire as a short-hand to both declare a net and perform
continuous assignment. Take care not to confuse continuous assignment with
initialization. For example:

&#x1f44d;
```systemverilog {.good}
wire [7:0] sum = a + b;  // Continuous assignment
```

&#x1f44e;
```systemverilog {.bad}
logic [7:0] sum = a + b; // Initialization (not synthesizable)
```

`sum` is initialized to sum of initial values of a and b.

&#x1f44d;
```systemverilog {.good}
logic [7:0] acc = '0;    // Initialization (synthesizable on some FPGA tools)
```

There are exceptions for places where `logic` is inappropriate. For example,
nets that connect to bidirectional (`inout`) ports must be declared with `wire`.
These exceptions should be justified with a short comment.

It is permissible for DV (Design Verification) to make use of 2-state
logic, but all interfaces between 4-state and 2-state signals must assert
a check for `X` on the 4-state net before resolving to a 2-state variable.

#### Logical vs. Bitwise

***Prefer logical constructs for logical comparisons, bit-wise for data.***

Logical operators (`!`, `||`, `&&`, `==`, `!=`) should be used for all
constructs that are evaluating logic (true or false) values, such as
if clauses and ternary assignments.  Prefer bit-wise operators (`~`, `|`,
`&`, `^`) for all data constructs, even if scalar. Exceptions can be made
where it is clear that the evaluated expression is to be used in a logical
context.

:+1:
```systemverilog {.good}
always_ff @(posedge clk_i or negedge rst_ni) begin
  if (!rst_ni) begin
    reg_q <= '0;
  end else begin
    reg_q <= reg_d;
  end
end

always_comb begin
  if (bool_a || (bool_b && !bool_c) begin
    x = 1'b1;
  end else begin
    x = 1'b0;
end

assign z = ((bool_a != bool_b) || bool_c) ? a : b;
assign y = (a & ~b) | c;
```

:-1:
```systemverilog {.bad}
always_ff @(posedge clk_i or negedge rst_ni) begin
  if (~rst_ni) begin
    reg_q <= '0;
  end else begin
    reg_q <= reg_d;
  end
end

always_comb begin
  if (bool_a | (bool_b & ~bool_c) begin
    x = 1'b1;
  end else begin
    x = 1'b0;
end

assign z = ((bool_a ^ bool_b) | bool_c) ? a : b;
assign y = (a && !b) || c;
```

:+1:
```systemverilog
// allowed logical assignment for boolean test
assign request_valid = !fifo_empty && data_available;

always_comb begin
  if (request_valid) begin
    output_valid = 1'b1;
  end else begin
    output_valid = 1'b0;
  end
end
```


#### Packed Ordering

***Bit vectors and packed arrays must be little-endian.***

When declaring bit vectors and packed arrays, the index of the most-significant
bound (left of the colon) must be greater than or equal to the least-significant
bound (right of the colon).

This style of bit vector declaration keeps packed variables little-endian.

For example:

```systemverilog
typedef logic [7:0] u8_t;
logic [31:0] u32_word;
u8_t [1:0] u16_word;
u8_t byte3, byte2, byte1, byte0;
assign u16_word = {byte1, byte0};
assign u32_word = {byte3, byte2, u16_word};
```

#### Unpacked Ordering

***Unpacked arrays must be big-endian.***

Declare unpacked arrays in big-endian fashion (for instance, `[n:m]` where `n <=
m`). Never declare an unpacked array in little-endian order, such as
`[size-1:0]`.

Declare zero-based unpacked arrays using the shorter notation `[size]`. It is
understood that `[size]` is equivalent to the big-endian declaration
`[0:size-1]`.

```systemverilog
logic [15:0] word_array[3] = '{word0, word1, word2};
```

#### Finite State Machines

***State machines use an enum to define states, and be implemented with
two process blocks: a combinational block and a clocked block.***

Every state machine description has three parts:

1.  An enum that declares and describes the states.
1.  A combinational process block that decodes state to produce next state and
    other combinational outputs.
1.  A clocked process block that updates state from next state.

*Enumerating States*

The enum statement for the state machine should list each state in the state
machine. Comments describing the states should be deferred to case statement in
the combinational process block, below.

States should be named in `UpperCamelCase`, like other
[enumeration constants](#enumerations).

Barring special circumstances, the initial idle state of the state
machines will be named `Idle` or `StIdle`. (Alternate names are acceptable
if they improve clarity.)

Ideally, each module should only contain one state machine. If your module needs
more than one state machine, you will need to add a unique prefix (or suffix) to
the states of each state machine, to distinguish which state is associated with
which state machine. For example, a module with a "reader" machine and a
"writer" machine might have a `StRdIdle` state and a `StWrIdle` state.

*Combinational Decode of State*

The combinational process block should contain:

-   A case statement that decodes state to produce next state and combinational
    outputs. For clarity, only cases where the output value deviates from the
    default should be coded.
-   Before the case statement should be a block of code that defines default
    values for every combinational output, including "next state."
-   The default value for the "next state" variable should be the current state.
    The case statement that decodes state will then only assign to "next state"
    when transitioning between states.
-   Within the case statement, each state alternative should be preceded with a
    comment that describes the function of that state within the state machine.

*The State Register*

No logic except for reset should be performed in this process. The state
variable should latch the value of the "next state" variable.

*Other Guidelines*

When possible, try to choose state names that differ near the beginning of their
name, to make them more readable when viewing waveform traces.

*Example*

&#x1f44d;
```systemverilog {.good}
// Define the states
typedef enum {
  StIdle, StFrameStart, StDynInstrRead, StBandCorr, StAccStoreWrite, StBandEnd
} alcor_state_e;

alcor_state_e alcor_state_d, alcor_state_q;

// Combinational decode of the state
always_comb begin
  alcor_state_d = alcor_state_q;
  foo = 1'b0;
  bar = 1'b0;
  bum = 1'b0;
  unique case (alcor_state_q)
    // StIdle: waiting for frame_start
    StIdle:
      if (frame_start) begin
        foo = 1'b1;
        alcor_state_d = StFrameStart;
      end
    // StFrameStart: Reset accumulators
    StFrameStart: begin
      // ... etc ...
    end
    // may be empty or used to catch parasitic states
    default: alcor_state_d = StIdle;
  endcase
end

// Register the state
always_ff @(posedge clk or negedge rst_n) begin
  if (!rst_n) begin
    alcor_state_q <= StIdle;
  end else begin
    alcor_state_q <= alcor_state_d;
  end
end
```

#### Active-Low Signals

***The `_n` suffix indicates an active-low signal.***

If active-low signals are used, they must have the `_n` suffix in their
name. Otherwise, all signals are assumed to be active-high.

#### Differential Pairs

***Use the `_p` and `_n` suffixes to indicate a differential pair.***

For example, `in_p` and `in_n` comprise a differential pair set.

#### Delays

***Signals delayed by a single clock cycle should end in a `_q` suffix.***

If one signal is only a delayed version of another signal, the `_q` suffix
should be used to indicate this relationship.

If another signal is then delayed by another clock cycle, the next signal should
be identifed with the `_q2` suffix, and then `_q3` and so on.

Example:

```systemverilog
always_ff @(posedge clk) begin
  data_valid_q <= data_valid_d;
  data_valid_q2 <= data_valid_q;
  data_valid_q3 <= data_valid_q2;
end
```

#### Wildcard import of packages

The wildcard import syntax, e.g. `import ip_pkg::*;` is only allowed where the
package is part of the same IP as the module that uses that package.  Wildcard
import statement must be placed in the module header or in the module body.

&#x1f44d;
```systemverilog {.good}
// mod_a_pkg.sv and mod_a.sv are in the same IP.
// Packages can be imported in the module declaration if access to
// unqualified types is needed in the port list.

// mod_a_pkg.sv
package mod_a_pkg;

  typedef struct packed {
    ...
  } a_req_t;
endpackage

// mod_a.sv
module mod_a
  import mod_a_pkg::*;
(
  ...
  a_req_t a_req,
  ...
);

endmodule
```

&#x1f44d;
```systemverilog {.good}
// mod_a
module mod_a ();

  // mod_a_pkg.sv and mod_a.sv are in the same IP.
  import mod_a_pkg::*;

  ...

  a_req_t a_req;

endmodule
```

Other than the cases above, wildcard imports are not allowed. For instance,
the example below may create a name collision in the module following `mod_a`
in the source list.

&#x1f44e;
```systemverilog {.bad}
// mod_a.sv
import mod_a_pkg::*; // not allowed: imported to $root scope.

module mod_a ();

endmodule
```

Other bad examples:

&#x1f44e;
```systemverilog {.bad}
// wildcard import for other packages outside of the IP
module mod_a import mod_b_pkg::*; ();
```

&#x1f44e;
```systemverilog {.bad}
module mod_a ();

  // not allowed: wildcard import of a package from a different IP
  import mod_b_pkg::*;

endmodule
```

#### Assertion Macros

It is encouraged to use SystemVerilog assertions (SVAs) throughout the design to
check functional correctness and flag invalid conditions. In order to increase
productivity and keep the assertions short and concise, the following assertion
macros can be used:

```systemverilog
// immediate assertion, to be placed within a process.
`ASSERT_I(<name>, <property>)
// immediate assertion wrapped within an initial block. can be used for things
// like parameter checking.
`ASSERT_INIT(<name>, <property>)
// concurrent assertion to be used for functional assertions.
`ASSERT(<name>, <property>, <clk>, <reset condition>)
// concurrent assertion that checks that a signal has a known value after reset
// (i.e. that the signal is not `X`).
`ASSERT_KNOWN(<name>, <signal>, <clk>, <reset condition>)
```

An implementation of these macros (including other useful variations thereof)
can be found here:
https://github.com/lowRISC/opentitan/blob/master/hw/ip/prim/rtl/prim_assert.sv


##### A Note on Security Critical Applications

For security critical applications, the names of the assertion macros involved
in guarding case statements and ternaries shall be postfixed with `_SEC`. This
enables security-specific post-processing of these statements at a later stage
in the design process. In terms of functionality these macros should be
identical to the original assertions, i.e.,

```systemverilog
`define ASSERT_SEC `ASSERT
`define ASSERT_I_SEC `ASSERT_I
`define ASSERT_KNOWN_SEC `ASSERT_KNOWN
```

More security assertion and coding style guidance will be given in a separate
document, soon.

### Appendix - Condensed Style Guide

This is a short summary of the Comportable style guide. Refer to the main text
body for explanations examples, and exceptions.

#### Basic Style Elements

* Use SystemVerilog-2012 conventions, files named as module.sv, one file
  per module
* Only ASCII, **100** chars per line, **no** tabs, **two** spaces per
  indent for all paired keywords.
* C++ style comments `//`
* For multiple items on a line, **one** space must separate the comma
  and the next character
* Include **whitespace** around keywords and binary operators
* **No** space between case item and colon, function/task/macro call
  and open parenthesis
* Line wraps should indent by **four** spaces
* `begin` must be on the same line as the preceding keyword and end
  the line
* `end` must start a new line

#### Construct Naming

* Use **lower\_snake\_case** for instance names, signals, declarations,
  variables, types
* Use **UpperCamelCase** for tunable parameters, enumerated value names
* Use **ALL\_CAPS** for constants and define macros
* Main clock signal is named `clk`. All clock signals must start with `clk_`
* Reset signals are **active-low** and **asynchronous**, default name is
  `rst_n`
* Signal names should be descriptive and be consistent throughout the
  hierarchy

#### Suffixes for signals and types

* Add `_i` to module inputs, `_o` to module outputs or `_io` for
  bi-directional module signals
* The input (next state) of a registered signal should have `_d` and
  the output `_q` as suffix
* Pipelined versions of signals should be named `_q2`, `_q3`, etc. to
  reflect their latency
* Active low signals should use `_n`. When using differential signals use
  `_p` for active high
* Enumerated types should be suffixed with `_e`
* Multiple suffixes will not be separated with `_`. `n` should come first
  `i`, `o`, or `io` last

#### Language features

* Use **full port declaration style** for modules, any clock and reset
  declared first
* Use **named parameters** for instantiation, all declared ports must
  be present, no `.*`
* Top-level parameters is preferred over `` `define`` globals
* Use **symbolically named constants** instead of raw numbers
* Local constants should be declared `localparam`, globals in a separate
  **.svh** file.
* `logic` is preferred over `reg` and `wire`, declare all signals
  explicitly
* `always_comb`, `always_ff` and `always_latch` are preferred over `always`
* Interfaces are discouraged
* Sequential logic must use **non-blocking** assignments
* Combinational blocks must use **blocking** assignments
* Use of latches is discouraged, use flip-flops when possible
* The use of `X` assignments in RTL is strongly discouraged, make use of SVAs
  to check invalid behavior instead.
* Prefer `assign` statements wherever practical.
* Use `unique case` and always define a `default` case
* Use available signed arithmetic constructs wherever signed arithmetic
  is used
* When printing use `0b` and `0x` as a prefix for binary and hex. Use
  `_` for clarity
* Use logical constructs (i.e `||`) for logical comparison, bit-wise
  (i.e `|`) for data comparison
* Bit vectors and packed arrays must be little-endian, unpacked arrays
  must be big-endian
* FSMs: **no logic** except for reset should be performed in the process
  for the state register
* A combinational process should first define **default value** of all
  outputs in the process
* Default value for next state variable should be the current state

lowRISC SystemVerilog Coding Style Guide for Design Verification
----------------------------------------------------------------

This document is a supplemental Style Guide to the [lowRISC Verilog style
guide](https://github.com/lowRISC/style-guides/blob/master/VerilogCodingStyle.md),
with emphasis on writing code for Design Verification (DV) in SystemVerilog,
following the [UVM methodology](https://www.accellera.org/images//downloads/standards/uvm/uvm_users_guide_1.2.pdf).

### Introduction

This guide defines the Comportable style for DV-specific SystemVerilog code. The
goal is to use this common set of guidelines when implementing testbenches using
the UVM methodology to allow all developed Comportable DV code to be uniform,
reusable, and portable.
This document assumes previous experience and working knowledge of UVM, and
as such all included code snippets will be fairly concise.


### Naming and Style

Refer to [lowRISC Verilog naming
conventions](https://github.com/lowRISC/style-guides/blob/master/VerilogCodingStyle.md#naming)
for any general naming style guidelines. In general, common UVM testbench
components must be declared and assigned handles as follows:

| Testbench component               | Style                                        |
| --------------------------------- | -------------------------------------------- |
| Virtual interfaces                | `virtual <if_name>_if <if_name>_vif;`        |
| Environment                       | `<dut>_env env;`                             |
| Env level config object           | `rand <dut>_env_cfg cfg;`                    |
| Env coverage collection object    | `<dut>_env_cov cov;`                         |
| Agent                             | `<dut>_agent m_<dut>_agent;`                 |
| Agent level config object         | `rand <dut>_agent_cfg m_<dut>_agent_cfg;`    |
| Agent coverage collection object  | `<dut>_agent_cov cov;`                       |
| Driver                            | `<dut>_driver driver;`                       |
| Monitor                           | `<dut>_monitor monitor;`                     |
| Scoreboard                        | `<dut>_scoreboard scoreboard;`               |
| Virtual sequencer                 | `<dut>_virtual_sequencer virtual_sequencer;` |
| Sequencer                         | `<dut>_sequencer <dut>_sequencer;`           |

Additional naming guidelines:

1.  The top level testbench file that instantiates the DUT must be named `tb.sv`.
    The testbench module must be named `tb`, and the instance name of the DUT in
    `tb.sv` must be `dut`. Using this standardized naming allows universal usage
    of any supporting DV sources (coverage cfg files, and so on).
2.  When instantiating any objects, the `name` argument to `type_id::create()`
    must match the name of the variable being assigned to.
    This ensures that any reporting messages refer to the right objects.
3.  To avoid name collisions, it is recommended that global types and types defined
    within a package have unique prefixes. This includes typedefs, enumerated
    types/values, package parameters, package localparams, any functions/tasks, and
    macros. This prefixing is not necessary for any types defined within a class,
    module, or interface, as they will be scoped by the parent entity.
4.  Note that all package variables (parameters, etc.) must have a specified type.
5.  When instantiating a user-defined class member variable that is a class object,
    it is recommended (but not necessary) to follow this prefixing scheme:
    *   Prefix the instance name of the class object with `m_`, as such:

        ```systemverilog
        my_animal m_my_animal;
        ```

        This scheme does not apply to any class member variables that are
        not themselves class objects.

    *   If multiple instantiations of the class are desired without an array
        to store them, use `<class_name> m_<instance_name>` to declare a variable,
        and use an informative instance name.

        ```systemverilog
        my_animal m_my_cat;
        my_animal m_my_dog;
        my_animal m_my_fish;
        ```

    *   If an array of class handles or `logic`  is desired, choose a name such
        that it follows one of the following schemes:

        ```systemverilog
        int NUM_ANIMALS = 10;
        // This plural convention is recommended, but both are equally acceptable
        my_animal m_my_animals[NUM_ANIMALS];
        my_animal m_my_animal_array[NUM_ANIMALS];
        ```


### Directory Structure and Packages

Define one class per file, and the filename should match the name of the class.
The class files must be `` `include``-ed into the package file.
Directory structure of the UVM agent and UVM environment testbench components
along with their related files are shown below, with some additional guidance on
declaring functions from a package context.




#### `uvm_agent` directory structure

* All DV code for a particular agent will be placed under a single directory
`<block>_agent/` separate from the DV code for the corresponding environment.
* It is highly recommended that all agent directories be placed in a common area
  to create a repository of UVM agents that allows for more vertical reuse.

```systemverilog
<block>_agent/
  <block>_if.sv
  <block>_item.sv
  <block>_agent.sv
  <block>_agent_pkg.sv
  <block>_agent_cfg.sv
  <block>_agent_cov.sv
  <block>_driver.sv
  <block>_host_driver.sv (Only if block requires a separate driver for host mode)
  <block>_device_driver.sv (Only if block requires a separate driver for device mode)
  <block>_monitor.sv
  <block>_sequencer.sv
  seq_lib/
    <block>_base_seq.sv
```


#### `uvm_env` directory structure
* All DV code for the UVM environment, UVM tests, and top level block
  testbench will be placed in a directory `<dut>/dv/` in three corresponding
  subdirectories `<dut>/dv/env/, <dut>/dv/tests/, <dut>/dv/tb/`.
* The `<dut>_env_pkg` should import the `<dut>_agent_pkg`.
* All UVM virtual sequences for a given DUT will be placed under `env/seq_lib/`,
  along with a `<dut>_vseq_list.sv` file that `` `include``-es all of the virtual
  sequence files. This virtual sequence list file must be `` `include``-ed by
  `env/<dut>_env_pkg.sv`.
* If applicable, `env/<dut>_env_pkg.sv` must import the `<dut>_agent_pkg`.
* `tests/<dut>_test_pkg.sv` must import the `<dut>_env_pkg` package.
* All files `` `include``-ed into a single package must be in the same single directory.

```systemverilog
<dut>/dv/
  env/
    <dut>_env.sv
    <dut>_env_pkg.sv
    <dut>_env_cfg.sv
    <dut>_env_cov.sv
    <dut>_scoreboard.sv
    <dut>_virtual_sequencer.sv
    seq_lib/
      // These allow basic functionality to be added to the environment
      <dut>_base_vseq.sv
      <dut>_sanity_vseq.sv
  tb/
    tb.sv
  tests/
    <dut>_base_test.sv
    <dut>_test_pkg.sv
```
`<block>_agent_pkg.sv, <dut>_env_pkg.sv, <dut>_test_pkg.sv, and tb/tb.sv`
  must include these `` `include``-es and imports:

```systemverilog
`include "dv_macros.svh"
`include "uvm_macros.svh"
import uvm_pkg::*;
```

An example environment level package file for an arbitrary block `newblock` should look similar to this:

```systemverilog
package newblock_env_pkg;
  // dep packages
  import uvm_pkg::*;
  import newblock_agent_pkg::*;

  // macro includes
  `include "uvm_macros.svh"
  `include "dv_macros.svh"

  // define any parameters
  parameter int NEW_BLOCK_PARAMETER = 10;

  // define any local types/functions/tasks
  typedef enum bit {
    NewblockBooleanZero,
    NewblockBooleanTrue
  } newblock_boolean_e;

  // Functions declared within packages must be automatic
  function automatic bit newblock_test_function(newblock_boolean_e test_boolean);
    //function definition
  endfunction
endpackage
```


### UVM Guidelines

Always call `run_test()` without the test name argument. This allows command
line test overrides to be performed using `+UVM_TESTNAME=<testname>` without
having to recompile and allows testlists to be created for regression runs.


#### Class Definitions

1.  After variable declarations, register any objects and components with the
    factory using the `uvm_component_utils` and `uvm_object_utils` macros.
    *   Declare any member variables to be registered with the UVM factory field
    automation macros `uvm_field_int, uvm_field_enum, uvm_field_object,
    uvm_field_array_int`, etc. within `uvm_object/component_utils_begin` and
    `uvm_object/component_utils_end`.
2.  For all field automation macros, use `UVM_DEFAULT` as the flag argument.
    For example, if it is desired that everything except comparing and printing
    be enabled for some `rx_delay` field, the macro would look like this:

    ```systemverilog
    `uvm_field_int(rx_delay, UVM_DEFAULT | UVM_NOCOMPARE | UVM_NOPRINT)
    ```

3.  After factory registration, a constructor must be defined. Use the
    `uvm_object_new` macro for UVM objects and the `uvm_component_new` macro for UVM components.
    Both of these macros are defined in `dv_macros.svh`.
4.  Any constructors written manually should contain a call to
    `super.new(name [,parent])` as the first line. Any other lines in the
    constructor are optional.
5.  Do not add any extra arguments to the constructor other than `name` and `parent`.
6.  All objects should generally be instantiated in the `build_phase()` function
    for components, or in the beginning of the `body()` task for sequences, unless
    there is a good reason not to.
    This is to enable proper usage of `uvm_factory` overrides.
7.  When extending any user-defined component class, `super.<phase_name>_phase`
    must be called for every phase method that is being overridden.
8.  Transaction classes are usually logical representations of the data
    communicated over one or more interfaces executing a particular protocol.
    These classes:
    *   Should extend `uvm_sequence_item`.
    *   Should contain only information that is relevant to the data being
        transmitted over an interface, and not to the means of transmit.
    *   Should result in a legal transaction when randomized.


#### UVM `new()` functions

The `new()` function of any class derived from `uvm_object` must have the
default value of its `name` argument set to `""`, since the default name
argument will be set by `type_id::create()`.
The `new()` function of any class not derived from `uvm_object` must not
have default values set for its arguments.
Examples:

:+1:
```systemverilog
// class derived from uvm_object with correct default value
function new (string name = "");
  super.new(name);
endfunction : new

// class derived from uvm_component with no default values
function new(string name, uvm_component parent);
  super.new(name, parent);
endfunction : new
```

:-1:
```systemverilog
// Incorrect default value used for class derived from uvm_object
function new(string name = "my_rand_seq");
  super.new(name);
endfunction : new

// Incorrect because default values for class derived from uvm_component are provided
function new(string name = "", uvm_component parent);
  super.new(name, parent);
endfunction : new
```


#### `uvm_scoreboard` usage

Use `uvm_tlm_analysis_fifo` - can be directly connected to analysis ports,
and has an unbounded size so that writes will always succeed without blocking,
in situations where transactions need to be stored for some time before being
consumed by the scoreboard for processing.


#### `uvm_agent` usage

1.  Interface agents should contain only a sequencer, driver, monitor, and config object.
2.  Use one agent for every interface of the DUT, with an optional sequencer and
    driver whose instantiation is determined by the value of `<agent_cfg>.is_active`.
    This is placed in the agent config object to allow for better access throughout the testbench.
3.  For any DUT interfaces that have multiple operation modes
    (such as host and device modes), two drivers should be created, one for each mode,
    and arbitration done in the `uvm_agent::build_phase` function to determine
    which driver to instantiate.
    Each driver should have different sequences that correspond to it.


#### `uvm_driver` usage

1.  A driver must only communicate with one sequencer on one SystemVerilog
    interface, and should not have any analysis ports.
2.  A driver should not randomize any data received from transaction
    items sent through analysis ports.
3.  A driver must assign `X` to any buses it controls during "don't-care" clock
    cycles in which no valid transaction is present.


#### Macro Usage

The UVM library provides several macros as shortcuts for commonly used sequences
of code. In addition to this, the provided `dv_macros.svh` file defines other
utility macros for even more common code sequences.

##### Guidelines for UVM library macros

1.  All lowercase `` `uvm_... `` expressions denote library macros, and do not
    require trailing semicolons.
2.  `uvm_object_*` and `uvm_component_*` macros
    *   Use these macros to register classes with the `uvm_factory`.
3.  `uvm_field_*` macros
    *   Use these macros for members of sequence items. While these macros
        implement expensive versions of common functions required for sequence items,
        the overhead is generally not worth implementing custom versions
        for every sequence item. Additionally, these macros add a great deal of
        readability and help avoid coding mistakes with custom implementations.
        Only implement custom versions of these macros if performance becomes a
        very noticeable issue. Do not use these macros with classes derived from `uvm_component`.
4.  Do not use `uvm_do` macros. Instead, start sequence items on a sequencer
    using the following high level steps:
    *   `start_item(<sequence_item>, <priority>)`.
    *   Randomize the sequence item.
    *   `finish_item(<sequence_item>, <priority>)`.
    *   `get_response(<response>)`.

##### Guidelines for macros within `dv_macros.svh`

1.  UVM print macros - `gfn`, `gtn`, `gn`, `gmv`
    *   These macros provide a concise wrapper for `get_full_name()`,
        `get_type_name()`, `get_name()`, and `uvm_reg.get_mirrored_value()`, respectively.
        By using these it is possible to drastically reduce line length
        and improve readability.
2.  `downcast(<extended_class_handle>, <base_class_handle>)`
    *   Use this macro to cast a handle for any base class object that
        contains a handle to an extended class to the extended class type, useful
        for situations that require polymorphism.
3.  `uvm_object_new` and `uvm_component_new`
    *   Use these macros to include the `new()` constructor for classes
        derived from `uvm_object` and `uvm_component`, respectively.
        If any additional logic must be included in the constructor,
        these macros must not be used, and a constructor must be written manually.
4.  `uvm_create_obj` and `uvm_create_comp`
    *   Use these macros to call `create(<instance_name>)` and
        `create(<instance_name>, this)`, respectively.
5.  `DV_CHECK_*` comparison checking macros
    *   These macros must be used to perform checks on the input arguments
        and invoke one of the `uvm_info`, `uvm_error`, or `uvm_fatal`
        reporting macros if the check fails.
        These are much more concise than hand-writing the comparison checks and
        the corresponding UVM report macro and provide efficient readability.
    *   The severity of the invoked report macro can be specified with the
        `<uvm_severity>` argument, the default reporting macro is `uvm_error`.
    *   Append `_FATAL` to the end of these macro names to invoke variants of
        these macros that will automatically throw fatal errors upon check failure
        (e.g. `DV_CHECK_EQ_FATAL`, `DV_CHECK_LE_FATAL`, etc..).
6.  Randomization macros
    *   `dv_macros.svh` provides three sets of macros which must be used for
        all randomization functionality:
        *   `DV_CHECK_RANDOMIZE_FATAL` - Shorthand for `foo.randomize()`
            with a `uvm_fatal` check.
        *   `DV_CHECK_STD_RANDOMIZE_FATAL` - Shorthand for
            `std::randomize(foo)` with a `uvm_fatal` check.
        *   `DV_CHECK_MEMBER_RANDOMIZE_FATAL` - Shorthand for
            `this.randomize(foo)` with a `uvm_fatal` check.
    *   Variants of all three macros that allow constraints to be specified
        also exist, these macros are invoked by inserting `WITH` into the macro name:
        `DV_..._RANDOMIZE_WITH_FATAL`.
7.  `DV_EOT_PRINT_..._CONTENTS` TLM fifo display macros
    *   It is recommended to use these macros to display the status of the
        various TLM fifos and queues in the scoreboard at the end of the test
        to ensure that those data structures have been emptied. There should be no
        pending transactions that have not yet been compared before the simulation
        ends.
        If used, these macros must be used during the `check_phase`.
8.  `DV_SPINWAIT`
    *   It is recommended to use this macro in situations that require an
        isolation fork to disable some process after waiting for a specified
        amount of time, as it provides proper process isolation such as the example
        below:

        ```systemverilog
        // forked threads should be labeled if they serve a specific purpose,
        // like the isolation thread below
        fork : isolation_fork
          begin
            fork
              begin
                <specified code to execute>
              end
              begin
                <watchdog timer logic with error reporting>
              end
            join_any
            disable fork;
          end
        join
        ```

##### General macro use guidelines

1.  Macro Naming:
    *   If the macro wraps some fundamental UVM functionality and deals
        directly with UVM functions, like `uvm_component_new`, and so on, the
        macro must be named all in `lower_snake_case`.
    *   If the macro expands into a block of code that does not deal directly
        with UVM functionality, and is for convenience, like the
        `DV_CHECK_*` macros, the macro must be named in `UPPER_SNAKE_CASE`.
2.  Macro vs. Parameters:
    *   If the intent is to define a constant that is a basic data type or
        that is the result of an expression involving basic data types, a
        parameter (or localparam) must be used, depending on where the
        constants are being defined.
    *   If the intent is to abstract away a code snippet or to represent a
        slice of an array, a macro must be used.
        If the macro is defined in a local perspective, it must be undefined at
        the end of the file, otherwise it will pollute the global namespace.

##### Typical gotchas with macro usage:

While it is better to avoid macros altogether, they do make our lives easier by
shortening pieces of repeated code, in a manner that cannot be achieved with a
function or a task. In general, the following describes the best practices to
avoid common gotchas with macro usage.

1.  Always wrap macro arguments in parentheses. If the macro evaluates to an
    expression, also wrap the whole expansion in parentheses.The following
    example illustrates how failing to do this can cause an unexpected
    behavior.

    :-1:
    ```systemverilog
    `define AND(a, b) a && b

    assign x = `AND(p || q, r) || s;
    // Bad: Wrong operator precedence! This results in: p || (q && r) || s
    //      which is not equal to ((p || q) && r) || s.
    ```
    :+1:
    ```systemverilog
    `define AND(a, b) ((a) && (b))

    assign x = `AND(p || q, r) || s;
    // Good: Output in-line with the expectation.
    ```
2.  Macro usage scope and avoiding namespace collisions.

    Macros have a global scope regardless of where they are defined. Once
    compiled, they are visible to ALL subsequent sources in the same
    compilation unit as well as to all subsequent compilation units. Hence,
    care must be taken to prevent macro re-definitions. Some tools do not even
    warn about name collisions, causing unnecessary debug overhead.

    *   Macro names must be appropriately prefixed with a thematically chosen
        string. It is typical to use the file name or the package name as the
        prefix string for all macros defined within that source.

        :-1:
        ```systemverilog
        // file: dv_macros.h
        `define STRINGIFY(s) `"s`"
        // Bad: UVM library code also defines a macro with the same name.
        //      Depending on the tool, this may be flagged as an error.
        ```

        :+1:
        ```systemverilog
        // file: dv_macros.h
        `define DV_STRINGIFY(s) `"s`"
        ```

    *   If the scope of the macros defined are global in nature (useful for
        the entire testbench), then place them in a separate SystemVerilog
        header file with `` `ifndef`` guards. It must only contain macro
        definitions and nothing else. The file name must be suffixed with
        `_macros` and have the `.svh` extension to denote that it is a header
        file.

        :-1:
        ```systemverilog
        // file: dv_macros.h
        automatic function void get_nco();
          ...
        endfunction
        // Bad: Putting functions and tasks in a header file that is potentially
        //      included multiple times.

        `define DV_FOO(...) ...
        // Bad: No ifndef guard. Macro re-definition warnings will be thrown if
        //      this header file is included in multiple sources.
        ```

        :+1:
        ```systemverilog
        // file: dv_macros.svh
        `ifndef DV_FOO
          `define DV_FOO(...) ...
        `endif

        `ifndef DV_BAR
          `define DV_BAR xyz
        `endif
        ```

    *   If the scope of the macros defined is limited to a package or source
        (individual interface, module or a class), then place them at the top of
        the file. Always `` `undef`` them at the end of the file so that they
        are no longer visible to subsequent sources during compilation. Do not
        put `` `ifndef`` guards on these macros, so that the re-definitions
        if encountered, are flagged.

        :-1:
        ```systemverilog
        // file: foo_init_seq.sv
        `ifndef GET_DATA
          `define GET_DATA(baz) ...
        `endif
        // Bad: Macro-redefinition if encountered, will be ignored due to the
        //      ifndef guard. Previously defined macro is invoked instead.
        // Bad: Macro name is not specific enough.

        class foo_init_seq;
          ...
        endclass
        // EOF
        // Bad: Macro is not undefined at the end of the file.
        ```

        :+1:
        ```systemverilog
        // file: foo_init_seq.sv
        `define GET_FOO_TX_FIFO_DATA_AFTER_OP(baz) ...

        class foo_init_seq;
          ...
        endclass

        `undef GET_FOO_TX_FIFO_DATA_AFTER_OP
        ```

        :+1:
        ```systemverilog
        // file: foo_env_pkg.sv
        `define GET_FOO_TX_FIFO_DATA(baz) ...

        ...

        // Package sources
        `include "foo_env_cfg.sv"
        ...
        `include "foo_scoreboard.sv"
        `include "foo_env.sv"


        `undef GET_FOO_TX_FIFO_DATA
        // Good: Only the package sources can invoke this macro. It is not
                 visible in any other code.
        ```

3.  Wrap macros that resolve to multiple statements within `begin` and `end`.

    Multi-statement macros are typically problematic when invoked in a single
    line conditional expression without `begin`..`end`. It is better to preempt
    this bug by wrapping the macro definition itself in `begin`..`end`.

    :-1:
    ```systemverilog
    `define UPDATE_VALUES(a, b) \
      a = 88;                   \
      b = 1955;

    if (power_gw == 1.21) `UPDATE_VALUES(speed, year)
    // Great Scott! The year is unconditionally set to 1955.
    ```

    :+1:
    ```systemverilog
    `define UPDATE_VALUES(a, b) \
      begin                     \
        a = 88;                 \
        b = 1955;               \
      end

    if (power_gw == 1.21) `UPDATE_VALUES(speed, year)
    // Good: Both values are set only if the condition is met.
    ```

Please see this [paper](https://www.veripool.org/papers/Preproc_Good_Evil_SNUGBos10_pres.pdf)
for more details and examples.

#### Factory

To use the UVM factory, these guidelines should be followed:

1.  All classes must be registered with the factory. Use the
    `uvm_object_utils` and `uvm_component_utils` macros to register all
    non-parameterized classes, and use `uvm_object_param_utils` and
    `uvm_component_param_utils` to register all parameterized classes.
2.  The `create()` API must be used to create all objects and components.
    Exceptions for this rule are any TLM related objects and covergroup objects,
    which should be created by directly calling `new()`, as they should not be
    registered with the factory.
3.  When using the factory to create objects with `<type_name>::type_id::create()`,
    the `<type_name>` must be explicitly declared, parameters representing types
    must not be used here.
4.  When using the factory to create objects, it is recommended to use the
    same name for both the name of the object and the variable used as a handle to
    the object to prevent unnecessary confusion from error messages.

    ```systemverilog
    // create a single agent
    m_myblock_agent = myblock_agent::type_id::create("m_myblock_agent", this);
    ```

5.  When using the factory to create an array of objects, decorate the name of
    the object in the `create()` call with the index of the object in the array.

    ```systemverilog
    // create an array of objects
    foreach (myobject_array[i]) begin
      myobject_array[i] = myobject::type_id::create($sformatf("myobject_array[%0d]", i), this);
    end
    ```

6.  For classes derived from `uvm_component`, the `parent` argument should be
    the keyword `this`, so that the object hierarchy can be built correctly.

    ```systemverilog
    m_axi_driver = axi_driver::type_id::create("m_axi_driver", this);
    ```

7.  For classes derived from `uvm_object`, use `gfn` as part of the name
    argument to append the full hierachy name, since `uvm_object` hierarchies are
    not automatically built. Note that this only applies to class instances that
    are not instantiated within a `uvm_component` in the test hierarchy,
    as in this case the full hierarchy name will already be provided.

    ```systemverilog
    m_my_txn = my_txn::type_id::create({`gfn, ".m_my_txn"});
    ```

8.  All type or instance overrides must be in place before creating the class instance.
    Factory usage examples:

    ```systemverilog
    // Override all drivers in testbench with my_driver
    factory.set_type_override_by_type(current_driver::get_type(), my_driver::get_type());

    // Override all drivers in testbench with my_driver - alternative syntax
    current_driver::type_id::set_type_override(my_driver::get_type());

    // Override specific instance of current_driver with my_driver
    factory.set_inst_override_by_type("env1.m_agent1.driver", current_driver::get_type(), my_driver::get_type());

    // Override specific instance of current driver - alternative syntax
    current_driver::type_id::set_inst_override(my_driver::get_type(), "env.m_agent1.driver");
    ```


#### Configuration Mechanism

When using the UVM configuration database, these guidelines should be followed:

1.  The `uvm_config_db` API must be used. Do not use `uvm_resource_db`. Do not use
    `set/get_config_object()`, `set/get_config_string()`, or `set/get_config_int()`,
    these have been deprecated.
2.  In general, a designated configuration object extended from `uvm_object`
    should be used for every `uvm_env` and `uvm_agent` component in the testbench.
3.  It is recommended that the environment's configuration object contain the
    agent's configuration object.
4.  The `uvm_config_db` API should be used to pass configuration objects to
    locations where they are needed. It should not be used to pass integers,
    strings, or other basic data types, since it is much easier for namespace
    collisions to occur when using lower level types.
5.  Checks for success must always be performed when using the `uvm_config_db`.
    If the lookup fails, issue a `uvm_fatal` to terminate the simulation.
    This should be done as follows:

    ```systemverilog
    if (!uvm_config_db#(...)::get(...)) begin
      `uvm_fatal(...)
    end
    ```
6.  Wildcards must not be used in the field argument of `uvm_config_db::set(...)` calls.
    It is allowed to use wildcards in the inst_name argument of these calls,
    with proper precautions.


#### Sequences

1.  It is recommended to keep sequences as generic as possible and to avoid
    writing directed sequences unless absolutely necessary.
2.  It is recommended to avoid explicit delays in terms of absolute time to
    make code emulation friendly. Delays in terms of clock cycles are allowed.
3.  The `body()` method should only execute the raw functional behavior of
    the sequence.
    Any associated housekeeping code should be placed elsewhere, such as in the
    `pre_start()` and `post_start()` methods.
    *   `pre_start()` and `post_start()` must be used instead of `pre_body()`
        and `post_body()`, as these will always be called, even for subsequences
        called from a parent sequence.
4.  When creating a sequence object, always randomize the sequence before starting it.
5.  Virtual sequences must be used to coordinate the behavior of multiple agents and multiple sequences.
6.  Virtual sequences must be started on the null sequencer or on a valid virtual sequencer.


#### Sequence Items

It is recommended, but not necessary, to create small "unit tests" for
transactions objects to ensure the randomization constraints are working as
intended.


#### RAL Usage

When using the UVM RAL model, care must be taken when using `uvm_reg::set()` and
`uvm_reg::update()`, as these are both non-atomic operations that can easily
cause race conditions if there are any parallel threads.


#### Objections and Coordinating End of Test


As a general principle, a phase should not end when either there is more stimulus to
send during that phase or the DUT has yet to respond to some stimulus that has
been sent.

To prevent a phase from ending when there is more stimulus to send, a test class
must raise and lower objections.

To prevent a phase from ending before the DUT has responded to some stimulus,
classes derived from `uvm_component` should raise and lower objections  in their
`phases_ready_to_end()` method.

It is also recommended to only include objections in the monitor component.
When using this approach, these guidelines should be followed:

1.  The monitor's `phase_ready_to_end()` method should implement a watchdog timer
    that raises an objection if any traffic is seen on the bus and lowers it once
    no traffic is seen within the timeout period. If traffic is seen, the
    watchdog resets its timer.
    Refer to the example below:

    ```systemverilog
    // Example code for the monitor class.
    // This code assumes that the associated configuration object has an integer
    // property "ok_to_end_delay_ns", which gives the window timeout in
    // nanoseconds.

    protected bit ok_to_end = 1'b1;
    protected bit watchdog_done = 1'b0;

    function void phase_ready_to_end(uvm_phase phase);
     if (phase.is(uvm_run_phase::get())) begin
       if (watchdog_done) fork
         monitor_ready_to_end();
       join_none
       if (!ok_to_end || !watchdog_done) begin
         phase.raise_objection(this, $sformatf("%s objection raised", `gfn));
         fork
           begin
             // wait until ok_to_end is set
             watchdog_ok_to_end();
             phase.drop_objection(this, $sformatf("%s, objection dropped",
             `gfn));
           end
         join_none
       end
     end

    endfunction

    // This watchdog waits for ok_to_end_delay_ns nanoseconds while checking for
    // any traffic seen on the bus during this period.
    // If traffic is seen, the watchdog will restart until it sees no traffic.
    task watchdog_ok_to_end();
      fork
        begin : isolation_fork
          bit watchdog_reset;
          fork
            forever begin
              // check bus interface for traffic
              @(ok_to_end or watchdog_reset);
              if (!ok_to_end && !watchdog_reset) watchdog_reset = 1;
            end
            forever begin
              #(cfg.ok_to_end_delay_ns * 1ns);
              if (!watchdog_reset) begin
                break;
              end else begin
                watchdog_reset = 0;
              end
            end
          join_any;
          disable fork;

          watchdog_done  = 1;
        end : isolation_fork
      join
    endtask

    // This task is invoked as a non-blocking thread when phase_ready_to_end()
    // is first entered.
    //
    // This task should monitor the DUT's interface and control ok_to_end: it
    // should be cleared whenever there are any pending transactions and
    // set to 1 if there are no pending transactions.
    virtual task monitor_ready_to_end();
    endtask
    ```

2.  It is recommended not to use other objections in the scoreboard; the
    scoreboard should just make use of information already available to it
    (like fifo size, etc...) to determine when it is ready to end, as the
    monitor has already guaranteed that no more traffic is seen on the bus.
    These fifo checks should be checked during its `check_phase()`.

The more general guidelines below should be followed when dealing with
end-of-test timeouts or objections:

1.  When calling `raise_objection` or `drop_objection`, a string must be passed
    as a second argument to describe the objection to help with debugging.

    ```systemverilog
    phase.raise_objection(this, $sformatf("%s objection raised", `gfn));
    ...
    phase.drop_objection(this, $sformatf("%s objection dropped", `gfn));
    ```

2.  It is recommended to use the built-in UVM timeout mechanism,
    `uvm_root::set_timeout(<time_limit>, 1)`.
    The base test in every testbench should specify a default timeout limit,
    which can be overridden by every derivative test.
    A standard plusarg `+UVM_TIMEOUT=...` is recommended to be used for this
    override mechanism.


#### Logging and Print Messages

1.  Print messages sent to the console should be kept to a minimum.
    Logs should be as concise as possible, by only writing key information when
    activity is present.
2.  Whenever possible, log any data directly to log files instead of the console.
    It is recommended that only critical information/errors be sent to both the
    console and the log files.
3.  Logging messages should be architected to be parsing "friendly"
    *   All related information should be kept on a single line.
    *   Only the relevant data should be logged, for example, there is no need
    to log all fields of a transaction object when only a small subset is
    valid and relevant to the transaction being performed.
    *   Log files should format lines consistently, starting with the
    simulation time that the logging event occurs, enabling easier post-processing.
    *   The build in `print()` function of `uvm_object` classes is not
    parsing "friendly", it is recommended not to use this function.
4.  Do not use the `uvm_report_*` messaging functionality, or `$display` to
    print any messages.
    The `uvm_{info/error/fatal}` macros must be used instead.
5.  Do not use the `uvm_warning` macro, use `uvm_error` or `uvm_fatal` instead.
6.  The first argument to these report macros must be one of the `gfn` or
    `gtn` shorthand macros used in place of `get_full_name()` and `get_type_name()`.
    This will allow for easier debugging should something go wrong.
7.  The `UVM_NONE` and `UVM_FULL` verbosity levels must not be used for any
    report messages.
    Recommended criteria for the choice of `VERBOSITY` value for `uvm_info`
    messages:
    *   `UVM_LOW` - important messages that occur a small number of times
        during a simulation.
        *   Instantiation of testbench components.
        *   Reset assert/deassert, start/end of DUT initialization.
        *   Start/end of traffic generation.
    *   `UVM_MEDIUM` - slightly more detailed messages.
        *   Contents of CSR fields during CSR transactions.
        *   Reporting of significant events inside the DUT - fifo full,
        fifo empty, and so on.
    *   `UVM_HIGH` - Any information about DUT activity, reference model,
        and testbench that could be helpful for monitoring stimulation progress.
        *   Parsing/interpretation of fields in requests to the DUT and reference model.
        *   Read/write operations to a memory model.
        *   Status of transactions over SystemVerilog interfaces.
        *   Values of data output by the DUT.
    *   `UVM_DEBUG` - Extremely specific information used for debugging
        failures.
        *   Any CSR exclusions.
        *   Interface buses used to drive the interface protocol.


#### DPI and C Connections

1.  DPI and native SystemVerilog calls have the same semantics and
    are thus indistinguishable.
    To preserve readability, a decorator must be added as such:
    *   Functions/tasks exported from SV to C must be prefixed with `sv_dpi_`.

        ```systemverilog
        export "DPI" sv_dpi_adder = adder_function;
        ```

    *   Functions imported from C to SV must be prefixed with `c_dpi_`.

        ```systemverilog
        extern int c_dpi_adder(const int a, const int b);
        ```

2.  DPI usage is recommended in the following scenarios:
    *   Interfacing with C/C++ based reference models.
    *   Usage of optimized C/C++ libraries.
    *   Emulation.
3. DPI usage is not recommended when the functionality can be handled natively
    in SV.
4.  General DPI coding guidelines
    *   Do not cross the language boundary frequently.
    *   If a SV->C call consumes time and the C routine is not thread safe,
    protect the call with a semaphore to avoid synchronization issues.
    *   In general, pass only basic data types as arguments to DPI calls.


### SystemVerilog Language Features

#### Function Declarations

Functions declared within packages, as well as any other static entities such as
modules and interfaces, must be explicitly scoped with either the `static` or
`automatic` keyword.

#### Randomization

Good constraint coding style is important for faster simulations and better
simulation performance.

1.  Give all constraints a name that matches with what is being constrained, and
    suffix the constraint name with `_c`.

    ```systemverilog
    constraint num_packets_c {
      num_packets < 8;
    }
    ```
2.  Avoid using loops in constraints whenever possible. In some cases, `foreach`
    can be replaced by `inside`.

    :-1:
    ```systemverilog
    constraint con_c {
      foreach (data[i]) {
        a != data[i];
      }
    }
    ```

    :+1:
    ```systemverilog
    constraint con_c {
      !(a inside {data});
    }
    ```

3.  If using loops in constraints is necessary, avoid doing calculations inside
    the loops.
4.  Whenever possible, use bitmasking operations over modulus operations, as
    bitmasking operations are much faster.
5.  If a constraint becomes too complex, it is highly recommended to split the
    constraint and separately randomize all relevant variables.
6.  When randomizing an array of objects, it is generally recommended to not
    directly randomize the array, but to iterate through it and directly
    randomize each object to see better simulation performance.


#### Enums

Enum names should be written in `lower_snake_case`, and should include the block
name for clarity.
The enumerated values should be written in `UpperCamelCase` and should include
the name of the enum for clarity.

```systemverilog
typedef enum bit {
  UartInterruptFrameErr,
  UartInterruptRxBufferFull,
  ...
} uart_interrupt_e;
```


#### Interfaces, Clocking Blocks, Modports

1.  Do not use the `program` construct.
2.  Clocks and reset must be generated in SystemVerilog modules, interfaces,
    or in the UVM component hierarchy.
    Do not do this generation in `uvm_object` derived classes.
3.  Use clocking blocks in a SystemVerilog interface to sample and drive
    synchronous DUT interfaces.
4.  It is recommended to implement a reusable interface scheme for block level
    testbenches that will be included in integration/system level testbenches.


#### Loop Operators

It is highly recommended to use `foreach` loops as often as possible over any
equivalent loop operators, as they are much more concise and less prone to any
subtle errors.


#### Code Within Asserts

For any randomization that is required, the macros specified in the
[Randomization Macros section](#macro-usage) must be used. Do not use `assert()`
to check manual randomization calls, use the provided macros instead.
More broadly, do not place any expression with side effects into an
`assert()` statement.

:-1:
```systemverilog
// Do not assert the output of randomize() calls
// 1.
ret = item.randomize() with {<constraints>};
assert(ret);
// 2.
assert(randomize(<variable>) with {<constraints>});
// 3.
assert(item.randomize() with {<constraints>});
// 4.
assert(function_that_has_side_effects());
```

#### Wait and Fork

In order to run multiple processes and wait for the first to exit, use
an isolation fork and `join_any` like this:

```systemverilog
fork : isolation_fork
  begin
    fork
      task_1();
      task_2();
      task_3();
    join_any
    disable fork;
  end
join
```

The isolation fork ensures that the `disable fork` kills any processes
inside the fork that are still running, but does not kill unrelated
processes that happen to be siblings of the one that runs the example.

Use `disable fork` (inside an isolation fork) instead of disabling a
single process by label. This ensures that any children of the process
are also disabled.

To make the code slightly more compact, the first and last lines in
the example above may be merged, which also removes one layer of
indentation:
```systemverilog
fork : isolation_fork begin
  fork
    task_1();
    task_2();
    task_3();
  join_any
  disable fork;
end join
```

This structure (where `begin` is on the same line as the `fork`)
should only be used when there is a single block inside the fork.

Do not follow a block using `begin` / `end` with one that doesn't,
because the result can be hard to read. Do not write code like this:

:-1:
```systemverilog
// DO NOT WRITE CODE LIKE THIS
fork
  begin
    statement_1;
    statement_2;
  end
  task_3();
join
```

Instead, write either this:
```systemverilog
fork
  begin
    statement_1;
    statement_2;
  end
  begin
    task_3();
  end
join
```
or this:
```systemverilog
fork
  task_3();
  begin
    statement_1;
    statement_2;
  end
join
```

#### Wait And Non-Forever Loop

Always create a watchdog timer along with the wait statement or the non-forever
loop. Recommend to use the following macros.

```systemverilog
// This does `wait (condition);` with a default watchdog timer.
`DV_WAIT(condition)
```

```systemverilog
`DV_SPINWAIT(while (condition) begin
               ...
             end)
```

#### Void Casts

Do not void cast any function/task calls that have useful return values,
EXCEPT the following:
*   system functions.
*   RAL `predict()` calls.
*   fifo/queue methods.


#### Associative Arrays

Do not use wildcard indexed `[*]` associative arrays.
Always specify a particular index type.


#### Bind Statements

`bind` statements are the preferred approach for using assertion-based monitors.
For these situations, using `.*` is allowed for making implicit port
declarations when binding a module whose ports are all inputs.


#### Simulator-specific Code

Always wrap simulator-specific code inside preprocessor guards.
The macro names `VCS`, `INCA`, `XCELIUM` are defined for the VCS,
Incisive/NCsim/Irun, and Xcelium/xrun simulators respectively,
these must be used to wrap relevant code, as shown below:

```systemverilog
`ifdef VCS
  $stack();
`endif
```


#### Forbidden System Tasks and Functions

Do not use the following system functions

*   `$psprintf`, this is not in the SystemVerilog LRM. Use `$sformatf` instead.
*   `$random` and `$dist_*`, these functions are not part of the SystemVerilog
    random stability model and can break simulation reproducibility.
    Use `$urandom` or a randomization macro instead.
*   `$srandom`, this is not part of the SystemVerilog standard.
    Use `process::self().srandom()` instead.


#### Backdoor Force and Probe in Chip-level

Chip-level tests could be run in both RTL and gate sim. Since some signals may not
be preserved in the same path after synthesis, we need follow these rules to use
backdoor force or probe. This assumes gate-level netlist won't be flattened.

* Reference module inputs/outputs rather than the internal nets, as input/output ports will be
  preserved in non-flattened netlist.
* Reference logic if possible. If that is not possible, structs are likely converted to a giant
  vector. We can cast that vector to the struct and thus still access the individual members.
* Do not reference internal nets, as those will likely not be preserved. If we really need to do so,
  they should be placed in an anchored buffer, in order to preserve the path.
* Do not reference to internal clocks/resets, as they may not be preserved, even if the
  clocks/resets are in the module inputs/outputs. If we have to, place it in an anchored buffer.
* CSR hierarchies are likely to be preserved, so CSR backdoor access will still work.

#### Functional coverage

Do not use `illegal_bins` as a checker. If the condition being illegal should cause a simulation
failure, ensure there is also an associated check with it.
This check may be easier to implement in the scoreboard or where the coverage is being sampled.
It may take the form of a UVM check or an assertion, depending on what's easier.
The check must be outside the coverage enable sampling blocks.
It's OK to use `illegal_bins` as the default case,
but not to rely on it as a check since it will only be active when coverage is enabled. In addition,
some simulators may still show a test to pass even when one of the `illegal_bins` condition is hit.


### SystemVerilog Assertions

Most, if not all design properties are captured as in-line assertions within
the RTL itself. The guidance on usage and implementation of assertions can be
found in the adjoining [lowRISC Verilog style guide](https://github.com/lowRISC/style-guides/blob/master/VerilogCodingStyle.md#assertion-macros).

In some cases, it may be useful to capture specific design behaviors and their
expected outcomes as assertion checks, rather than checks in the scoreboard, or
other UVM testbench components. Such properties may reference internal RTL
signals at the same or different hierarchies. They may be too complex to embed
within the RTL itself. So, they may instead be captured in a separate
SystemVerilog assertion (SVA) module.

The following guidelines help maximize the reuse of these SVA modules
horizontally (an IP design is enhanced externally, and thus, has an extended
testbench that reuses heavily from the original testbench) and vertically (an
IP instantiated in a larger design, such as an SoC).

1.  The SVA module ports must all be inputs only. Since they are passive
    checkers, they must not drive or force internal signals. Doing so may lead
    to confusion and increase the debug overhead.

1.  Use the [assertion macros](https://github.com/lowRISC/opentitan/blob/master/hw/ip/prim/rtl/prim_assert.sv).

    :-1:
    ```systemverilog
     // Manually typing the complete assertion statement is tedious and error-
     // prone.
     OneHotCheck_A: assert property((@posedge clk) disable iff (!rst_n)
                                    valid |=> $onehot(data));
       else $error(...);
    ```

    :+1:
    ```systemverilog
    // Assertion macros are concise and hide some extra functionalities
    // underneath.
    `ASSERT(OneHotCheck_A, valid |=> $onehot(data))
    ```

1.  Do not instantiate the SVA module in the testbench. Instead, `bind` it to
    the RTL module within which it references the signals. When the SVA module
    is bound to the RTL module, an instance of the SVA module is created
    underneath all instances of the RTL module.

    :-1:
    ```systemverilog
    // Instantiating the SVA module in the testbench forces the user to use
    // absolute hierarchical paths to signals within the assertion properties
    // in the SVA module. This hampers reuse, since those paths may not exist
    // in other testbenches.
    sva_module_for_aes_core u_sva_module_for_aes_core(.clk(...), ...);
    ```

    :+1:
    ```systemverilog
    // Bind the SVA module to the RTL module directly. All instances of
    // `aes_core` in the design will benefit from the SVA checks. The SVA
    // module can also be reused in other testbenches, which may contain
    // additional instances of this RTL module elsewhere in the design.
    bind aes_core sva_module_for_aes_core
        u_sva_module_for_aes_core(.clk(...), ...);
    ```

1.  Do not use absolute hierarchical paths to signals in the SVA modules (the
    previous bullet explains why). The bind enables cross module references to
    signals in the RTL module and its sub-hierarchies using partial paths in
    the SVA module.

    :-1:
    ```systemverilog
      // Path tb.dut.u_aes.u_aes_core.u_foo does not exist in other
      // testbenches. This module is not reusable in other testbenches.
      `ASSERT(CheckProp_A, valid |=> $onehot(tb.dut.u_aes.u_aes_core.u_bar.u_baz.u_quux.data_q))
      `ASSERT(CheckProp_A,
          tb.dut.u_aes.u_aes_core.u_foo.state_q == Idle |=> `AES_CORE_BAR_HIER.u_baz.u_quux.data_q == 0)
    ```

    :+1:
    ```systemverilog
      // Binding the SVA module to `aes_core` obviates the need to specify the
      // absolute hierarchical paths to internal signals. Cross module
      // reference with partial paths is sufficient. This SVA module can now be
      // reused in the other testbenches.
      `ASSERT(CheckProp_A, valid |=> $onehot(u_bar.u_baz.u_quux.data_q))
      `ASSERT(CheckOtherProp_A,
          u_foo.state_q == Idle |=> u_bar.u_baz.u_quux.data_q == 0)
    ```

1.  If the assertions reference signals at different sub-hierarchies, then bind
    the SVA module to the closest common ancestor RTL module. In previous
    examples, that would be the `aes_core` module.

1.  Consolidate all SVA binds in a dedicated bindfile. The `bind` invocations
    are placed in a dedicated SystemVerilog module, called the 'bindfile'.
    Bindfiles are treated as entities that are separate from the testbench
    module. They are passed to the simulator as one of the 'top level' modules
    for elaboration. The bindfiles themselves, can be reused in other
    testbenches, by simply passing them as a 'top level' entity to the
    simulator in those other testbenches as well.

    :-1:
    ```systemverilog
    // The testbench module which instantiates the design under test (DUT).
    module tb;

      // This module is considered 'unreusable'. The `bind` invocations below
      // must hence be replicated in other testbenches where the SVA module can
      // be reused.
      bind aes_core sva_module_for_aes_core
          u_sva_module_for_aes_core(.clk(...), ...);

    endmodule
    ```

    :+1:
    ```systemverilog
    // A dedicated bindfile for all AES assertions.
    module aes_sva_bind;

      // This module is reusable in other testbenches. The `bind` invocations
      // need not be replicated in other testbenches.
      bind aes_core sva_module_for_aes_core
          u_sva_module_for_aes_core(.clk(...), ...);

    endmodule
    ```

1.  Bind SVA modules to RTL modules and not to specific instances of the RTL
    module. Binding the SVA module to an instance again, creates reusability
    issues - other testbenches may have additional instances of the RTL module
    elsewhere in the design, which will miss out on the SVA checks. If there is
    a strong justifiable reason to bind the SVA module to a specifc instance,
    then refrain from specifying the absolute hierarchical path to the
    instance. Instead, use the `bind <module_name>: <instance_name>` notation.

    :-1:
    ```systemverilog
      // This bindfile is not reusable in other testbenches, because the `bind`
      // is applied to an instance with absolute hierarchical path, which may
      // not exist in other testbenches.
      bind tb.dut.u_aes.u_aes_core sva_module_for_aes_core
          u_sva_module_for_aes_core(.clk(...), ...);
    ```

    :-1:
    ```systemverilog
      // SVA module is only bound to `u_aes_core` instance of `aes_core`. This
      // bindfile is reusable in other testbenches. But note that only the
      // `aes_core` instance named `u_aes_core` will receive the SVA checks.
      // Discouraged, but fine reusablility-wise.
      bind aes_core: u_aes_core sva_module_for_aes_core
          u_sva_module_for_aes_core(.clk(...), ...);
    ```

    :+1:
    ```systemverilog
      // This bindfile is reusable in other testbenches.
      bind aes_core sva_module_for_aes_core
          u_sva_module_for_aes_core(.clk(...), ...);
    ```
