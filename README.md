# Duchess V7 – Dewey
Classic mainframe chess meets a modern user interface.

Dewey (Duchess User Interface, or DUI) is a revival and enhancement of Duchess, the pioneering computer chess program developed at Duke University during the 1970s by Tom Truscott, Bruce Wright, Eric Jensen, and their collaborators.

Based on Duchess V6.12.03, this release preserves the original search and evaluation algorithms while introducing modern user interfaces and a substantially expanded VSAM opening book containing more than 15 million records.

Developed for IBM MVS under Hercules, Duchess V7 offers three distinct modes of operation: the original text-oriented Classic mode, the full-screen Dewey/3270 interface, and the Windows-based Dewey/GUI.

The interface has changed. The intelligence across the board still bears the unmistakable signature of its creators.


## Three Ways to Play

Duchess V7 offers three alternative operating modes, all powered by the same chess engine.

### Classic Mode

The original text-oriented TSO interface has been preserved, allowing players to experience Duchess much as they could more than four decades ago.

![Duchess V7 – Classic Mode](images/Dewey-Classic.png)

### Dewey/3270

A full-screen, color 3270 interface implemented in IBM System/370 Assembler Language, featuring a chessboard, command input, captured-piece displays, context-sensitive help, game history and playback.

![Dewey/3270](images/Dewey-3270.png)

### Dewey/GUI

A Windows graphical interface featuring a conventional chessboard, graphical chess pieces, drag-and-drop move entry, command buttons, help, game history and playback. Communication with the MVS application is accomplished through Hercules-emulated channel-to-channel (CTC) devices.

![Dewey/GUI](images/Dewey-GUI.png)


## What's New in V7

- Preservation of the original Duchess search and evaluation algorithms.
- Two new user interfaces: Dewey/3270 and Dewey/GUI.
- A substantially expanded VSAM opening book containing 15,296,951 records.
- Game history and interactive playback facilities.
- Convenient installation and configuration procedures.
- Source code and rebuilding procedures for the newly developed software.
- Programs and JCL for constructing customized opening books.
- Comprehensive user and technical documentation.

## System Requirements

- IBM OS/VS2 MVS 3.8j with TSO, running under Hercules.
- A 3270 terminal or terminal emulator, with color and extended display attributes for Dewey/3270.
- Adequate DASD storage; an empty 3390 volume is recommended.
- For Dewey/GUI, a 64-bit Windows PC and two Hercules CTCT devices.

Dewey has been tested under SDL Hercules Hyperion 4.9.1, and the Windows client has been tested under Windows 10 and Windows 11.

An existing Duchess installation is not required. Neither Python nor a development environment is required for normal installation and operation.

## Download and Installation

The complete distribution is available from the [Releases](https://github.com/AngeloSomaschini/Dewey/releases) section of this repository.

The distribution includes the MVS virtual installation tape, the Windows graphical client installer, documentation, and the materials required to maintain and rebuild the newly developed software.

Please consult Chapter 2 of the User's Guide before proceeding with installation.

## Documentation

Two complementary manuals accompany the distribution:

- **User's Guide** — Installation, configuration, operation, command reference, and troubleshooting.
- **Technical Reference Manual** — Architecture, internal implementation, communication protocols, opening-book construction, and software rebuilding procedures.

Both manuals are supplied in PDF format.

## Copyright and Licensing

The original Duchess program retains its original copyright and licensing status.

Dewey and the newly developed opening-book construction programs and utilities are released under the MIT License (Copyright © 2026 Angelo Somaschini).

The MIT License does not extend to the original Duchess program, its modified modules, or third-party materials.

Please refer to the complete legal notices, licensing provisions, and disclaimers accompanying the distribution.

## Acknowledgments

This project is dedicated to the pioneering work of Tom Truscott, Bruce Wright, Eric Jensen, and their collaborators at Duke University.

Grateful acknowledgment is also extended to the Hercules and MVS enthusiast communities, whose remarkable work has made it possible to continue developing and operating software for the IBM System/370 architecture.

Particular thanks are due to Shelby Lynne Beach, whose MVS Dynamic Debugging Tool inspired the communication architecture employed by Dewey/GUI.

Acknowledgment is also made to the compilers and maintainers of Lumbras GigaBase, whose chess game collection provided the foundation for the expanded opening book.

---

Developed by Angelo Somaschini — December 2026.
