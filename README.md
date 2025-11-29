# ASISTE GLPI Docker Deployment

Docker configuration for deploying GLPI on AWS EC2.

## Quick Start

1. Clone this repository
2. Copy `.env.example` to `.env` and update with your values
3. Run `docker-compose up -d`
4. Access GLPI at `http://localhost`

## Files

- `Dockerfile` - GLPI image configuration
- `docker-compose.yml` - Container orchestration
- `.env.example` - Environment variables template

## Requirements

- Docker
- Docker Compose
- AWS EC2 instance (optional)
