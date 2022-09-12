# logic-stream-engine

A comprehensive framework designed for orchestrating complex data flows, implementing robust networking APIs, and executing secure, logic-driven automation tasks. This engine provides the backbone for handling intricate workflows, dynamic routing, and secure data manipulation.

## ✨ Features

*   **Complex Data Flow Orchestration:** Design and manage intricate sequential and parallel workflows for data processing, utilizing robust custom hook systems and core contact flow handlers.
*   **Robust Networking APIs:** Implement powerful communication mechanisms, including P2P strategies, custom routing, and service extension capabilities via Istio utilities.
*   **Logic-Driven Automation:** Execute automated tasks based on custom logic, integrated tool calls, and dynamic rule manifests (`rules_manifest.toml`).
*   **Secure Data Handling:** Implement cryptographic operations, including JSON Web Encryption (JWE) decryption, ensuring security across the data streams.
*   **Dynamic Configuration:** Centralize system settings and operational parameters using TOML-based configuration files (module, database, and rules).
*   **Extensible Services:** Support for custom plugins, extension services, and customizable input/form handling mechanisms.
*   **Detailed Monitoring & Audit:** Log workspace history and facilitate robust end-to-end testing for operational validation.

## 🚀 Getting Started

### Prerequisites

Ensure you have [Node.js/NPM](https://nodejs.org/) and [Rust/Cargo](https://www.rust-lang.org/) environment configured to develop the system components.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kevnguyener918/logic-stream-engine.git
    cd logic-stream-engine
    ```

2.  **Configure Environment:**
    Configure the framework by setting up required configuration manifests:
    *   Create or populate `module_config.toml` for module definitions.
    *   Establish security and workflow rules in `rules_manifest.toml`.
    *   Define external service integration and data structure schemas in `supabase_config.toml`.

### Running the Engine

The application's operation is driven by specific entry points within the core logic handlers:

*   **Orchestrate Execution:** Utilize the `src/core/command_runner.ts` to execute structured automation tasks.
*   **Process Flow:** Initiate complex data handling through `src/core/contact_flow_handler.ts`.
*   **Manage Routing:** Activate networking capabilities and dynamic routing configurations via `src/network/network_api.ts` and route establishment files.

## ⚙️ Core Modules

The engine is structured around specialized modules that interact seamlessly to achieve complex orchestration.

### Networking & Connectivity
Modules dedicated to external and internal communication, handling data routing, and service extension.
*   `src/network/network_api.ts`: Centralized definitions for network communication and routing policies.
*   `src/network/push_routes.ts`: Logic for sending outbound network requests and establishing routes.
*   `src/network/p2p_strategy.ts`: Implementations for peer-to-peer data strategies.
*   `src/network/extension_service.ts`: Mechanism for integrating external logic hooks and custom functionalities (e.g., Istio utilities).

### Core Logic & Execution
The heart of the engine, managing automation logic, security protocols, and state management.
*   `src/core/command_runner.ts`: The execution engine for running logic-driven automation and command executions.
*   `src/core/suggestion_logic.ts`: Implements decision-making and logic for route selection or action suggestions.
*   `src/core/jwe_decrypt.ts`: Handles secure decryption and verification of encrypted data, ensuring data integrity.
*   `src/core/elf_parser.ts`: Module for parsing complex data structures.
*   `src/core/contact_flow_handler.ts`: Manages complex, orchestrated data paths across the system.

### Data & Utilities
Tools designed to manage system configuration, data storage, and generalized utility functions.
*   `src/utils/list_utils.ts`: Utilities for working with lists and data manipulation.
*   `src/db/workspace_history.ts`: Persistence layer for tracking workflow execution history and workspace data.
*   `src/config_import.ts`: Logic for importing and reading module configurations.
*   `src/utils/subschema_utils.ts`: Utilities for managing and validating schemas.

### Frontend & Interfaces
Components required for defining user flows and handling external interactions.
*   `src/input-group.tsx`: Component for defining input fields in user interface.
*   `src/form_fields.tsx`: Templates and logic for defining structured form fields.

---
***Developed by kevnguyener918***