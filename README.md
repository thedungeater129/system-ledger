# system-ledger

A framework for managing hardware interaction, memory fabric definitions, and cryptographic attestation protocols.

## Description

`system-ledger` is a low-level software framework designed to interface directly with hardware components, manage complex memory systems, and implement cryptographic attestation mechanisms. It provides foundational layers for defining memory structures, controlling system modes, handling hardware specifics (such as TPM interaction and various bus protocols), and managing network communications in a secure and reproducible manner.

This framework serves as the backbone for systems requiring precise control over hardware resources and verifiable system states.

## Features

*   **Hardware Interaction Management:** Provides modules for interfacing with various hardware devices, including memory controllers and bus logic (e.g., NV systems).
*   **Memory Fabric Definition:** Includes definitions and controls for defining the system's memory structure and access pathways (`memory_fabric.h`).
*   **Cryptographic Attestation:** Implements protocols and interfaces for hardware cryptographic modules (TPM) to establish and verify system integrity.
*   **System Mode Control:** Facilitates management and switching between various operational system modes.
*   **Utility Functions:** Offers essential utility functions for encoding, data manipulation, object iteration, and low-level system logging.
*   **Protocol Client:** Includes functionality for network communication clients to interact with external services.
*   **Module Integration:** Supports the binding and handling of diverse hardware and functional modules.

## Architecture Overview

The framework is organized around core concepts split into hardware definitions, low-level execution paths, and high-level modules.

**Core Modules:**
*   **Core:** Contains fundamental definitions, system utilities (logging, locale settings), basic data structures, and critical control functions.
*   **Hardware Interface:** Manages specifics related to memory structure definitions and device registers.
*   **Attestation Layer:** Handles cryptographic functions for hardware validation and secure reporting.

**Functional Components:**
*   **System Drivers & Protocol Handlers:** Dedicated files for managing specific hardware communication channels, network protocol limits, and device controllers.
*   **Utility Layer:** Provides shared tools for data serialization, addressing calculations, and system introspection.
*   **Modules:** Extends core functionality through specific operational implementations (e.g., database connectivity, specialized external interfaces).

## Setup and Build

The framework requires a compilation environment capable of handling low-level system programming and often relies on specific hardware dependencies for operational execution.

### Prerequisites

*   A standard C compiler (e.g., GCC).
*   Knowledge of the target hardware and peripheral specifications (implied by names like `tpm_io_infineon`, `nv*` files).

### Compilation Guide

Due to the interdependencies, the compilation process typically involves compiling core library definitions before linking modules.

1.  Ensure all necessary hardware-specific definitions and utilities are compiled.
2.  Compile modules and link them against the core system utilities.
3.  Execute custom linking steps to associate platform-specific implementations and network drivers.

***Note:** Specific build instructions are determined by target platform configurations and the integration of all hardware definitions defined within the project.*