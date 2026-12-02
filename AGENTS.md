# Instrucciones del proyecto

## Propósito

Este repositorio es Strategy Lab: un laboratorio separado del harness de análisis de mercado. Su función es organizar casos de análisis del autor, extraer conocimiento trazable y preparar propuestas de refinamiento.

## Límites obligatorios

- No inventes, completes ni cambies reglas de la estrategia vigente. Usa únicamente fuentes aprobadas por el autor.
- No conviertas una observación en una regla automática, señal de compra/venta o recomendación operativa.
- No presentes una inferencia de IA como una afirmación del autor. Separa citas, observaciones, inferencias e hipótesis.
- No afirmes significancia, rentabilidad, capacidad predictiva ni resultados estadísticos sin un experimento reproducible y evidencia asociada.
- Toda afirmación extraída debe enlazar a un caso y, cuando sea posible, a una observación y timestamp concretos. Si falta evidencia, decláralo.
- Conserva por separado la evidencia disponible al tomar una decisión y el resultado posterior del mercado. No uses resultados posteriores para reconstruir retrospectivamente la decisión inicial.
- Ningún cambio a `strategy/` se considera aprobado sin aprobación explícita del autor registrada en una propuesta.
- Marca de forma inequívoca todo material sintético como ficticio; nunca lo mezcles con casos reales.
- Mantén videos, audios y otros medios pesados fuera de Git. No añadas secretos, credenciales ni datos privados.

## Flujo de trabajo

1. Registrar el caso y cada observación sin alterar la evidencia original.
2. Extraer afirmaciones estructuradas usando `knowledge/schemas/`.
3. Compararlas con la versión identificada de la estrategia.
4. Crear una propuesta con evidencia, incertidumbres, impacto y decisión humana pendiente.
5. Aplicar solo cambios aprobados, actualizar `strategy/changelog.md` y etiquetar una versión cuando corresponda.
6. Evaluar la nueva versión con casos previamente reservados, evitando filtraciones de sus resultados.

## Convenciones

- Escribe documentación en español.
- Usa identificadores estables como `CASE-0001`, `OBS-001` y `PROP-0001`.
- Los timestamps de medios deben estar en formato `HH:MM:SS` y con zona horaria cuando representen una hora de mercado.
- Conserva el material original y registra procedencia, versión de estrategia y herramientas usadas para generar transcripciones o extracciones.
- Los ejemplos de `examples/` son didácticos y no describen reglas reales ni resultados de mercado.
