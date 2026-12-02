# Strategy Lab
## Propuesta integral para la adquisición, extracción y refinamiento de conocimiento de una estrategia de trading

> Documento de referencia para la creación de un repositorio independiente y su posterior implementación con GitHub Copilot. Conserva la propuesta conceptual completa, incluyendo la arquitectura, los ejemplos, la organización del repositorio y el proceso de refinamiento continuo. Los diagramas de la propuesta conversacional se representan aquí mediante Mermaid, tablas y estructuras de directorios para facilitar su uso en un entorno de desarrollo.

## Introducción

Hasta ahora hemos intentado formalizar la estrategia a partir de cómo su autor la explica. La nueva propuesta consiste en invertir ese proceso: **observar cómo aplica realmente la estrategia y utilizar esas observaciones para enriquecer su definición escrita**.

Esto es cercano a lo que en ingeniería del conocimiento se denomina *elicitación de conocimiento experto* y *externalización del conocimiento tácito*. Hay decisiones que el autor sabe tomar, pero que no necesariamente sabe explicar de manera exhaustiva cuando intenta redactar un manual.

En lugar de pedirle que escriba mejor su estrategia, podemos estudiar cómo razona cuando tiene el mercado delante.

Además, separaría completamente este trabajo del harness que ya está construyendo. Son dos sistemas con objetivos distintos, aunque se retroalimenten.

## 1. Arquitectura general de los dos proyectos

```mermaid
flowchart TD
    A["Análisis real del mercado<br/>Voz, gráficos, datos y decisiones"]
    subgraph SL["PROYECTO 2 · STRATEGY LAB"]
        B["Banco de casos y evidencia"]
        C["Extracción de conocimiento mediante IA"]
        D["Comparación con la estrategia vigente"]
        E["Propuestas de refinamiento"]
        B --> C --> D --> E
    end
    F["Revisión y aprobación del autor"]
    G["Estrategia versionada"]
    H["PROYECTO 1 · Harness de análisis de mercado"]
    A --> B
    E --> F --> G --> H
```

| Dimensión | Harness actual | Nuevo proyecto |
|---|---|---|
| Objetivo | Interpretar el mercado | Comprender y documentar la estrategia |
| Entrada | Datos del mercado e indicadores | Análisis del autor, videos, audios e imágenes |
| Conocimiento | Estrategia vigente | Evidencia de cómo se aplica la estrategia |
| Salida | Análisis crítico del mercado | Propuestas de refinamiento de la estrategia |
| Autoridad | La estrategia | El autor de la estrategia |

Al segundo proyecto lo llamaría provisionalmente **Strategy Lab**. No sería simplemente un repositorio multimedia, sino un laboratorio de adquisición, extracción y refinamiento de conocimiento.

## 2. Cómo grabar los análisis

No es necesario preparar un guion ni intentar dar una clase sobre la estrategia. Eso podría introducir un sesgo: el autor terminaría explicando cómo cree que opera en lugar de mostrar cómo realmente razona.

Simplemente debe grabar su pantalla mientras analiza el mercado y pensar en voz alta.

### Ejemplo ilustrativo de una sesión de análisis

**00:00 — Diario**

> «El precio ya visitó la media de 200. Parece que le queda poco recorrido a la baja, pero todavía no veo que haya terminado el valle del histograma».

**02:15 — 4H**

> «Aquí podría darse una subida, pero no me gusta que el precio debió comenzar a subir hace varias velas y no lo hizo».

**04:30 — 1H**

> «Está demasiado arriba. Aunque 4H pudiera subir, en esta temporalidad no encuentro una entrada cómoda. Prefiero esperar».

*Referencias visuales del ejemplo: tres capturas ilustrativas de gráficos de velas en Diario, 4H y 1H, acompañadas por las medias móviles y los indicadores técnicos correspondientes. No son capturas de un caso real ni constituyen evidencia de mercado; representan el tipo de material que se asociará a cada fragmento narrado.*

En apenas cinco minutos ya tenemos bastante información sobre el razonamiento:

- Cómo se contextualiza una temporalidad desde otra.
- Qué se entiende por recorrido pendiente.
- Cómo se detecta que una hipótesis pierde vigencia.
- Cuándo la posición del precio invalida una oportunidad aparentemente buena.
- Qué condiciones hacen que el autor espere.
- Cómo pondera información contradictoria.

Y todo eso sin que tenga que sentarse a redactar un documento.

**Interesan especialmente sus dudas.** Cuando dice «no me gusta», «algo no me cuadra», «esto debería haber subido» o «aquí todavía no entro», probablemente está aplicando algún criterio que aún no hemos formalizado completamente.

## 3. ¿Video, audio o imágenes?

Utilizaría los tres formatos, pero con distinta prioridad.

| Material | Valor para el proyecto | Recomendación |
|---|---|---|
| Video de pantalla con voz | Captura el razonamiento y aquello que el autor está observando | Principal |
| Audio con capturas asociadas | Permite explicar situaciones sin grabar continuamente | Complementario |
| Imágenes anotadas | Documentan configuraciones concretas | Muy útil |
| CSV de indicadores | Permite contrastar cuantitativamente las observaciones | Fundamental |
| Texto manual | Útil para aclaraciones y correcciones posteriores | Opcional |

La combinación más potente será **video narrado + datos exportados del script de Pine correspondientes al mismo momento**.

Ya existe una ventaja importante: no necesitamos deducir de una imagen el valor aproximado de un indicador si podemos recuperar su valor exacto de los datos.

## 4. Cómo organizar el repositorio

Sí crearía un repositorio independiente, privado y versionado. Pero no almacenaría indiscriminadamente todos los videos dentro de Git.

Organizaría el proyecto aproximadamente así:

```text
strategy-lab/
├── strategy/                     # Versiones de la estrategia
│   ├── master.md
│   ├── agent_prompt.md
│   ├── glossary.md
│   └── changelog.md
├── cases/                        # Banco de análisis reales
│   ├── CASE-0001/
│   ├── CASE-0002/
│   └── CASE-0003/
├── knowledge/                    # Conocimiento extraído
│   ├── principles.json
│   ├── patterns.json
│   ├── hypotheses.json
│   └── contradictions.json
├── pipeline/                     # Procesamiento en Python
│   ├── transcribe.py
│   ├── extract_frames.py
│   ├── extract_knowledge.py
│   └── compare_strategy.py
├── prompts/                      # Instrucciones de los agentes
│   ├── extractor.md
│   ├── critic.md
│   └── editor.md
├── proposals/                    # Cambios pendientes de aprobación
└── evaluations/                  # Pruebas de consistencia y fidelidad
```

Los videos originales y audios pesados pueden estar en almacenamiento local separado, referenciados desde el repositorio mediante rutas e identificadores. Git se encargaría principalmente del código, transcripciones, conocimiento extraído, documentación y versiones de la estrategia.

Así se evita que el repositorio se vuelva inmanejable conforme se acumulen horas de grabación.

## 5. La unidad fundamental no debería ser el video, sino el caso

Esto es especialmente importante.

Un video puede contener cinco razonamientos diferentes. Y un mismo razonamiento puede extenderse durante varios días, involucrando varios videos, imágenes y conjuntos de datos.

Por eso, utilizaría el concepto de **caso de análisis**.

Por ejemplo:

```text
CASE-0007/
├── metadata.json
├── observations/
│   ├── 001/
│   │   ├── transcript.json
│   │   ├── daily.png
│   │   ├── 4h.png
│   │   ├── 1h.png
│   │   └── indicators.csv
│   └── 002/
│       ├── transcript.json
│       ├── 4h.png
│       ├── 1h.png
│       └── indicators.csv
├── outcome/
│   └── followup.md
├── extracted_knowledge.json
├── critical_review.md
└── proposed_changes.md
```

Imagina que hoy el autor observa una posible corrección, pero decide esperar porque 4H no está listo. Mañana vuelve a analizar el mercado y explica qué cambió. Ambas observaciones pertenecen al mismo caso.

Esto nos permite estudiar algo que una imagen aislada no proporciona: **la evolución del razonamiento conforme evoluciona el mercado**.

Además, separaría las observaciones originales de los resultados posteriores. No queremos que una IA evalúe el razonamiento inicial sabiendo de antemano qué hizo después el precio.

## 6. Cómo utilizar la IA para extraer conocimiento

No utilizaría un único prompt que diga «mira este video y mejora mi estrategia».

Construiría un pequeño pipeline especializado, parecido al harness que ya existe.

```mermaid
flowchart TD
    A["01 · Procesamiento multimedia"]
    B["02 · Extractor de conocimiento"]
    C["03 · Analista crítico"]
    D["04 · Editor de estrategia"]
    E["05 · Validación humana"]
    F["06 · Evaluación y versionado"]
    A --> B --> C --> D --> E --> F
```

| Etapa | Función |
|---|---|
| 01 · Procesamiento multimedia | Transcripción con timestamps, extracción de imágenes y asociación con los datos de mercado. |
| 02 · Extractor de conocimiento | Identifica observaciones, hipótesis, decisiones, condiciones y razonamientos. |
| 03 · Analista crítico | Compara lo extraído contra la estrategia actual. Busca omisiones, contradicciones y matices. |
| 04 · Editor de estrategia | Propone modificaciones concretas, justificadas y vinculadas a los casos originales. |
| 05 · Validación humana | El autor acepta, rechaza o corrige las propuestas. |
| 06 · Evaluación y versionado | Comprueba la consistencia con casos anteriores y publica una nueva versión aprobada. |

No necesariamente tienen que ser seis modelos distintos. Pueden ser llamadas al mismo modelo con diferentes instrucciones, herramientas y formatos de salida.

La separación es funcional: quien extrae el conocimiento no debería tener libertad ilimitada para modificar la estrategia.

## 7. Qué conocimiento debería extraer la IA

Supongamos que durante una grabación el autor dice:

> En 4H debería haber subido, pero no lo hizo. Además, en 1H no me dio una entrada cómoda. En Diario todavía existe la posibilidad de un rebote, pero mejor sigo fuera.

El extractor podría producir algo parecido a esto:

```json
{
  "case_id": "CASE-0007",
  "timestamp": "00:04:32",
  "observations": {
    "D": "Hipótesis de rebote todavía vigente",
    "4H": "Ausencia de respuesta esperada",
    "1H": "Configuración operativa incómoda"
  },
  "reasoning": {
    "structural_context": "Posible rebote",
    "temporal_validation": "Deterioro en 4H",
    "mtf_compatibility": "Insuficiente",
    "decision": "Esperar"
  },
  "candidate_principle": {
    "description": "Una hipótesis diaria vigente no es suficiente para justificar una entrada cuando las escalas operativas no ofrecen una configuración adecuada.",
    "status": "pending_review"
  }
}
```

Después, el analista crítico buscaría si esto ya existe en la estrategia.

Si ya existe, posiblemente sea evidencia adicional. Si existe parcialmente, puede proponer un matiz. Si no existe, puede ser conocimiento nuevo. Si contradice algo que habíamos escrito, debe señalarlo.

Eso es muy diferente de reescribir el documento completo después de cada video.

## 8. Cómo debería enriquecerse la estrategia

Establecería seis categorías de hallazgos.

| Categoría | Significado |
|---|---|
| Confirmación | El caso respalda un principio ya documentado. |
| Refinamiento | El principio existe, pero necesita mayor precisión. |
| Nuevo conocimiento | Aparece un criterio que todavía no está escrito. |
| Excepción | Existe una circunstancia en la que un principio no se aplica normalmente. |
| Contradicción | El comportamiento del autor no coincide con lo que dice el documento. |
| Hipótesis cuantitativa | Aparece una observación que podemos investigar con Python. |

La última categoría conecta directamente con el trabajo estadístico que se quiere realizar.

Por ejemplo, el autor puede decir repetidamente que no le gusta una entrada porque el precio está demasiado arriba en 1H.

La IA puede registrar esa observación y proponer investigar:

$$
d_{55}(t)=\frac{P(t)-EMA_{55}(t)}{ATR(t)}
$$

Podemos estudiar la distribución de esa distancia en los momentos en que considera cómoda o incómoda una configuración, condicionada al estado de 4H y Diario.

Tal vez descubramos que ese criterio depende de la distancia a EMA55. O quizá dependa más de la fase del SMIH, de la velocidad del movimiento o de una combinación de factores.

**No imponemos una regla matemática a la estrategia. Intentamos descubrir qué relaciones matemáticas describen el criterio que el autor ya utiliza.**

## 9. La IA debe aprender también de las contradicciones

Este podría ser uno de los aspectos más valiosos del proyecto.

Imagina que encontramos estos cuatro casos:

### Ejemplo hipotético

| Caso | Configuración | Decisión observada |
|---|---|---|
| 001 | Divergencia alcista en 1H | Esperar |
| 002 | Divergencia alcista en 1H | Operar |
| 003 | Divergencia alcista en 1H | Esperar |
| 004 | Divergencia alcista en 1H | Operar |

La pregunta interesante no es si funciona la divergencia. Es **qué vio el autor en los casos 002 y 004 que no vio en los otros dos**.

Puede ser que 4H estuviera listo, que el recorrido fuera suficiente, que el tiempo favoreciera la hipótesis o que hubiera una confluencia de medias.

La IA debería encontrar esos contrastes y devolverle preguntas muy específicas. De esa manera, también le ayudaría a descubrir aspectos de su propio razonamiento que todavía no ha explicitado.

## 10. Separar conocimiento experto de evidencia estadística

Esto es fundamental para conservar el rigor del proyecto.

| | Conocimiento experto | Evidencia estadística |
|---|---|---|
| Contenido | Lo que el autor observa, interpreta y utiliza en su operativa. | Lo que puede medirse, contrastarse y validarse sobre datos históricos. |
| Fuente | Sus análisis y explicaciones. | Python, indicadores y experimentos. |

Que el autor repita un criterio en veinte videos demuestra que forma parte de su metodología. No demuestra necesariamente que sea estadísticamente efectivo.

Son dos preguntas diferentes:

- ¿La IA comprende y representa fielmente la estrategia?
- ¿Los principios de la estrategia poseen capacidad predictiva o valor operativo medible?

El banco de casos ayudará a responder la primera. El motor de investigación estadística ayudará a responder la segunda.

## 11. El proceso de refinamiento continuo

Me imagino el proyecto evolucionando de esta manera:

```mermaid
flowchart TD
    A["1 · Estrategia v1.0"]
    B["2 · Primer banco de casos"]
    C["3 · Extracción y comparación"]
    D["4 · Propuestas de modificación"]
    E["5 · Estrategia v1.1 aprobada"]
    F["6 · Evaluación"]
    A --> B --> C --> D --> E --> F
```

1. **Estrategia v1.0.** La versión que ya hemos redactado.
2. **Primer banco de casos.** Grabaciones de análisis reales, incluyendo situaciones donde el autor decide no operar.
3. **Extracción y comparación.** Identificación de conocimiento no documentado, matices y contradicciones.
4. **Propuestas de modificación.** Cada cambio asociado a evidencia concreta y revisado por el autor.
5. **Estrategia v1.1.** Nueva versión aprobada, utilizada por el harness.
6. **Evaluación.** Comparar cómo interpretan el mismo conjunto de casos las versiones v1.0 y v1.1.

El harness de producción no debería aprender automáticamente de cada grabación ni modificar su propio prompt. Consumiría exclusivamente versiones de la estrategia que el autor haya aprobado.

Incluso podríamos conservar permanentemente un conjunto de casos de evaluación para comprobar que una modificación mejora algún aspecto de la interpretación sin deteriorar otros.

## 12. Por dónde empezar

No comenzaría programando todo el pipeline. Primero realizaría un pequeño experimento para comprobar que podemos extraer conocimiento suficientemente valioso.

Grabaría entre cinco y diez análisis naturales, de unos 5 a 15 minutos cada uno. Procuraría que hubiera situaciones de continuidad, corrección, duda, agotamiento y espera, además de algún análisis cuya hipótesis posteriormente resulte incorrecta.

Para esta primera prueba bastaría con guardar la grabación, su transcripción, las capturas relevantes y, cuando sea posible, los CSV del exportador de Pine. Podemos trabajar inicialmente con transcripciones e imágenes sin depender de que un modelo sea capaz de procesar directamente videos largos.

Con ese material haríamos manualmente el primer ejercicio de extracción, comparación y refinamiento. Una vez que sepamos qué resultados queremos obtener, tendría sentido automatizarlo en Python.

## Valoración del proyecto

En realidad, se están construyendo tres componentes complementarios:

| Componente | Pregunta que resuelve |
|---|---|
| Strategy Lab | ¿Cómo interpreto el mercado realmente? |
| Research Engine | ¿Qué fundamento estadístico tienen mis observaciones? |
| Analyst Harness | ¿Cómo se interpreta el mercado actual utilizando mi conocimiento? |

Lo que más interesa del nuevo proyecto es que **la estrategia escrita deja de ser un documento estático y pasa a ser una base de conocimiento versionada, sustentada en casos reales, contrastable y susceptible de refinamiento**.

Y el autor no necesita convertirse en escritor para enriquecerla. Puede seguir haciendo lo que normalmente hace: mirar el mercado, cambiar de temporalidad, observar, dudar, razonar y explicar en voz alta.

El sistema se encargaría de transformar ese razonamiento en conocimiento organizado, mientras el autor conserva la autoridad sobre lo que constituye su estrategia.

---

## Anexo. Alcance propuesto para la inicialización del repositorio con Copilot

Esta sección recoge la propuesta de implementación inicial que acompañaba al diseño conceptual. Es un alcance de trabajo, no una afirmación de que estos componentes ya existen.

> Crear un repositorio inicial llamado `strategy-lab`, independiente del harness de trading. Incluir README en español, estructura de carpetas, plantillas Markdown y JSON para casos multimodales y observaciones sucesivas, separación de resultados posteriores, esquema de conocimiento extraído con trazabilidad, prompts completos para los agentes extractor, crítico y editor, protocolo de aprobación humana y versionado, y un ejemplo ficticio claramente identificado basado en la estrategia EMA10/55/200, SMIH, RSI, tiempo y relación D/4H/1H. No modificar la estrategia ni inventar resultados estadísticos. Mantener archivos multimedia pesados fuera de Git. Comprobar la coherencia de los esquemas.

El presente documento debe servir como referencia conceptual para esa implementación. La estrategia vigente, el glosario, los prompts definitivos y los datos reales deberán proceder de las versiones y fuentes que el autor decida incorporar; no deben reconstruirse por suposición ni sustituirse por reglas mecánicas generadas por la IA.
