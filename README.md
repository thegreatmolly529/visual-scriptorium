# Visual Scriptorium

A comprehensive framework designed for complex data processing, dynamic visual widget rendering, robust API management, and integrated code generation. Visual Scriptorium serves as an all-in-one platform for connecting raw data to dynamic visualizations, managed execution, and structured script development.

## 🚀 Overview

Visual Scriptorium aims to bridge the gap between complex data structures, dynamic front-end rendering (widgets), and back-end API services, all within a structured environment enhanced by built-in testing and code generation capabilities.

This framework handles the entire lifecycle: from reading data (`pom_data.json`, `data_analysis.json`, geometric parsing via `dxf_parser.js`) and internal system prompts to generating executable logic and managing asynchronous network requests via structured API routes (`api_handler.js`, `api_client.js`).

## ✨ Features

- **Data Management & Analysis:** Processing, reading, and manipulating structured data files to drive the visual system.
- **Visual Widget Rendering:** Dynamic class-based management for rendering interactive visual widgets and content, supporting resizable features.
- **API Management:** Full integration for managing API routes and client connections, enabling modular backend services (e.g., handlingFastify routes).
- **Code Generation:** Integrated capabilities for generating code libraries (`codegen_library.js`) and architectural reports (`system_prompt_architecture_report.md`).
- **Robust Testing:** Comprehensive unit and integration testing suites covering all core logic, network functionalities, error handling, and API routes.
- **Dynamic Interaction:** Logic for system prompts, custom routing, and real-time utility functions (e.g., autoscroll logic).
- **Modular Core:** Well-defined core components for visual evolution, tool rendering, and system operation.

## ⚙️ Setup and Installation

Visual Scriptorium is designed to be run via a Node.js environment utilizing its core services, data input, and API layer.

### Prerequisites

*   Node.js (LTS recommended)

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/thegreatmolly529/visual-scriptorium.git
    cd visual-scriptorium
    ```

2.  **Install Dependencies:**
    The core functionality relies on standard Node modules and specific packages. Install necessary project dependencies:
    ```bash
    npm install
    ```

3.  **Run Analysis (Example):**
    Execute a script that processes the input data and initializes the visual core modules. (Specific execution entry points are defined within the service layers.)

    *Example:* To execute a full data cycle and routing setup:
    ```bash
    node src/main_entrypoint.js 
    # (Actual usage logic specific to system configuration must be developed against the provided core tools.)
    ```

4.  **Run Tests:**
    The framework includes extensive test coverage for API routing, network scripts, data validation, and core logic.
    ```bash
    npm test
    ```

## 📂 Structure Overview

The repository is structured to separate concerns between data handling, core application logic, external network/API interactions, system utilities, and corresponding testing units.

*   **`src/`**: Contains the core source code and logic modules.
    *   `src/core/`: Fundamental classes and visual evolution models.
    *   `src/api/`: API handling and client interactions.
    *   `src/utils/`: General purpose utility functions for handling errors, input validation, and behavior like autoscrolling.
    *   `src/network/`: System components for networking and external scripts.
*   **`tests/`**: Directory containing comprehensive unit and integration tests for all modules (e.g., `fastify_route_test.js`, `test_manifest.js`, `crypto_test.js`).
*   **`pom_data.json`, `data_analysis.json`**: Data sources utilized by the framework.