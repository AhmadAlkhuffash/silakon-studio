# Silakon Studio (free edition)

A workspace for Verilog and SystemVerilog that runs on your own computer: one download gives you the editor, the
open-source chip tools, and checks that explain problems in plain words. No account needed to start; a free Silakon
account adds one-click updates and Pro (your designs never leave your computer either way). No setup of separate tools.

> **Preview release.** Built and tested on Ubuntu Linux. The Windows version is a **preview**: one outside user
> installed and used an earlier version (0.1.5) on Windows; this version has not yet been tested on a Windows PC.
> Programming FPGA boards has **not yet been tested on a real board**. Please report what happens
> (see "Feedback" below).

## What it does

- **Editor**: errors underlined while you type (Icarus Verilog, Verilator and slang), each explained in plain words.
  A one-click **Fix** for common mistakes, offered only when re-running the tools shows that the fix removes the error.
  Go to definition, find uses, autocomplete, Insert instance, Format Document.
- **Files**: drag and drop files and folders in the file list, or drag them in from File Explorer / Files;
  right-click for New file, Rename or move, Move to trash, Show in File Explorer.
- **Simulate**: Icarus Verilog or Verilator. "Auto" picks Verilator when Icarus cannot read your SystemVerilog.
  Waveforms in the app, plus **wave tracing**: click a signal to see which code lines drove its value.
  "How strong is this PASS?" plants small bugs in your design to see whether your testbench catches them.
- **Synthesize** (Yosys): cells, flip-flops, latches, logic depth, schematic, and checks for unintended latches,
  clocks made in logic, simulation-vs-hardware differences and basic clock-domain crossings.
  "Code vs circuit" simulates the synthesized netlist with your testbench.
- **Prove it**: checks with maths (SAT), not simulation, that a module still behaves like an earlier version, and
  proves your own `assert property` / `cover property` lines.
- **FPGA fit and speed** for Lattice iCE40 and ECP5 (nextpnr): resources used and maximum clock, with the slowest
  path in plain words.
- **Signal recorder** (new in 0.1.3): see signals from inside the running FPGA in Waves (a library block + the Board
  window). Tested in simulation only, not yet on a real board.
- **Put it on a board** (new): pin file, bitstream and programming over USB (openFPGALoader) for iCEBreaker,
  iCEstick, Tang Nano 1K/4K/9K/20K, Tang Primer 20K, ULX3S and Colorlight i5, and a clock (PLL) helper.
- **Library**: 79 ready-made blocks (FIFOs incl. two-clock, UART incl. automatic baud rate, SPI, I2C master and slave, CRC, VGA,
  HDMI/DVI encoder, PS/2, LED strips, servo, PID controller, filters, LCD, LED displays, sensors, and (new in 0.1.11) processor parts:
  RISC-V decoder, ALU, register file, divider, cache, floating-point add and multiply, and a small RISC-V CPU, ...), each checked by running its tests, plus
  community and team package lists shared through git.
- **VHDL** (new): check, simulate (GHDL), waveforms, synthesis, schematic and FPGA fit, also mixed with Verilog.
- **Tests in Python or VUnit** (new): cocotb tests (Linux) and VUnit `run.py` files (VHDL), PASS/FAIL per test.
  They are programs, so they run only in projects you mark as trusted.
- **Design views** (new): state machine diagrams read from your code (click a state to jump to it), a state machine
  designer that writes the code, the module hierarchy, which file needs which, and a documentation page.
- **Editor**: go to definition, rename across files (F2), number values on hover, folding, snippets, format, and
  optional style hints (Verible for Verilog, VSG for VHDL).
- **Learn and practise**: 35 runnable explanations of Verilog constructs and 21 graded exercises.
- **Settings**: editor text size, indentation, wrap long lines, and saving automatically.
- **Use it without an account** (new in 0.1.11): press **Try Silakon without an account** on the first screen.
- **Open from a GitHub link** (new in 0.1.11): paste the link of any public GitHub repository to get it as a new project.
- **Reconnects by itself** (new in 0.1.10): if the connection drops or Studio stops (for example after a crash), the
  window waits and carries on when Studio is back. Open files and unsaved changes stay.
- History of every save, git status and commit, project import (.f, Vivado .xpr, Quartus .qsf), coverage, regression runs.

The AI assistant is **not** part of the free edition.

## SystemVerilog

Silakon uses only open-source tools, so SystemVerilog support is good but not complete. Synthesis falls back to the
full SystemVerilog reader (yosys-slang) when Yosys's own reader cannot read your design, and simulation falls back
to Verilator when Icarus cannot. The measured table of which features each tool accepts is in Studio under
About (ⓘ). **UVM is not supported.** Xilinx and Intel chips need their vendors' own tools (Vivado, Quartus).

## Download and install

**Open [silakon.pages.dev](https://silakon.pages.dev) and press the button for your system.** It downloads a normal
double-click installer. The same files are on the **Releases** page (each with a `.sha256` next to it):

- Ubuntu: [silakon-studio-0.1.11-linux-amd64.deb](https://silakon.com/download/silakon-studio-0.1.11-linux-amd64.deb) (448 MB)
- Windows: [silakon-studio-0.1.11-windows-setup.exe](https://silakon.com/download/silakon-studio-0.1.11-windows-setup.exe) (310 MB, preview)

**Ubuntu** (64-bit): double-click the file, click **Install**, then open **Silakon Studio** from your applications.
If double-click does nothing: `sudo apt install ./silakon-studio-0.1.11-linux-amd64.deb`.
The Verilator simulator also needs a C++ compiler (`g++` and `make`); Icarus works without it.

**Windows 10/11** (preview, tried by one outside user so far): double-click the file. If Windows says "Windows
protected your PC", click **More info**, then **Run anyway** (Silakon is not signed with a paid certificate yet). Then
**Install** and **Finish**. No administrator rights needed.

**Another Linux** (64-bit, Python 3.10 or newer), or no administrator password: paste one line into a terminal. It
installs Silakon for your user only.

    curl -fsSL https://silakon.pages.dev/install | bash

The first start opens a small example project with an 8-step guide (about 10 minutes).

## Privacy

Everything runs on your computer, and your designs are never sent anywhere. Studio listens on 127.0.0.1 only.

Silakon works without an account; then the app sends no account check and no computer code to the Silakon server (the
sign-in screen only asks the server which ways of signing in it offers). With a free account (needed for one-click
updates, Pro and what else uses the Silakon server), at start, at most once a day, the app tells the Silakon server your account token,
the Silakon version, the system (Linux or Windows) and a code made from your computer's id (a hash, not the id
itself). The server keeps your e-mail address, a hash of your password, when you joined and were last seen, that
version and system, your plan (Free or Pro, and its end date) and those computer codes, so that accounts can be checked and banned for breaking the terms of
use (TERMS.md). The same check says whether a newer version exists; it is downloaded only when you press Update now.
Without internet Silakon keeps working for 14 days after the last check.

When you make an account with an e-mail address and a password, the server sends one e-mail with a link to that
address (sent through Gmail, so Google handles that message), and the account works after the link is opened. If you
use **Continue with Google** instead (new in 0.1.4), Google tells the server only your e-mail address, that Google has
checked it, and an account number; no password is kept for that account.

Otherwise Silakon goes online only when you press a button that needs it (Community package lists, team Get latest
/ Send my commits), and then only to the address you entered. No usage data about what you do in the app.

## Licences

- Silakon Studio itself: free to use. See [TERMS.md](TERMS.md).
- The official library blocks: for Silakon users only (`LICENCE.md` inside the library folder).
- The bundled open-source tools (Icarus Verilog, Verilator, Yosys, slang, nextpnr, openFPGALoader, Surfer,
  Graphviz, ...) keep their own licences. `THIRD_PARTY.md` lists them, and `SOURCES.txt` links each tool's
  source code at the exact version bundled.

## Feedback

Use the form at https://silakon.com/feedback: what you tried, what you expected, what happened, and your
system (Linux distribution or Windows version). For a problem with a design, Studio's **Get help** button makes a zip with only the files needed.
