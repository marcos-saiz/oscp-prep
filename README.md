# OSCP+ Prep

Scripts, tools, cheat sheets, and methodology notes from my OSCP+ (PEN-200) training.

Built as I learn — nothing here is polished production code. It's working tools written during hands-on practice, documented so I (and anyone else studying) can understand what each piece does and why.

## Structure

```
├── scripts/
│   ├── bash/           # Bash scripts (enumeration, automation)
│   └── python/         # Python scripts (scanners, exploit helpers)
├── cheatsheets/
│   ├── linux-privesc.md
│   ├── windows-privesc.md
│   ├── active-directory.md
│   ├── web-attacks.md
│   ├── enumeration.md
│   └── tunneling.md
├── methodology/
│   ├── box-methodology.md      # Step-by-step approach for any box
│   ├── ad-attack-chain.md      # AD-specific methodology
│   └── report-template.md      # Pentest report template
└── notes/
    └── lessons-learned.md      # Things that tripped me up and how I fixed them
```

## What's Here

**Scripts** — Tools I wrote during training. Each script has comments explaining what it does, how to use it, and what I learned building it.

**Cheat Sheets** — Quick-reference docs for techniques and commands, organized by topic. Written in my own words after hands-on practice, not copied from other sources.

**Methodology** — My personal approach to attacking machines, refined through practice. The goal is a repeatable process I can execute under exam pressure.

**Notes** — Lessons learned, gotchas, and things that confused me until they didn't.

## Disclaimer

This repo is for educational purposes. Nothing here should be used against systems you don't have explicit authorization to test. All HackTheBox content references retired machines only.
