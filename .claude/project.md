# Project Rules — Cortex-M Architecture

This file is owned by the project; it was created from the template
`npm-packages-helper/templates/first-time/.claude/project-liquid.md`
and is never regenerated.

`CLAUDE.md` imports this file. Put here only the rules for this
project; the rules common to all projects are generated into
`CLAUDE.md` and are changed in the `npm-packages-helper` templates.
Where a rule here contradicts `CLAUDE.md`, the rule here applies.

## Project overview

The package is the µOS++ IIIe Arm Cortex-M port. It is a submodule of
the µOS++ IIIe Suite (`targets/architectures/cortexm`); the rules of the
suite are in its `.claude/project.md`.

- The port files are `include/cmsis-plus/rtos/port/*.h` and
  `src/rtos/os-core.cpp`.
- Some of the port headers have function definitions, and are included
  only by one source file of the RTOS, so that the lists of source files
  of the existing projects do not change: `exception-handlers.h` (the
  reset entry and the fault handlers), `initialize-hardware.h` (the
  default hardware hooks), `terminate.h` (the default `os_terminate()`),
  and `trace-itm.h`. Do not add source files; put such content in headers.
- `include/cmsis-plus/cortexm/exception-handlers.h` declares the handlers;
  it is used by the devices and by the applications, and its path must not
  change.
- `rtos/port/os-c-inlines.h` is included by `cmsis-plus/diag/trace.h`, so
  it accesses the registers by address, and must not include
  `<cmsis_device.h>`.
- The contract with the RTOS is declared in the `os::rtos::port`
  namespace, in `include/cmsis-plus/rtos/os-decls.h` of the RTOS; a
  change on either side is checked against the other, committed
  separately, and the commit message names the commits of the other
  repository that it needs.
- The coding conventions are those of the RTOS
  (`rtos/.claude/project.md` in the suite).
