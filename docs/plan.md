# Plan (4–5 semanas, desde el 4 de enero de 2027)

Cada semana termina con: algo que funciona, una demo corta (2–3 min) y su caso de negocio
(qué problema resuelve, cuánto tiempo o dinero ahorra, cómo se mide).

## Semana 1 · API y agente con herramientas
- Proyecto bien estructurado: entorno, dependencias, `app/`, `tests/`.
- FastAPI: `/health` y `/chat`, modelos con Pydantic, manejo de errores.
- Datos ficticios: reservas, traslados, hoteles (JSON o SQLite).
- Agente con tool calling: `buscar_reserva`, `consultar_hora_recogida`, `politica_cancelacion`.
- Tests con pytest: herramientas y endpoint (con el LLM simulado).
- Conceptos de entrevista: async, tipado, validación, qué es tool calling y cómo se ejecuta el bucle.

## Semana 2 · RAG y orquestación
- Documentación ficticia (políticas, FAQ): chunking, embeddings locales, base vectorial, respuestas con cita.
- LangGraph: enrutar entre reserva, política o paso a humano.
- Conceptos: tamaño de chunk, top-k, re-ranking, alucinaciones, cuándo RAG y cuándo herramienta.
- Nota: el 15–16 de enero hay viaje, esos días la sesión es libre.

## Semana 3 · Evaluación, Docker, CI y despliegue
- Set de 30–50 preguntas con respuesta esperada. Métricas: herramienta correcta, respuesta con cita,
  latencia y coste por consulta.
- Dockerfile, GitHub Actions (lint + tests) y despliegue en Cloud Run o Railway.
- Conceptos: evals, LLM-as-judge, prompt injection, variables de entorno, CI/CD.

## Semana 4 · Entrevista
- README final con diagrama de arquitectura y decisiones.
- Demo grabada de 3 minutos.
- Entrevistas simuladas: teoría, diseño de sistemas (diseña un agente de soporte), live coding y mis
  historias STAR (bot de WhatsApp, MCP sobre Odoo, este proyecto).
- El repositorio entra en el CV desde la semana 2.
