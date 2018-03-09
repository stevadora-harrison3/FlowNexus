# FlowNexus 🌊

A versatile agent interface for coordinating communication streams, telemetry, and workflow states across various application flows. FlowNexus serves as a sophisticated coordination layer, unifying communication pipelines, managing agent status, calculating workflow telemetry, and providing intuitive command execution across diverse operational segments.

## ✨ Features

*   **Agent Coordination:** Interface for coordinating communication streams and managing the real-time states of various workflow agents.
*   **Communication Automation:** Modules for managing and automating external communication streams, including WhatsApp and Zalo.
*   **Workflow Telemetry:** Systems for tracking and reporting metrics and states throughout multi-step application flows, supported by detailed result metadata.
*   **Command & Input Processing:** Specialized components for handling complex inputs, finding executable commands, and managing cached data.
*   **Code & UI Interaction:** Components supporting detailed UI elements like portfolio cards, hover cards, and chat interfaces for agent interaction.
*   **Flexible Data Access:** Tools for managing various data types, including path views, variable bindings, and argument serialization (JSON).
*   **GraphQL Integration:** Supports structured communication through GraphQL resolvers.

## 🚀 Getting Started

FlowNexus is built to integrate diverse data streams and execution agents.

### Prerequisites

*   Node.js (or suitable runtime for Next.js/TS implementation)
*   A build environment suitable for TS/TSX and Rust code compilation (indicated by `Cargo.toml` usage, suggesting mixed language architecture).
*   Access to a data store (configured via `supabase_config.toml`).

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/stevadora-harrison3/FlowNexus.git
    cd FlowNexus
    ```

2.  Install dependencies. (The dependencies defined in `pyproject.toml`, `Cargo.toml`, and relevant setup files should guide external package installation.)
    ```bash
    # Installation instructions typically vary based on environment setup (Node/Cargo)
    # Consult pyproject.toml and Cargo.toml for precise environment configuration.
    ```

3.  Configure environment variables by reviewing `supabase_config.toml` and setting up agent communication credentials.

### Running the Application

To run the main agent interface and telemetry collection system, execute the build scripts defined in the project setup (`src/static_setup.ts`).

```bash
# Example command based on project setup (exact command depends on package execution system)
npm run develop
```

## ⚙️ Architecture & Core Modules

FlowNexus is structured to separate concerns, allowing complex orchestration through specialized units:

*   **Agent Core:** Modules dedicated to status checks and workflow collection (`agent_status_checks.ts`, `context_runnable_collector.ts`).
*   **Communication & Automation:** Direct integrations for external messaging platforms (`whatsapp_automation_manage.tsx`, `zalo_manage.tsx`).
*   **Data Handling:** Utilities for caching, result metadata storage, and JSON/argument processing.
*   **Frontend/UI Layer:** Interactive components for user engagement, such as contextual command handling (`command_finder.ts`, `copy_lines_command.ts`) and visual displays (`portfolio_card.tsx`, `hover_card.tsx`).
*   **Backend Logic:** Definitions for schema and resolved APIs (GraphQL context management via `graphql_resolvers.ts`).

## 🤝 Contributing

Contributions are welcome to enhance FlowNexus by adding new communication handlers, improving workflow telemetry logging, or expanding the visual UI interface. Please refer to the relevant architecture in the `src/` directory to understand how existing modules connect.