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
├── GUIA_CAPA_CALIDAD.md            ← Esta guía
└── calidad/
    ├── AGENTE_CALIDAD.md           ← Comportamiento del juez (editable)
    ├── expertos/
    │   ├── planificacion.md        ← Qué es "correcto" en Planificación
    │   ├── diseno.md
    │   └── pruebas.md
    └── rubricas/
        ├── planificacion.md        ← Criterios, pesos y severidades
        ├── diseno.md
        └── pruebas.md
```

- `planificacion_judge_rubric.md` en `docs/rubricas/` puede usarse como base para `calidad/rubricas/planificacion.md`.

## 3. Criterios por etapa

- **Planificación:** historias con formato *Como / quiero / para*, atómicas, sin palabras ambiguas, con criterios de aceptación verificables y trazables a los insumos.
- **Diseño:** cada requisito tiene una decisión o componente que lo cubre; contratos y modelos coherentes entre sí; decisiones justificadas.
- **Pruebas:** cada criterio de aceptación tiene al menos un caso; casos con precondiciones, pasos y resultado esperado concretos; se cubren errores y bordes.

## 4. Veredicto

| Veredicto | Condición (propuesta) |
|---|---|
| `APROBADO` | Puntaje ≥ 85 % y ningún criterio crítico en 0 |
| `APROBADO CON OBSERVACIONES` | Puntaje entre 70 % y 84 % |
| `RECHAZADO` | Puntaje < 70 % o criterio crítico en 0 |

Los umbrales deben alinearse con la rúbrica existente (que usa 90 / 75).

## 5. Informe

El informe se muestra **en la consola**; no se genera archivo `.md`. Si se necesita guardarlo, se solicita explícitamente.

```
Etapa: Planificación | Artefacto: historias_usuario.md
Veredicto: APROBADO CON OBSERVACIONES (78 %)

PLA-01 Atomicidad      1/2  HU-04 combina registro y recuperación de contraseña
PLA-02 Sin ambigüedad  2/2  OK
PLA-03 RNF medibles    0/2  RNF-02 "alta disponibilidad" sin porcentaje  [crítico]

Acción sugerida: dividir HU-04 y definir métrica en RNF-02.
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
| Qué es correcto en una fase | `calidad/expertos/<fase>.md` |
| Pesos, severidades o umbrales | `calidad/rubricas/<fase>.md` |

Los cambios quedan en el historial de Git, lo que permite comparar veredictos entre versiones.

## 8. Ejemplos

### 8.1 Experto (`calidad/expertos/planificacion.md`)

```markdown
# Experto: Planificación

Analista de negocio senior. Evalúa si las historias describen lo que el negocio necesita.

## Correcto
- Formato: Como [rol], quiero [acción], para [beneficio].
- Criterios de aceptación Dado / Cuando / Entonces.

## Errores a detectar
- Historia con más de una capacidad.
- Palabras ambiguas ("rápido", "adecuado").

Rúbrica: calidad/rubricas/planificacion.md
```

### 8.2 Rúbrica (`calidad/rubricas/planificacion.md`)

```markdown
# Rúbrica: Planificación

| ID | Criterio | Severidad si falla | Aprobado si... |
|----|----------|--------------------|----------------|
| PLA-01 | Atomicidad | Media (-4) | Cada historia describe una sola capacidad |
| PLA-02 | Sin ambigüedad | Media (-4) | No usa términos sin métrica |
| PLA-03 | RNF medibles | Alta (-8) | Cada RNF tiene métrica verificable |
| PLA-04 | Cobertura de insumos | Crítica (-15) | Reglas y topes de los insumos aparecen en alguna historia |
```

Severidades: Crítica -15, Alta -8, Media -4, Baja -1.

## 9. Pendiente de definir

- Número máximo de ciclos de corrección antes de escalar a una persona.
- Confirmar los umbrales de la sección 4.
