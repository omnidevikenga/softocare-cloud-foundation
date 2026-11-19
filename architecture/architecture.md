# Initial Architecture

## Design principle

Start with the simplest architecture that supports secure development and can scale later.

## Initial logical components

1. Web frontend
2. Backend API
3. PostgreSQL database
4. Object storage for audio and documents
5. Authentication and role-based access
6. AI processing service
7. Monitoring and audit logging
8. Backups and recovery

## Proposed deployment direction

- Frontend: existing web hosting initially
- Backend: containerised service
- Database: managed PostgreSQL
- Files and audio: object storage
- Asynchronous AI work: queue-based processing
- Infrastructure: infrastructure as code
- Region: eu-west-2 initially

## Deliberately postponed

- Kubernetes
- Multi-region deployment
- Self-hosted GPU inference
- Real care data
- Production customer onboarding
