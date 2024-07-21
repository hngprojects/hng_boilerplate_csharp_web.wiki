## Project Infrastructure

### 1. Overview

This document outlines the infrastructure setup for the project, as depicted in the diagram. The process involves code development, continuous integration, and continuous deployment, culminating in the deployment of the application to a server accessible via `api.endpoint.com`.

### 2. Workflow Diagram
![c#-infra-diagram](https://github.com/user-attachments/assets/89e44ddc-10ca-4d8d-8d15-3d34db47ed34)

### 3. Workflow Steps

3.1 **Forking and Cloning the Repository**
    - **Developer** forks the main project repository to create a personal copy (`Dev's Fork`).
    - The fork is then cloned to the local development environment (`Remote`).

3.2 **Development and Push**
    - The developer makes changes in the local environment and pushes the updates to the forked repository on GitHub.

3.3 **Creating a Pull Request**
    - A **Pull Request** is created from the forked repository (`Remote`) to the upstream development branch (`Upstream Dev`).

3.4 **Continuous Integration (CI) with GitHub Actions**
    - **GitHub Actions** are triggered by the pull request.
    - The workflow includes:
        - **Build & Test**: The code is built and tested automatically.
        - If the checks pass, the pull request can be merged into the upstream development branch (`Upstream Dev`).

3.5 **Merging to Main and Deployment**
    - Once validated, changes from the development branch are merged into the upstream main branch (`Upstream Main`).
    - **GitHub Actions** then trigger the **Deploy** action, which includes:
        - **SSH** into the deployment server.
        - Executing a **Deploy Script** to update the server with the latest code.
        - The updated application is now live and accessible via `api.endpoint.com`.

3.6 **Proxy Management**
    - The server interacts with a **Proxy** to route traffic to the appropriate endpoints.

### 4. Key Components

- **GitHub Actions**
  - Automates the build, test, and deployment processes.
- **SSH**
  - Secure method to execute the deployment script on the server.
- **Deploy Script**
  - Script responsible for deploying the application to the server.
- **Proxy**
  - Manages and routes incoming traffic to the correct application endpoint within the server.

### 5. Benefits
This setup ensures a streamlined workflow from development to deployment, leveraging continuous integration and continuous deployment practices to maintain code quality and reliability. The automated processes minimize the risk of human error and enhance the efficiency of the development lifecycle.