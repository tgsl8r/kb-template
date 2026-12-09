---
title: Tag registry
type: reference
status: draft
tags:
  - area/reference
---

# Tag registry

Every tag allowed in the vault. Add a tag here before using it. Rules for tags
are in [USAGE.md](USAGE.md#tags-broad-categories).

## Special

| Tag     | Definition                                                     |
|---------|----------------------------------------------------------------|
| `inbox` | Not yet sorted: needs tags, links and hub entries. Temporary.  |

## area/

Which part of life the note belongs to. Every note has at least one.

| Tag              | Definition                                                     |
|------------------|----------------------------------------------------------------|
| `area/work`      | The day job: systems, processes, how-tos, decisions            |
| `area/projects`  | Personal software and hardware projects                        |
| `area/learning`  | Studying languages, frameworks, CS concepts, electronics       |
| `area/reference` | Setup guides, cheat sheets, lookup material, permanent links   |

## lang/

Programming and scripting languages.

| Tag           | Definition                         | Aliases          |
|---------------|------------------------------------|------------------|
| `lang/c`      | C                                  |                  |
| `lang/cpp`    | C++                                | C++, cxx         |
| `lang/python` | Python                             | py               |
| `lang/rust`   | Rust                               | rs               |
| `lang/lua`    | Lua                                |                  |
| `lang/shell`  | Shell scripting (bash, zsh, POSIX) | bash, zsh, sh    |

## tool/

Tools, frameworks, applications and operating systems.

| Tag             | Definition                                            | Aliases                     |
|-----------------|-------------------------------------------------------|-----------------------------|
| `tool/cmake`    | CMake build system generator                          |                             |
| `tool/make`     | GNU Make and Makefiles                                | gmake                       |
| `tool/clang`    | Clang toolchain and tools                             | clangd, clang-tidy, clang-format |
| `tool/docker`   | Docker and containers                                 | podman, containers          |
| `tool/git`      | Git version control                                   |                             |
| `tool/neovim`   | Neovim editor and its plugins                         | nvim, vim                   |
| `tool/copier`   | Copier project templating                             |                             |
| `tool/obsidian` | Obsidian and this vault's tooling                     |                             |

## topic/

Concepts, independent of any one language or tool.

| Tag                       | Definition                                              | Aliases           |
|---------------------------|---------------------------------------------------------|-------------------|
| `topic/build-systems`     | Compiling, linking, dependency management, packaging    | builds            |
| `topic/dev-environment`   | Editor, shell and workstation setup                     | dotfiles          |
| `topic/debugging`         | Debuggers, sanitisers, diagnosing faults                | gdb, dap          |
| `topic/testing`           | Unit, integration and other testing                     |                   |
| `topic/concurrency`       | Threads, async, synchronisation, memory ordering        | async, threading  |
| `topic/data-structures`   | Data structures and their trade-offs                    |                   |
| `topic/algorithms`        | Algorithms and complexity                               |                   |
| `topic/networking`        | Protocols, sockets, network configuration               |                   |
| `topic/linux`             | Linux internals and system administration               |                   |
| `topic/power-management`  | Battery life, suspend, CPU frequency and power states   | battery, suspend  |
| `topic/embedded`          | Microcontrollers, firmware, bare-metal and RTOS work    | firmware, mcu     |
| `topic/electronics`       | Circuits, components, schematics, PCB design            | circuits, pcb     |

## hw/

Specific hardware: devices, boards, chips.

| Tag           | Definition                                   | Aliases         |
|---------------|----------------------------------------------|-----------------|
| `hw/stm32`    | ST STM32 Arm Cortex-M microcontrollers       | stm, stm32cube  |
| `hw/esp32`    | Espressif ESP32 Wi-Fi/Bluetooth microcontrollers | esp, esp-idf |

## project/

Named personal projects. Each one also has a hub note.

| Tag                    | Definition                                         |
|------------------------|----------------------------------------------------|
| `project/example-project` | Example: replace with a real project, and give it a hub |
