# ServiR-Migrantes

**Plataforma digital colaborativa para facilitar el acceso a servicios, información legal y oportunidades a personas migrantes.**

---

linea de prueba Antonio

## Descripción Técnica
PWA (Next.js) + Backend (FastAPI), IA RAG con Neo4j y VectorDB, pasarela de pagos sandbox y gamificación para incentivar onboarding. Proyecto orientado a despliegue piloto (R2) y escalado.

---

## Estructura del repositorio
- `/backend` — FastAPI, modelos, servicios, tests
- `/frontend` — Next.js PWA, UI, componentes
- `/infra` — docker-compose, scripts de despliegue local
- `/docs` — especificaciones (DPIA, GDD, Ontología, Roadmap)
- `/.github` — workflows, plantillas de issues/pr

---

## Quickstart (local)
Requisitos: Docker, docker compose, Python 3.11, Node 18, gh CLI (recomendado).

1. Clona:
   ```bash
   git clone git@github.com:TU_USUARIO/ServiR-Migrantes.git
   cd ServiR-Migrantes

