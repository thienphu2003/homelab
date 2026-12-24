# Homelab

Personal Homelab infrastructure built with Docker and Docker Compose.

## Project Structure

- compose/: Docker Compose definitions for services
- configs/: Application configuration files
- data/: Runtime application data (not tracked by Git)
- backups/: Backup files (not tracked by Git)
- scripts/: Deployment, maintenance and backup scripts
- docs/: Architecture and setup documentation
- terraform/aws/: AWS infrastructure as code

## Infrastructure

- Cloud provider: AWS
- Region: ap-southeast-1
- Operating system: Ubuntu Server 24.04
- Container runtime: Docker
- Container orchestration: Docker Compose

## Services

Planned services:

- Portainer
- Homepage
- Uptime Kuma

## Security

- Do not commit secrets, credentials or private keys.
- Keep environment-specific values in local environment files.
- Runtime data and backups are excluded from Git.
