# Guía de la capa de calidad (Agente juez)

Un agente **juez** verifica que lo producido en cada etapa sea correcto antes de pasar a la siguiente. El juez evalúa **respuestas y artefactos**, no el código.

## 1. Alcance

- **Etapas:** Planificación, Diseño, Pruebas. (Desarrollo y Despliegue quedan fuera.)
- **Se evalúa:** historias de usuario, épicas, criterios de aceptación, arquitectura, contratos, casos de prueba, etc.
- **No se evalúa:** código de backend o frontend ni los scripts que lo generaron.
- **Human in the loop:** el juez emite un veredicto; un **humano decide** si el artefacto pasa a la siguiente etapa.

## 2. Estructura

```
docs/
├── prompts_calidad/
│   ├── guia_calidad.md             ← Esta guía
│   └── prompt_calidad.md
└── calidad/
    ├── AGENTE_CALIDAD.md           ← Comportamiento del juez (editable)
    ├── expertos/
    │   ├── planificacion/
    │   │   └── experto.md          ← Criterios expertos para la etapa
    │   ├── diseno/
    │   │   └── experto.md
    │   └── pruebas/
    │       └── experto.md
    ├── rubricas/
    │   ├── planificacion/
    │   │   ├── requisitos.md
    │   │   ├── historias_usuario.md
    │   │   └── gantt.md
    │   ├── diseno/
    │   │   ├── arquitectura.md
    │   │   ├── contratos.md
    │   │   ├── modelos.md
    │   │   └── decisiones.md
    │   └── pruebas/
    │       ├── casos_prueba.md
    │       └── cobertura.md
    └── auditorias/
        ├── planificacion/<tipo_artefacto>/
        ├── diseno/<tipo_artefacto>/
        └── pruebas/<tipo_artefacto>/
```

- Cada carpeta de expertos corresponde a una etapa y contiene su guía principal `experto.md`. Se pueden añadir otros documentos de referencia dentro de esa carpeta sin cambiar la estructura de las demás etapas.
- Cada carpeta de rúbricas corresponde a una etapa y separa los criterios por tipo de artefacto. Los nombres del árbol son el catálogo inicial; se pueden agregar rúbricas cuando el proceso produzca otros tipos de artefactos.
- `planificacion_judge_rubric.md` en `docs/rubricas/` es la base de `calidad/rubricas/planificacion/requisitos.md`. Conserva sus criterios e IDs estables (`PLA-01`, `PLA-02`, etc.); las rúbricas de historias de usuario y Gantt usan IDs de Planificación con prefijo de tipo para evitar colisiones.
- Cada rúbrica evalúa un tipo de artefacto específico. Si una entrega contiene más de un tipo, el juez aplica cada rúbrica pertinente por separado y no mezcla sus puntajes.
- `calidad/auditorias/<fase>/<tipo_artefacto>/` contiene los logs solicitados. Las carpetas se crean al guardar el primer log de esa combinación; no se generan archivos placeholder ni logs automáticos.

## 3. Criterios por etapa

- **Planificación:** usa rúbricas separadas para requisitos, historias de usuario y diagramas de Gantt. Las historias usan formato *Como / quiero / para*, son atómicas y tienen criterios de aceptación verificables; los requisitos son trazables a los insumos. Los criterios de Gantt deben validarse contra los datos y reglas disponibles, sin asumir reglas no documentadas.
- **Diseño:** usa rúbricas separadas para arquitectura, contratos, modelos y decisiones. Evalúa cobertura de requisitos, coherencia entre contratos y modelos, y justificación de decisiones.
- **Pruebas:** usa rúbricas separadas para casos de prueba y cobertura. Cada criterio de aceptación debe tener al menos un caso; los casos incluyen precondiciones, pasos y resultados esperados concretos, y consideran errores y bordes.

## 4. Veredicto

| Veredicto | Condición (propuesta) |
|---|---|
| `APROBADO` | Puntaje ≥ 85 % y ningún criterio crítico en 0 |
| `APROBADO CON OBSERVACIONES` | Puntaje entre 70 % y 84 % |
| `RECHAZADO` | Puntaje < 70 % o criterio crítico en 0 |

Los umbrales deben alinearse con la rúbrica existente (que usa 90 / 75).

## 5. Informe y log auditable

El informe se muestra **siempre en la consola**. Por defecto no se crea un archivo. Si la persona solicita guardar un log, se escribe una copia Markdown del informe en `docs/calidad/auditorias/<fase>/<tipo_artefacto>/`.

El log debe permitir identificar qué se evaluó y con qué criterios. Incluye:

- etapa y tipo de artefacto;
- identificador o nombre del artefacto, sin copiar el artefacto completo;
- ruta o versión del artefacto cuando esté disponible, sin inferirla;
- fecha y hora de ejecución en UTC;
- rutas de la guía experta y de la(s) rúbrica(s) aplicada(s);
- veredicto, puntaje, criterios, evidencia citada y acción sugerida que aparecieron en el informe de consola.

Usa el nombre `<YYYYMMDDTHHMMSSZ>_<id_artefacto>.md`, saneando el identificador para que sea válido en el sistema de archivos. Si ese nombre ya existe, agrega un sufijo incremental en vez de sobrescribirlo. No incluyas credenciales ni secretos. Si falla la escritura, informa el error en consola y no indiques que el log quedó guardado.

Las carpetas de auditoría se crean bajo demanda; no se crean placeholders ni registros automáticos.

```
Etapa: Planificación | Tipo: Historias de usuario | Artefacto: historias_usuario.md
Rúbrica: calidad/rubricas/planificacion/historias_usuario.md
Veredicto: APROBADO CON OBSERVACIONES (75 %)

PLA-HU-01 Formato      2/2  HU-04 identifica rol, acción y beneficio
PLA-HU-02 Atomicidad   1/2  HU-04 combina registro y recuperación de contraseña
PLA-HU-03 Criterios   1/2  Un criterio de HU-04 no define un resultado observable
PLA-HU-04 Trazabilidad 2/2  HU-04 cita la necesidad que la origina

Acción sugerida: dividir HU-04 y hacer observable el criterio de aceptación incompleto.
Decisión: pendiente de aprobación humana.
```

## 6. Human in the loop

- El juez **no avanza** ninguna etapa por sí mismo.
- Un humano revisa el veredicto y aprueba o pide corrección.
- Con `APROBADO CON OBSERVACIONES`, el humano decide si acepta las observaciones o corrige antes de avanzar.

## 7. Cómo editar el comportamiento

| Quiero cambiar... | Archivo |
|---|---|
| Cómo actúa el juez | `calidad/AGENTE_CALIDAD.md` |
| Qué es correcto en una fase | `calidad/expertos/<fase>/experto.md` |
| Criterios para un tipo de artefacto | `calidad/rubricas/<fase>/<tipo_artefacto>.md` |
| Pesos, severidades o umbrales de una rúbrica | La rúbrica correspondiente; los umbrales generales del juez están en `calidad/AGENTE_CALIDAD.md` |
| Logs de evaluaciones solicitados | `calidad/auditorias/<fase>/<tipo_artefacto>/` |

Los cambios quedan en el historial de Git, lo que permite comparar veredictos entre versiones.

## 8. Ejemplos

### 8.1 Experto (`calidad/expertos/planificacion/experto.md`)

```markdown
# Experto: Planificación

Analista de negocio senior. Evalúa si las historias describen lo que el negocio necesita.

## Correcto
- Formato: Como [rol], quiero [acción], para [beneficio].
- Criterios de aceptación Dado / Cuando / Entonces.

## Errores a detectar
- Historia con más de una capacidad.
- Palabras ambiguas ("rápido", "adecuado").

Rúbricas:
- `calidad/rubricas/planificacion/requisitos.md`
- `calidad/rubricas/planificacion/historias_usuario.md`
- `calidad/rubricas/planificacion/gantt.md`
```

### 8.2 Rúbrica (`calidad/rubricas/planificacion/historias_usuario.md`)

```markdown
# Rúbrica: Historias de usuario (Planificación)

| ID | Criterio | Severidad si falla | Aprobado si... |
|----|----------|--------------------|----------------|
| PLA-HU-01 | Formato de historia | Media (-4) | Cada historia identifica rol, acción y beneficio con el formato Como / quiero / para |
| PLA-HU-02 | Atomicidad | Media (-4) | Cada historia describe una sola capacidad |
| PLA-HU-03 | Criterios verificables | Alta (-8) | Cada historia tiene criterios de aceptación observables |
| PLA-HU-04 | Trazabilidad a insumos | Alta (-8) | La necesidad de cada historia puede relacionarse con un insumo o requisito identificado |
```

Severidades: Crítica -15, Alta -8, Media -4, Baja -1.

## 9. Pendiente de definir

- Número máximo de ciclos de corrección antes de escalar a una persona.
- Confirmar los umbrales de la sección 4.
- Confirmar o ampliar el catálogo inicial de tipos de artefactos por etapa.
- Definir criterios verificables para diagramas de Gantt según las entradas y reglas de planificación que el equipo considere obligatorias.
- Definir cuánto tiempo se conservan los logs y si se versionan en Git o se excluyen del repositorio.
