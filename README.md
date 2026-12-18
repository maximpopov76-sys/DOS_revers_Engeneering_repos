# DOS Reverse-Engineering Repositories

A curated catalog for analyzing and rewriting DOS-era programs. Repository rows are sorted by GitHub stars (descending); counts are a snapshot taken on **2026-12-18 UTC** and are not a quality ranking. I searched for DOS reverse engineering, DOS disassembly, Ghidra/DOS, real-mode debugging, and DOSBox debugging. Included are repositories with a direct analysis/debugging role, plus the general platforms that make the practical toolchain work. Excluded are ordinary DOS applications, unrelated keyword matches, and duplicate mirrors.

## Repository catalog

| Stars | Repository | Role and qualification |
|---:|---|---|
| 103,321 | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) | Cross-platform, open-source disassembly, decompilation, scripting, and analysis suite. Useful static-analysis base; see the caveats and DOS-specific add-ons below. Apache-2.0; active upstream. |
| 3,852 | [joncampbell123/dosbox-x](https://github.com/joncampbell123/dosbox-x) | Cross-platform DOS emulator with broad DOS/application support and a built-in debugger. Useful for repeatable runtime observation and debugging. GPL-2.0; active upstream. |
| 1,858 | [dosbox-staging/dosbox-staging](https://github.com/dosbox-staging/dosbox-staging) | Cross-platform DOSBox continuation; includes debugger builds and is supported by an active project. Consider it as an alternative runtime, but verify whether its debugger exposes the controls your target requires. |
| 135 | [wjp/idados](https://github.com/wjp/idados) | IDA-to-DOSBox debugger plugin: interactive static and live debugging of DOS targets. The project's own setup requires a patched DOSBox build and notes version/platform limitations; last pushed 2016, so treat as legacy despite its popularity. License not declared in repository metadata. |
| 58 | [Gravelbones/GhidraDosToolbox](https://github.com/Gravelbones/GhidraDosToolbox) | Ghidra scripts/analyzer that resolve DOS software interrupts and supply DOS structures. Practical productivity aid; its README documents gaps in the interrupt list, carry-flag semantics, pointer caveats, and an experimental loader. Apache-2.0. |
| 55 | [lab313ru/idados_dosbox](https://github.com/lab313ru/idados_dosbox) | IDA/DOSBox debugger plugin fork. Archived; use the upstream project or newer alternatives for a fresh setup. GPL-2.0. |
| 27 | [johndoe31415/dosdebug](https://github.com/johndoe31415/dosdebug) | DOSBox trace tooling: converts full CPU logs, filters traces, formats them, interprets selected DOS calls, and supports instruction-to-pseudocode substitutions. A strong workflow idea for reducing large traces; last pushed 2020. GPL-3.0. |
| 25 | [mhugo/gdb_init_real_mode](https://github.com/mhugo/gdb_init_real_mode) | GDB initialization macros for real-mode debugging. Lightweight option when the emulator/target already exposes a compatible GDB stub; last pushed 2016. License not declared in repository metadata. |
| 21 | [FDOS/debug](https://github.com/FDOS/debug) | FreeDOS clone of the DOS `DEBUG` command. Useful as a reference or for basic DOS-side inspection, but not a modern analysis suite; last pushed 2015. License not declared in repository metadata. |
| 12 | [yetmorecode/ghidra-dosbox-agent](https://github.com/yetmorecode/ghidra-dosbox-agent) | Early Ghidra debugger-agent experiment for DOSBox-X; README explicitly says WIP and that DOSBox needs changes. Treat as a prototype. |
| 7 | [hezi/dosbox-x-gdb](https://github.com/hezi/dosbox-x-gdb) | DOSBox-X fork adding GDB support. README calls it WIP and cautions against important use; validate against your target before relying on it. GPL-2.0. |
| 3 | [DeDaggerate/ghidra-watcom-dos](https://github.com/DeDaggerate/ghidra-watcom-dos) | Ghidra 12.x extension for Watcom 16-bit real-mode calling conventions, near/far pointers, and compiler-library identification. High relevance for Watcom-built DOS binaries; newer and small, so check compatibility and test on a known sample. Apache-2.0. |
| 3 | [md0-code/DOSBoxXMCP](https://github.com/md0-code/DOSBoxXMCP) | MCP-controlled DOSBox-X for headless guest control, memory, frame capture, and instrumentation. A newer automation/observability aid, not a mature static analyzer. GPL-3.0. |
| 3 | [caiiiycuk/dosbox-x-mcp-server](https://github.com/caiiiycuk/dosbox-x-mcp-server) | MCP control of DOSBox-X's built-in debugger. Emerging integration; assess its maturity and safety before adding it to a workflow. |
| 2 | [64kramsystem/dos-mcp](https://github.com/64kramsystem/dos-mcp) | DOS-specific MCP tools for Ghidra and DOSBox-X. New integration project; evaluate before depending on it. Apache-2.0. |
| 2 | [lokkju/dosbox-x-remotedebug](https://github.com/lokkju/dosbox-x-remotedebug) | DOSBox-X remote-debug fork, a building block for attaching external debuggers. GPL-2.0. |
| 2 | [Patedam/DebugDosBox](https://github.com/Patedam/DebugDosBox) | Older DOSBox fork with an ImGui debugger interface. Its author describes the code as hackish and buggy; treat it as an interface experiment, not a quality signal. GPL-2.0. |
| 1 | [stucq/MS-DOS](https://github.com/stucq/MS-DOS) | MS-DOS reverse-engineering project; a potentially useful project-specific reference rather than a general tool. |
| 0 | [64kramsystem/ghidra-dosbox_x-connector](https://github.com/64kramsystem/ghidra-dosbox_x-connector) | Recent Ghidra 12.2 TraceRMI/GDB connector for 16-bit DOS in DOSBox-X. Promising architecture: reuses Ghidra's GDB agent and specifies real-mode language. Requires a custom DOSBox-X remote-debug build, Ghidra 12.2/JDK 25, and GDB with `i8086`; newer stack and limited adoption mean validate thoroughly. |
| 0 | [berobloom/wacky-re](https://github.com/berobloom/wacky-re) | Concrete DOS game reverse-engineering and byte-matching C decompilation project; useful as a worked example, not a general tool. GPL-3.0. |
| 0 | [kurlyak/MS-DOS-reverse-engineering](https://github.com/kurlyak/MS-DOS-reverse-engineering) | Small project-specific reverse-engineering repository; inspect its contents for relevance to your target. |
| 0 | [Player1UK/dosbox-debugger](https://github.com/Player1UK/dosbox-debugger) | DOSBox Staging fork focused on the debugger. A fork/prototype rather than the primary emulator distribution. |

## What looks dependable (beyond star counts)

**A practical starting stack:** use Ghidra for static analysis, then run a disposable copy of the program in DOSBox-X (or DOSBox Staging) and compare behavior with the disassembly. Start with the emulator's built-in debugger and logs before adding an integration layer. DOSBox-X is the strongest general-purpose runtime candidate here because it is actively maintained, cross-platform, and explicitly supports DOS applications; the two debugger integrations that advertise deeper Ghidra/GDB coupling are much newer and have narrower requirements.

**For more efficient analysis:**

- Use [GhidraDosToolbox](https://github.com/Gravelbones/GhidraDosToolbox) to name common DOS interrupt calls and add known DOS structures. It reduces repetitive interpretation, but the README warns that its interrupt map is incomplete and its experimental loader/pointer handling has caveats.
- For behavior that is hard to infer statically, collect DOSBox CPU traces and use [dosdebug](https://github.com/johndoe31415/dosdebug) to filter them down to system calls or a bounded instruction interval, render registers/labels, and simplify common instruction sequences. This can be much faster than hand-reading a huge full trace, though the repository is not recently maintained.
- Match tooling to compiler/runtime: [ghidra-watcom-dos](https://github.com/DeDaggerate/ghidra-watcom-dos) specifically models Watcom 16-bit near/far conventions. For other compilers, determine the memory model and calling convention before trusting decompiler output.
- For overlays or malformed/nonstandard MZ files, don't force the executable loader. Ghidra maintainers' advice in [issue #5206](https://github.com/NationalSecurityAgency/ghidra/issues/5206) was to load the original executable and model overlays, or import problematic bytes as raw binary and disassemble the regions of interest. For DOS segmented layouts, explicitly define memory/BIOS segments when useful; see [issue #1913](https://github.com/NationalSecurityAgency/ghidra/issues/1913). Far pointers split across registers/stack slots and DOS carry-flag return conventions can also need manual data-type/function-signature corrections; see [issue #892](https://github.com/NationalSecurityAgency/ghidra/issues/892) and the toolbox notes.

**Advice from practitioners:** the archived DOSBox Staging discussion [“Dosbox and Debugger with ImGUI frontend”](https://github.com/dosbox-staging/archived-discussions-for-dosbox-staging/discussions/3) calls out `wjp/idados` as a useful IDA + DOSBox route (at the time), while also warning that the ImGui fork was hackish and buggy. This reinforces checking setup instructions, compatibility, activity, and explicit limitations—not choosing by stars alone. That discussion is old, so treat its IDA recommendation as historical evidence, not a current compatibility guarantee.

## Selection checklist

1. Identify the executable format (MZ/COM, overlays, DOS extender) and compiler/memory model; test analysis on a small known routine before scaling up.
2. Separate static questions from runtime questions. Use Ghidra for cross-references/decompilation; use an emulator debugger or bounded trace for actual control flow, interrupts, hardware interactions, and self-modifying code.
3. Prefer projects with reproducible build/setup steps, maintained compatibility, tests or known-good samples, clear licensing, and documented limitations. A high star count is only one weak signal.
4. Analyze unknown binaries with disposable disk-image copies. Keep emulator debug/control listeners on loopback or disabled, and avoid sharing writable host folders with the guest.

## Search and freshness notes

This is a focused discovery, not an exhaustive census of every repository matching a broad search query. Stars and maintenance dates change; rerun GitHub searches before selecting a tool. An omitted or zero-star repository may still be useful, and a high-star repository may be stale or mismatched to a particular DOS extender/compiler.