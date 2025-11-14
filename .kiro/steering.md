Steering rules for SpectralStack template generation:

- Backend: NestJS (TypeScript). Modules must live under src/modules.
- Names: controllers -> <module>.controller.ts, services -> <module>.service.ts
- Tests: Each backend module must include at least one e2e test.
- Frontend: React (Vite) with NoteForm and NoteList components. Must include dark-mode wrapper class.
- Outputs: Provide Dockerfile per app and a docker-compose example.
- Audit: After generation, produce ./.kiro/audit/<id>.json mapping spec -> files.
