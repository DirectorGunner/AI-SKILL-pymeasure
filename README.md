# PyMeasure Agent Skill

![PyMeasure agent skill: Instruments + Drivers, Procedures + Results, Qt + Sequencing](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the PyMeasure documentation as 6,988 reference pages, for automating laboratory measurements in Python: instrument drivers for more than 60 manufacturers, organized by maker and model, VISA, serial and Prologix adapters, Procedures, Parameters, Results and Workers, and Qt measurement windows with live plots, queues and sequences.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-pymeasure -g
```

This installs the skill as `pymeasure` for each coding agent it finds on your computer; without `-g` it goes into the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder:

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-pymeasure ~/.claude/skills/pymeasure` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-pymeasure ~/.agents/skills/pymeasure` |

</details>

## Use

Ask your agent about PyMeasure as usual; it loads the skill when a task matches. You can also call it by name with `/pymeasure` in Claude Code or `$pymeasure` in Codex.

- "How do I write a driver property that rejects voltages outside -1 V to 1 V?"
- "How do I queue several runs with different parameters in a ManagedWindow?"
- "How do I make my Procedure stop when Abort is pressed?"
- "How do I connect to a GPIB instrument through a Prologix adapter?"
- "Which properties does the PyMeasure driver for the SR830 lock-in amplifier provide?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Getting started](references/getting-started/INDEX.md), [related projects](references/about/INDEX.md) | 12 | Installing with pip or conda, installing VISA, checking the version, a quick start |
| [Connections](references/connections/INDEX.md), [adapter APIs](references/adapters/INDEX.md) | 77 | Connecting to an instrument, connection settings, VISA, serial, Prologix, protocol and fake adapters |
| [Measurement procedures](references/measurement-procedures/INDEX.md), [experiment APIs](references/experiment/INDEX.md) | 120 | From a script to a Procedure, an IV measurement tutorial, metadata, logs, Parameters, Results, Workers, listeners, experiments in notebooks |
| [Graphical measurements](references/graphical-measurements/INDEX.md), [display APIs](references/display/INDEX.md) | 309 | ManagedWindow, queue and abort, dock layouts, plot options, the sequencer, the estimator, the plotter, the console, browser, curves, inputs and widgets |
| [Driver development](references/driver-development/INDEX.md) | 72 | Instrument design, properties with validators, channels, protocol tests, the test generator and helpers |
| [Instrument APIs](references/instruments/INDEX.md) | 6,287 | Drivers for more than 60 manufacturers and over 400 instrument and channel classes, down to each property and method, plus the base classes, channels, validators and fake instruments |
| [Contributing to PyMeasure](references/development/INDEX.md) | 13 | Coding standards, docstrings, unit testing, using the development version, pull requests |
| [Release history](references/release-history/INDEX.md) | 96 | Changes from 0.1.0 to 0.16.0 and upcoming changes, for version-specific behavior and migration |

Match the driver, interface, firmware, physical units and allowed values to the instrument in use. The references do not replace checking a measurement on the target hardware.

## When agents load this skill

Use when working with PyMeasure scientific measurement, instrument control and experiment automation: Instrument/Channel APIs, instrument drivers, dynamic properties and validators, VISA/serial/Prologix adapters, Procedures, Parameters, Experiments, Workers, Results, plotting, Qt windows or measurement sequencing. Not for raw PyVISA alone, unrelated instrument libraries or general Python.

## The work behind the references

Workflow documentation and API contracts are organized separately, with descriptive instrument routes and linked supporting examples. The instrument references are organized by model, and an FSL sweep-property error was corrected while keeping the units and operation context around it.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a driver page that no longer matches PyMeasure's API or a missing instrument, and the PyMeasure documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://pymeasure.readthedocs.io/en/latest/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
