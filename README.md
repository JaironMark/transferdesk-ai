# TransferDesk AI

Agente de atención para una empresa ficticia de traslados y hoteles. Responde consultas de reservas,
horas de recogida y políticas con un LLM que usa herramientas (tool calling) y RAG sobre documentación interna.

Proyecto de aprendizaje y portfolio. **Todos los datos son inventados.**

## Stack
- Python, FastAPI, Pydantic, pytest
- LLM: Claude Haiku (API de Anthropic) con tool calling
- RAG: embeddings locales (sentence-transformers) + base vectorial local
- Orquestación: LangGraph
- Despliegue: Docker + GitHub Actions + Cloud Run o Railway

## Estado
Ver [docs/plan.md](docs/plan.md) y [progreso.md](progreso.md).
