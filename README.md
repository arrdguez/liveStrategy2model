# Strategy Lab

Laboratorio independiente para adquirir, organizar y refinar el conocimiento de una estrategia de trading a partir de análisis reales del autor. El proyecto conserva la evidencia, registra lo que la IA infiere y propone cambios revisables; **no modifica por sí solo la estrategia ni sustituye al autor**.

## Objetivos

- Documentar decisiones, dudas y razonamientos observados en análisis reales.
- Asociar transcripciones y capturas con observaciones sucesivas y datos de indicadores.
- Extraer conocimiento con referencias a su evidencia de origen.
- Detectar confirmaciones, refinamientos, conocimiento nuevo, excepciones, contradicciones e hipótesis cuantitativas.
- Someter las propuestas a revisión y aprobación humana antes de versionar la estrategia.

El conocimiento experto y la evidencia estadística son cosas distintas. Que un criterio aparezca en varios casos no demuestra que tenga valor predictivo. Las hipótesis cuantitativas requieren investigación independiente y resultados reproducibles.

## Empezar

1. Revisa [`AGENTS.md`](AGENTS.md) y el estado de [`strategy/master.md`](strategy/master.md). La estrategia vigente no se incluye aquí todavía: debe incorporarse desde una fuente aprobada por su autor.
2. Copia [`cases/TEMPLATE/`](cases/TEMPLATE/) a un nuevo directorio `cases/CASE-0001/` y completa sus metadatos y observaciones.
3. Guarda los archivos multimedia pesados fuera de Git. Registra en el caso sus rutas locales o identificadores; no añadas material privado o sensible sin autorización.
4. Mantén cualquier resultado posterior en `outcome/`, separado de la evidencia inicial.
5. Usa los prompts de `prompts/` para generar borradores. Revisa sus afirmaciones contra las fuentes antes de aceptar una propuesta.
6. Documenta cada decisión en `proposals/` y actualiza la estrategia únicamente después de la aprobación explícita del autor.

Consulta [`cases/README.md`](cases/README.md), [`proposals/README.md`](proposals/README.md) y [`evaluations/README.md`](evaluations/README.md) para el flujo de trabajo.

## Estructura

```text
strategy-lab/
├── AGENTS.md
├── strategy/                 # Fuentes aprobadas y versiones de la estrategia
├── cases/                    # Casos reales y plantilla reutilizable
├── examples/                 # Ejemplo didáctico ficticio, no evidencia
├── knowledge/                # Conocimiento extraído y esquemas JSON
├── prompts/                  # Extractor, crítico y editor
├── proposals/                # Cambios pendientes y registro de aprobación
├── evaluations/              # Protocolo y casos de evaluación
└── pipeline/                 # Alcance del procesamiento futuro
```

Los archivos de este repositorio son plantillas y protocolos iniciales. No contienen casos reales, estrategia operativa aprobada ni resultados estadísticos.
