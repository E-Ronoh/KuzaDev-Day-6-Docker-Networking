# KuzaDev Day 6 – Docker Networking

## Project Overview

This project explores Docker networking and how containers communicate with one another using IP addresses, container names, and Docker's internal DNS.

The practical exercises demonstrate default bridge networks, custom bridge networks, network isolation, and Docker Compose networking.

## Technologies Used
- Docker
- Docker Engine
- Docker Compose
- Alpine Linux
- Ubuntu (WSL 2)

## Topics Covered
- Docker default network types: bridge, host, and none.
- Default bridge and custom bridge networks.
- Container-to-container communication.
- Docker internal DNS and name resolution.
- Network inspection and IP addressing.
- Connecting containers to multiple networks.
- Network isolation.
- Docker Compose service discovery.

## Project Structure

```text
KuzaDev-Day-6-Docker-Networking/
├── README.md
├── .gitignore
├── research/
│   └── Day6-Research.html
└── screenshots/
```

## Practical Commands

List Docker networks:

```bash
docker network ls
```

Create a custom bridge network:

```bash
docker network create --driver bridge my-custom-network
```

Inspect a network:

```bash
docker network inspect my-custom-network
```

Test communication between containers:

```bash
docker exec container2 ping -c 3 container1
```

## Key Learning Outcomes

- Understanding Docker network types.
- Connecting containers through custom networks.
- Communicating using IP addresses and container names.
- Understanding Docker's internal DNS.
- Applying network isolation.
- Understanding networking in Docker Compose.

## Screenshots

Practical screenshots demonstrating the networking exercises are available in the [screenshots folder](screenshots/).

## Author

**Edith Ronoh**

[GitHub Profile](https://github.com/E-Ronoh)
