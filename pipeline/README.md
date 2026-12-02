# Pipeline futuro

La automatización se implementará después de validar manualmente el flujo con casos reales. Este directorio describe el alcance, no contiene procesamiento ejecutable.

Componentes candidatos:

1. Transcripción con timestamps y procedencia registrada.
2. Extracción de fotogramas vinculados a segmentos de voz.
3. Asociación de exportaciones de indicadores con observación, temporalidad y periodo.
4. Extracción estructurada conforme a los esquemas JSON.
5. Comparación crítica con una versión aprobada de estrategia.
6. Generación de propuestas pendientes de aprobación.

El pipeline no debe modificar automáticamente `strategy/`, publicar una versión ni ocultar errores de transcripción, asociación o validación.
