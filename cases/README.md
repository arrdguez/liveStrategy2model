# Casos

Un caso agrupa una situación de análisis que puede incluir varias observaciones a lo largo del tiempo. La unidad de evidencia es cada observación, no el archivo de video.

## Crear un caso

1. Copia `cases/TEMPLATE/` a `cases/CASE-XXXX/` y asigna un identificador único.
2. Completa `metadata.json`, incluidas la versión de estrategia conocida por el autor y la procedencia de los medios.
3. Añade una carpeta numerada por cada observación. Conserva transcripciones y datos como evidencia con referencias temporales.
4. No sobrescribas observaciones previas al incorporar información nueva.
5. Registra resultados posteriores exclusivamente en `outcome/followup.md`.
6. Valida los JSON con los esquemas de `knowledge/schemas/` antes de incorporarlos.

Los valores `null` indican que el dato no está disponible; no los reemplaces con valores inferidos. Para archivos multimedia externos, usa identificadores o rutas relativas documentadas, sin incluir archivos pesados en Git.
