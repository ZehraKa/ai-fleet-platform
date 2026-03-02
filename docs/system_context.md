PROJECT NAME: AI Appliance Fleet Management Platform

GOAL:
Build a distributed AI edge device management platform.

ARCHITECTURE:
Two main products:
1) Appliance Management Portal (edge device)
2) Master Management Portal (central cloud)

TECH STACK:
Backend: Python FastAPI
Frontend: React + Vite
DB: PostgreSQL
Cache/Event Bus: Redis
Inference Engine: C++ + NVIDIA DeepStream
Containerization: Docker + Docker Compose

KEY PRINCIPLES:
- Offline-first architecture
- Event-driven system
- Multi-tenant
- Fleet orchestration
- Model lifecycle management
- Training data pipeline
- Remote device configuration

SYSTEM STRUCTURE:

APPLIANCE:
- Runs locally in factories
- Must work without internet
- Contains local database and redis
- Runs DeepStream inference engine
- Syncs with master when online

MASTER:
- Cloud platform
- Manages all appliances
- Deploys models
- Sends configurations
- Aggregates reports

SOURCE OF TRUTH RULES:
- Detection data → Appliance
- Configuration data → Master

IMPORTANT DESIGN RULES:
- Services must be loosely coupled
- DeepStream must not access database directly
- Communication must be event-driven via Redis
- No synchronous control from Master to Appliance

AGENTS RESPONSIBILITIES:

Software Architect Agent:
- Generates architecture docs
- Defines API contracts
- Defines repo structure

Backend Agent:
- Builds microservices
- Creates DB schemas
- Implements API

Frontend Agent:
- Builds admin dashboards
- Implements role-based UI

QA Agent:
- Writes integration tests
- Validates workflows

Test Agent:
- Creates unit + e2e tests
- Creates test datasets
