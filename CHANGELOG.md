# Change Log

All notable user facing changes to this project will be documented in this file. The format is based on [Keep a Changelog](http://keepachangelog.com/)

## 0.9.0 - 2026-12-09

### Skills and Device Guidance

- Added PSOC™ Control C3 PSC3P8/M8/P7/M7 support: agent instructions and workspace overview for the main CM33 + PPCA multi-core layout, and skills for PPCA boot and allocation, ATOP analog, EPU trigger chains, Device Configurator, and debug. Replaces the earlier limitation notice for these variants.
- Improved skill selection for boards and MCUs without a specific manifest match: generic skills are deployed as a fallback, and project planning identifies when its guidance is generic.
- Improved Device Configurator guidance with a device-neutral fallback and PSOC™ Edge E84-specific instructions.
- Added a TRAVEO™ T2G multi-core setup skill for creating a custom CM0+ project that starts the CM7 application cores or the CM4 application core.
- Added TRAVEO™ T2G guidance for IPC driver messaging between the CM0+ and CM7 or CM4 cores, including word exchange, buffer hand-off, request/reply, and routing values from multiple cores to the debug UART owner.
- Clarified TRAVEO™ T2G SMIF guidance for external-flash programming, including when XIP programming settings apply.
- The AI assistant can now diagnose crashes on boards debugged through a SEGGER J-Link probe, with no OpenOCD configuration. It detects the probe from the project's `BSP_PROGRAM_INTERFACE` and `launch.json`, attaches to the selected core without resetting it, and reports the fault, its source line, and the call stack. It also checks that the core it read is the core you asked for. Validated on PSOC™ Control C3 and PSOC™ 6. J-Link support covers fault analysis only: scripted board reset still needs KitProg3 (use the board's reset button with J-Link), and J-Link breakpoint workflows are not included.

### Fixes and Reliability

- Security: the AI Assistant's MCP server and its connections to the extension now accept connections only from the local computer. Previously, other devices on the same network could reach the MCP server and run builds or ModusToolbox tools when Windows Firewall allowed it.
- Restored the automatic handoff from AI-assisted project planning to the newly created project on current VS Code and Copilot Chat versions. The project opens in place of the planning workspace and the plan loads into a new chat, so it uses the project's newly generated AI instructions and skills. If the handoff can't run, the assistant points you to **Open Workspace and Continue Work** in the Command Palette, which opens the project in a new window and also loads the plan.
- Fixed the AI-assisted project planning workspace losing its skills on Windows. Starting AI project creation again, or updating the extension, while a planning chat was open could fail with "EPERM: operation not permitted" and leave the planning workspace empty. The planning workspace is now updated in place.
- Files the assistant writes to a project's `.modustoolbox` folder are now ignored by git. The previous `.gitignore` pattern had no effect.
- The plan from AI-assisted project planning now reaches the new project even when it opens in a different VS Code profile. If the plan can't be loaded into chat, you can retry. A project whose plan was never run offers to run it.
- Fixed AI-assisted project creation failing when ModusToolbox is installed outside the default location (for example `C:\Infineon\Tools\ModusToolbox`), because the AI Assistant's MCP server couldn't start. The MCP server now also finds ModusToolbox installations registered with the Infineon Developer Center. Setting `CY_TOOLS_PATHS` still takes priority.
- The extension requires VS Code 1.109 or later, where agent skills are enabled by default. VS Code 1.149 or later is recommended for the most reliable AI Assistant experience.

- Improved AI instructions generation: it now reports success and failure accurately, shares overlapping requests instead of running them twice, avoids duplicate error messages, and lets other extensions check readiness and generation results.

## 0.8.0 - 2026-10-23

### Skills and Device Guidance

- Extended the `mtb-debug-workflow` skill to TRAVEO™ T2G, PSOC™ 6, and PSOC™ 4 boards, so the AI assistant can now diagnose crashes on CM7, CM4, and CM0+ cores as well as on PSOC™ Edge E84. Crash reports now name the fault type and the source line where it happened, and warn when the firmware on the board is older than your source code.
- Replaced incompatible C3-specific guidance for PSC3M7/M8/P7/P8 with a limitation notice, while retaining common skills and instructions.
- Added TRAVEO™ T2G- and PSOC™ 4-specific agent instructions and workspace overviews.
- Added Device Configurator guidance for PSOC™ 4 HV.

### Discovery and Project Planning

- Added device-neutral agent instructions and MCU-based skill fallback for custom BSPs and added related-board catalog fallback for custom BSPs, with explicit substitution notices while allowing manifest entries to declare both board and MCU matches, with board-first fallback.
- Added ranked code-example search using board vocabulary and free-text queries.

### Fixes and Reliability

- Restore retries after failed initial manifest loads, including caller-recovered panics, while keeping selected sources fixed until server restart.
- Board-not-found errors in generated workspace documentation now include the loaded manifest URLs or local paths to help diagnose source selection.
- Added **Configure Documentation Auto Refresh** to the Command Palette to open the workspace documentation refresh setting directly.
- Select manifest sources at startup using Local Content Mode, environment or China/custom URL overrides, local manifest lists, and installed content packs. Tech packs load without an EAP; only the selected EAP supplements the base catalog. Local files bypass disk caching; remote refreshes no longer block catalog requests.
- Implemented **Restart ModusToolbox MCP Server** without reloading the VS Code window. Effective manifest-source setting changes offer **Restart & Regenerate Instructions**, **Restart MCP Server**, or **Later**. The combined action explicitly regenerates after a successful restart; restart-only respects auto-refresh settings. Use the command manually after pack upgrades or local manifest edits.
- Improved workspace-analysis error reporting and prevented cascading instruction-generation failures.
- Fixed stale pre-rename skill sessions and improved periodic manifest refresh.
- Fixed BSP detection to use the project's configured target.

## 0.6.0 - 2026-09-28

### Public Support and Issue Tracking

- Added links to the [public support repository](https://github.com/Infineon/modustoolbox-ai-assistant) and [issue tracker](https://github.com/Infineon/modustoolbox-ai-assistant/issues) for bug reports, feature requests, and usage questions.

### Skill Updates

- Added prompts to regenerate deployed skills and instructions when the extension version changes, with an option to suppress reminders for that version.
- Added user-visible error reporting for exceptions while loading or copying manifest-selected AI assets.
- Updated the supported-device list to include PSOC™ 4 HV and TRAVEO™ T2G as supported in preview.
- Added an SCB LIN slave middleware skill for the PSOC™ 4000T family.
- Added an HPPASS analog subsystem skill for PSOC™ Control C3 (PSC3M5/PSC3M6) covering SAR ADC, CSG comparator/DAC, Autonomous Controller state tables, and 3P3Z filter bring-up. It is now deployed to all Control C3 boards.
- Added the `mtb-multi-core-retarget-io` skill for PSOC™ Edge E84 devices to guide multi-core `printf()` setup. Library-installation guidance now checks debug UART ownership to avoid conflicting output from multiple cores.
- Added the `mtb-smif-storage` skill for TRAVEO™ T2G CYT3DL, CYT4DN, CYT4BF, and CYT6BJ devices, which sets up SMIF external flash and PSRAM, including XIP memory-mapped access.

### Discovery and Project Planning

- Added keyword and category filtering, category summaries, and keyword-search result limits to code-example discovery, reducing the amount of catalog data needed in AI conversations.
- Improved project planning to verify available skills for the selected board, validate board and template choices, and confirm proposed project names and directories before project creation.

## 0.5.0 - 2026-08-28

- Added device-aware deployment so generated AI instructions and skills match the active board and MCU, with obsolete generated assets removed.
- Expanded preview guidance for PSOC™ Edge E84 and PSOC™ Control C3, including Control C3 configuration, debugging, FreeRTOS, and retarget-I/O workflows.
- Improved project creation handoff, board skill discovery, and ModusToolbox build workflows.
- Improved extension responsiveness and MCP session cleanup during AI asset and tool operations.
- Included the README and changelog in packaged extensions so VS Code can display release documentation.

## 0.1.21 - 2026-05-21

- Changed extension id. Now "modusToolbox-ai"
- Changed logger identifiers to "mtbai.ext" and "mtbai.srv" for the extension and server respectively
