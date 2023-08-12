# AgentFlow

A framework for managing stateful agent sessions, providing real-time communication, visual layout control, and vector data indexing capabilities.

AgentFlow is a comprehensive framework designed to manage complex, stateful agent sessions. It provides the necessary infrastructure for real-time communication, granular visual layout control, and powerful vector data indexing, allowing developers to build sophisticated agent-based applications.

## Features

*   **Stateful Session Management:** Robust system for managing the state and lifecycle of agent sessions using core store and layout specification components.
*   **Real-Time Communication:** Built-in networking capabilities (WebSockets) for real-time data exchange between agents and the host.
*   **Visual Layout Control:** Tools for managing and manipulating the visual layout of the agent interface, including canvas repositioning tools.
*   **Vector Data Indexing:** Integration with vector indexing APIs for efficient storage and retrieval of agent data.
*   **Agent Status Monitoring:** Mechanisms for tracking and checking the status of various agent components.
*   **User Interface Components:** Frontend utilities for signing up, displaying status, and interacting with browser controls.

## Setup

AgentFlow is built on a modern stack, leveraging TypeScript for core logic and potentially Terraform for infrastructure management.

### Prerequisites

*   Node.js (LTS version recommended)
*   npm or yarn
*   Terraform (for infrastructure setup, if applicable)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/joshyzhangy198/AgentFlow.git
    cd AgentFlow
    ```

2.  Install dependencies:
    ```bash
    npm install
    ```

3.  (If applicable) Configure infrastructure using the provided `.tf` files:
    ```bash
    # Example Terraform setup command
    terraform init
    terraform apply
    ```

## Project Structure Overview

The repository is structured to separate core logic, state management, UI components, network communication, and testing utilities.

*   **`src/core/`**: Contains the fundamental state management, layout specifications, agent status checks, and worker parsing logic.
*   **`src/ui/`**: Houses the user interface components, including canvas tools, signup forms, and browser controls.
*   **`src/api/`**: Defines the interface for interacting with vector data indexing services.
*   **`src/network/`**: Manages the real-time communication hub (WebSockets).
*   **`src/utils/`**: Provides utility functions for data handling, storage, and input finding.
*   **`tests/`**: Includes comprehensive test suites ensuring the integrity and correctness of agent state propagation and system behavior.
*   **`infrastructure.tf` / `main.tf`**: Defines the underlying infrastructure setup.