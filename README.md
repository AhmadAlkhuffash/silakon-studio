# Silakon Studio (free edition)

A workspace for Verilog and SystemVerilog that runs on your own computer: one download gives you the editor, the
open-source chip tools, and checks that explain problems in plain words. No account needed to start; a free Silakon
account adds library blocks, Practice answer checking and one-click updates; Plus and Pro add more (see
https://silakon.com/pricing; your designs stay on your computer either way). No setup of separate tools.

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
  "How strong is this PASS?" (Pro) plants small bugs in your design to see whether your testbench catches them.
- **Synthesize** (Yosys): cells, flip-flops, latches, logic depth, schematic, and checks for unintended latches,
  clocks made in logic, simulation-vs-hardware differences and basic clock-domain crossings.
  "Code vs circuit" (Pro) simulates the synthesized netlist with your testbench.
- **Prove it** (Pro): checks with maths (SAT), not simulation, that a module still behaves like an earlier version, and
  proves your own `assert property` / `cover property` lines.
- **FPGA fit and speed** for Lattice iCE40 and ECP5 (nextpnr): resources used and maximum clock, with the slowest
  path in plain words.
- **Signal recorder** (new in 0.1.3): see signals from inside the running FPGA in Waves (a library block + the Board
  window). Tested in simulation only, not yet on a real board.
- **Put it on a board** (new): pin file, bitstream and programming over USB (openFPGALoader) for iCEBreaker,
  iCEstick, Tang Nano 1K/4K/9K/20K, Tang Primer 20K, ULX3S and Colorlight i5, and a clock (PLL) helper.
- **Library**: 79 ready-made blocks (21 with a free account, 67 with Plus, all 79 with Pro; FIFOs incl. two-clock, UART incl. automatic baud rate, SPI, I2C master and slave, CRC, VGA,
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
- **Easier to start** (new in 0.1.14): a welcome tour, a Simple top bar, light or dark look and interface size in
  Settings > Appearance.
- **Work as a team** (new in 0.1.14): Get latest combines your work with your team's; the Combine window shows both
  side by side when you both changed the same lines.
- **Use it without an account** (new in 0.1.11): press **Try Silakon without an account** on the first screen.
- **Open from a GitHub link** (new in 0.1.11): paste the link of any public GitHub repository to get it as a new project.
- **Reconnects by itself** (new in 0.1.10): if the connection drops or Studio stops (for example after a crash), the
  window waits and carries on when Studio is back. Open files and unsaved changes stay.
- History of every save, git status and commit, project import (.f, Vivado .xpr, Quartus .qsf), coverage, regression runs (Plus).

The AI assistant is **not** part of the free edition.

## SystemVerilog

Silakon uses only open-source tools, so SystemVerilog support is good but not complete. Synthesis falls back to the
full SystemVerilog reader (yosys-slang) when Yosys's own reader cannot read your design, and simulation falls back
to Verilator when Icarus cannot. The measured table of which features each tool accepts is in Studio under
About (ⓘ). **UVM is not supported.** Xilinx and Intel chips need their vendors' own tools (Vivado, Quartus).

## Download and install

**Open [silakon.com](https://silakon.com) and press the button for your system.** It downloads a normal
double-click installer. The same files are on the **Releases** page (each with a `.sha256` next to it):

- Ubuntu: [silakon-studio-0.1.15-linux-amd64.deb](https://silakon.com/download/silakon-studio-0.1.15-linux-amd64.deb) (448 MB)
- Windows: [silakon-studio-0.1.15-windows-setup.exe](https://silakon.com/download/silakon-studio-0.1.15-windows-setup.exe) (310 MB, preview)

**Ubuntu** (64-bit): double-click the file, click **Install**, then open **Silakon Studio** from your applications.
If double-click does nothing: `sudo apt install ./silakon-studio-0.1.15-linux-amd64.deb`.
The Verilator simulator also needs a C++ compiler (`g++` and `make`); Icarus works without it.

**Windows 10/11** (preview, tried by one outside user so far): double-click the file. If Windows says "Windows
protected your PC", click **More info**, then **Run anyway** (Silakon is not signed with a paid certificate yet). Then
**Install** and **Finish**. No administrator rights needed.

**Another Linux** (64-bit, Python 3.10 or newer), or no administrator password: paste one line into a terminal. It
installs Silakon for your user only.

    curl -fsSL https://silakon.pages.dev/install | bash

The first start opens a small example project with an 8-step guide (about 10 minutes).

## Privacy

Everything runs on your computer. Your designs leave your computer only when you press Back up to GitHub (to your
own GitHub account) or Send my commits (to your team's git server), when you press Check answer in Practice (that
one answer file, see below), or when you use an AI that runs elsewhere: Silakon AI or your own AI app (see below).
Studio listens on 127.0.0.1 only.

Silakon works without an account; then the app sends no account check and no computer code to the Silakon server
(the sign-in screen only asks the server which ways of signing in it offers). With a free account (needed for one-
click updates, library blocks, Plus, Pro and what else uses the Silakon server), at start, at most once a day, the
app tells the Silakon server your account token, the Silakon version, the system (Linux, Windows or macOS) and a code made
from your computer's id (a hash, not the id itself). The server keeps your e-mail address, a hash of your password,
when you joined and were last seen, that version and system, your plan (Free, Plus or Pro, and its end date) and
those computer codes, so that accounts can be checked and banned for breaking the [terms of
use](https://silakon.com/terms). The same check says whether a newer version exists; it is downloaded only when you
press Update now. Without internet Silakon keeps working for 14 days after the last check.

When you make an account with an e-mail address and a password, the server sends one e-mail with a link to that
address (sent through Gmail, so Google handles that message), and the account works after the link is opened. If you
**Continue with Google** instead, Google tells the server only your e-mail address, that Google has checked it, and
a fixed Google account number; no password is stored for you then. Nothing else is read from your Google account.

Otherwise Silakon goes online only when you press a button that needs it (Community package lists, team Get latest /
Send my commits, Connect / Back up / Open from GitHub), and then only to the address you entered or to github.com;
and, to the Silakon server, when you add a library block for the first time, when a Plus or Pro account uses a paid
feature for the first time, when you use Silakon AI, and when you press Check answer in Practice. No usage data
about what you do in the app.

**Paying for Plus or Pro.** The payment company (Dodo Payments) takes the payment; your card details go to it, never
to the Silakon server. The payment company tells the Silakon server which account paid, for which plan, the dates of
the paid period, changes of plan, cancellations and refunds, and its payment, customer and subscription numbers; the
server keeps these to turn the plan on and off and to answer questions about a payment. If a payment cannot be
linked to an account, the server also keeps the e-mail address and amount it was paid with, so that it can be given
to the right account. Payment records are kept for as long as the tax rules in Jordan require, also after an account
is deleted.

**Library blocks.** Library blocks you add are downloaded from the Silakon server once and then kept on your
computer. Each download carries a code made from your account (not your e-mail address), so a copy given to others
can be traced back to the account it came from. The server counts downloads per block.

**Paid features.** For a Plus or Pro account, the paid features of that plan are downloaded from the Silakon server
the first time they are used (or in the background after the daily check), and removed when the plan ends.

**Silakon AI (Plus and Pro).** Silakon AI is off until you say yes in Studio. If you use it, your question and the
parts of your design it needs are sent through the Silakon server to OpenRouter (a company in the United States),
which passes them to a company that runs the AI model you picked in Studio; that company writes the answer. Before a
model is used for the first time, Studio names the company that made it and its country and asks for your yes. Today
every model on the list is made by a company in China (DeepSeek, Alibaba, Z.ai, Moonshot AI); the company that runs
the model for you may be in another country. Silakon tells OpenRouter to use only hosts that do not keep your
request and do not use it for training. OpenRouter is not told who you are: no account, e-mail or internet address
of yours is sent to it. The Silakon server passes your request on and does not store or log it; it keeps only how
much each account used in each month (dollars, tokens in and out, number of answers), to apply your plan's monthly
AI amount, and the total for the whole service per day. OpenRouter and the model's host handle the request under
their own terms. You can take your yes back in Settings.

**Use your own AI (Plus and Pro).** If you connect your own AI app (for example Claude or ChatGPT / Codex), the
connection runs on your computer: what that app reads from your project goes to that AI company under your own
account with them. Silakon does not see it and does not send it to the Silakon server.

**Practice.** When you press Check answer, the answer file for that exercise (and nothing else from your project) is
sent to the Silakon server, graded and then deleted: it is never stored. For each exercise the server keeps how many
times you checked, your best score and when you solved it, so that hints appear at the right time.

This website and its downloads come from the Silakon server. Like most web servers it keeps a normal web log (time,
the page or file asked for, and your internet address); old entries are overwritten as the log grows. A download is
counted per file and day, without your address.

If you [report a problem](https://silakon.com/feedback), the server keeps what you type (and your e-mail address
only if you give one) so that it can be read and answered.

To have your account deleted, [ask here](https://silakon.com/feedback) with the e-mail address of the account.

## Licences

- Silakon Studio itself: free to use. See [TERMS.md](TERMS.md).
- The official library blocks: for Silakon users only (`LICENCE.md` inside the library folder).
- The bundled open-source tools (Icarus Verilog, Verilator, Yosys, slang, nextpnr, openFPGALoader, Surfer,
  Graphviz, ...) keep their own licences. `THIRD_PARTY.md` lists them, and `SOURCES.txt` links each tool's
  source code at the exact version bundled.

## Feedback

Use the form at https://silakon.com/feedback: what you tried, what you expected, what happened, and your
system (Linux distribution or Windows version). For a problem with a design, Studio's **Get help** button makes a zip with only the files needed.
