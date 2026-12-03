# reFAMOUS
inFAMOUS Second Son on bbport's engine: a native Windows port that runs the game's own PS4 code directly and translates its graphics to Vulkan, with game memory the GPU reads in place. Work in progress; bring your own 01.07 dump.

> **No game files are included.** You need a dump of your own copy (CUSA00223 US or CUSA00004 EU)
> with update 01.07. Not affiliated with Sony Interactive Entertainment or Sucker Punch Productions.

## Status

**Not playable yet.** This repository is [bbport](https://github.com/deadinside28/bloodborne_pc)
0.7 (a native port of Bloodborne) with the work to run inFAMOUS Second Son on its translation
core instead of the shadPS4 video core that [issn_pc](https://github.com/Liondarkz/issn_pc) uses.
To play Second Son today, use issn_pc.

Done so far: bbport builds natively on Windows in MSYS2 CLANG64 (`bash build.sh`) and runs
Bloodborne; Second Son's 01.07 eboot loads with every import resolved, runs on Intel CPUs through
issn_pc's ISA rewrite (SSE4A), and reaches the title screen. Not tested past it yet. Plan, milestones and measurements:
[docs/ISSN_PORT.md](docs/ISSN_PORT.md).

## Building (Windows)

MSYS2 with the CLANG64 packages listed in issn_pc's `packaging/windows/README.md`, then in an
MSYS2 shell:

```bash
git clone --recursive https://github.com/V00zi/reFAMOUS.git && cd reFAMOUS
bash build.sh          # out/bb-probe.exe
```

## Credits

- **bbport** (deadinside28, Supermedo and contributors): the engine, runtime and tools this is
  built on. Its own README: [README.bbport.md](README.bbport.md).
- **issn_pc** (Liondarkz) and its sources (axylpup, HayatoG, Ayoub, gow3_pc by Felipe Prado): the
  Second Son runtime code, game hooks and fixes being moved over.
- **shadPS4** and its team: where bbport's renderer and shader recompiler started.

## License

GNU GPL v2 or later ([LICENSE](LICENSE)), as bbport and issn_pc. Third-party components keep
their licenses.
