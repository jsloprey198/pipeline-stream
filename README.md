# pipeline-stream

Streamlines complex agent workflows by managing contextual state and real-time service pipelines.

pipeline-stream is a robust framework designed to manage the complexity inherent in modern agent-based systems. It provides the infrastructure necessary to handle sequential agent workflows, maintain precise contextual state across operations, and manage real-time service pipelines efficiently. By combining sophisticated state machine logic, contact management services, and real-time notification systems, it allows complex agent operations to be managed cohesively.

## Features

*   **Contextual State Management:** Manages and persists the contextual state throughout complex agent workflows, ensuring continuity and consistency.
*   **Real-Time Pipeline Management:** Provides mechanisms for managing and observing service pipelines in real-time.
*   **Agent Workflow Orchestration:** Implements service models and state machine logic to precisely control the execution flow of multi-step agent tasks.
*   **Service & Contact Intelligence:** Features dedicated services for handling contact data, service interactions, and contact-based routing rules.
*   **Dynamic UI Integration:** Provides components and utilities for integrating workflow states and agent status into user interfaces (Web/Tauri).
*   **Streamlined Services:** Dedicated modules for core functionalities like managing notifications, string utilities, and input parsing.

## Installation

### Prerequisites

*   Docker
*   Rust Toolchain (for building components)
*   Node.js environment (if applicable for React/TS frontends)

### Setup Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jsloprey198/pipeline-stream.git
    cd pipeline-stream
    ```

2.  **Configure Environment:**
    Review and configure the settings in the configuration file:
    ```toml
    config.toml
    ```

3.  **Build Dependencies:**
    Depending on environment configurations, handle the required dependency installation.
    ```bash
    cargo build
    # npm install (or appropriate frontend setup)
    ```

4.  **Run the Application:**
    Execute the main execution script, likely managed via the setup defined in `src/root_module_setup.ts` or environment configuration.

## Architecture & Modules

The repository is structured around distinct modules responsible for specific aspects of the agent workflow:

*   **State Management:** Core logic handled by state machine definitions and pipeline context modules (`src/pipeline_context.ts`, `src/state_machine.test.ts`).
*   **Agent Operations:** Services responsible for internal actions, such as updating service context, status checks, and finding input (`src/agent_status_checks.ts`, `src/find_input.ts`).
*   **Data & Routing:** Functions for managing contact details and routing rules (`src/contact_detail.tsx`, `src/contact_on_sequence_model.ts`, `src/tags_service.ts`).
*   **User Interface Components:** Frontend components for displaying state and handling input (e.g., `src/combobox_popover.tsx`, `src/log_line.vue`, `src/renderer.ts`).
*   **Utilities:** Core helpers for data manipulation and parsing (`src/string_utils.ts`, `src/cli_parser.ts`).
*   **Communication:** Real-time capabilities for inter-service communication and external notifications (`src/websocket_test.ts`, `src/notification_channels.ts`).

## Contributing

Contributions are welcome. Please refer to the development roadmap or open an issue for feature requests and bug reports.