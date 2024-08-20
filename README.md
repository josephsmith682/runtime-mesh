# runtime-mesh

**Provides the core runtime engine, platform interfacing tools, and layered structure necessary for embedded software development.**

`runtime-mesh` is a specialized software framework designed to serve as the foundation for creating complex embedded systems and platform-aware applications. It implements a layered architecture, facilitating seamless interaction between core runtime logic, hardware interfaces, networking services, and utility functions. Written in Zig, the project focuses on providing reliable, performant, and highly customizable core functionalities for resource-constrained environments.

## Features

*   **Core Runtime Engine:** Provides the centralized mechanism for executing software logic, managing system startup sequences, and handling general runtime operations.
*   **Platform Interfacing:** Includes modules dedicated to interfacing with diverse hardware platforms, exemplified by examples for embedded systems (e.g., STM32 ADC examples).
*   **Modular Design:** Implements a strict layered structure enabling scalable and maintainable embedded software.
*   **Network Integration:** Features tools for networking, including a `webview_bridge`, facilitating communication between core applications and external systems.
*   **Data Management:** Includes facilities for persistent data access, such as a `mysql_request_queue`, allowing for structured queuing of commands and requests.
*   **Asset and Debug Utilities:** Provides powerful utility tools for asset bundling, debugging (zero-native debug), and overall system automation to streamline embedded development workflows.
*   **Application Entry Points:** Defines distinct starting points for applications, including server, command-line interface (CLI), and core application structure.

## Architecture and Structure

The repository utilizes a comprehensive structure focusing on separating concerns:

*   **Core Layer (`src/core/`):** Contains the heart of the runtime, including system startup, core runtime operations, and geometric processing utilities.
*   **Platform Layer (`src/platform_interface/`):** Manages all hardware-specific interactions, allowing the runtime to be executed across different microcontrollers and environments.
*   **Network Layer (`src/network/`):** Handles communication pathways, notably including functionality for webview integration.
*   **Utility Layer (`src/utils/`):** Houses cross-cutting tools for debugging, asset handling, and system automation.
*   **Service Layer (`src/db/`):** Implements external services necessary for data queuing, exemplified by the MySQL request queue functionality.
*   **Application Entry Point:** Core files provide entry points for the user application logic (e.g., `src/app.zon.zig`, `src/server.zig`).

## Setup

`runtime-mesh` is developed using the Zig programming language.

### Prerequisites

You will need a recent stable toolchain for the Zig compiler to build the project.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/josephsmith682/runtime-mesh.git
    cd runtime-mesh
    ```
2.  Compile the project:
    ```bash
    zig build -Drelease-metadata=true -Dbuild-exe=bindir ./install.zig
    ```
    *(Note: Detailed instructions for specific dependencies will be found within the relevant files, for example, related to platform interfaces, such as examples for ARM/STM32 targets.)*