# Theia IDE via Docker

This repository provides a simple `docker-compose.yml` file to run an instance of the [Eclipse Theia IDE](https://theia-ide.org/) in a Docker container.

## Prerequisites

Before you begin, ensure you have the following installed on your system:
- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/KevinCamacena/TheiaIDE.git
    cd TheiaIDE
    ```

2.  **Start the Theia IDE container:**
    Run the following command from the root of the project directory:
    ```bash
    docker-compose up -d
    ```
    This will pull the Theia IDE image and start the container in detached mode.

3.  **Access the IDE:**
    Open your web browser and navigate to [http://localhost:3000](http://localhost:3000). You should see the Theia IDE interface.

## File Access

The `docker-compose.yml` is configured to mount the current directory (where the `docker-compose.yml` file is located) into the `/home/project` directory inside the container. This means any files you create or modify in your local project folder will be reflected inside the Theia IDE, and vice-versa.

## Stopping the IDE

To stop the container, run the following command in the same directory:
```bash
docker-compose down
```
This will stop and remove the container defined in the `docker-compose.yml` file.

## The `docker-compose.yml` file

Here is a brief explanation of the service configuration:

-   `image: ghcr.io/eclipse-theia/theia-ide/theia-ide:1.66.200`: Specifies the official Theia IDE Docker image to use.
-   `ports: - "3000:3000"`: Maps port 3000 on your local machine to port 3000 inside the container.
-   `working_dir: /home/project`: Sets the default workspace directory inside the container.
-   `volumes: - .:/home/project`: Mounts the current local directory to the workspace inside the container.
-   `container_name: eclipse-theia-ide`: Assigns a memorable name to the container.
-   `restart: unless-stopped`: Ensures the container restarts automatically unless you manually stop it.
