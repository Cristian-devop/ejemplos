# Prompt: estructurar la capa de calidad y generar borradores

Usa este prompt con el agente para crear la capa de calidad descrita en `docs/prompts_calidad/guia_calidad.md`.

---

## Prompt

Actúa como arquitecto de procesos de calidad para un SDLC con agentes. Tu tarea es crear la capa de calidad de este repositorio siguiendo la guía `docs/prompts_calidad/guia_calidad.md`.

### Contexto
- El agente juez evalúa **respuestas y artefactos** de cada etapa, **nunca código**.
- Etapas con capa de calidad: **Planificación, Diseño, Pruebas**. Desarrollo y Despliegue quedan fuera.
- Un **humano** aprueba el paso a la siguiente etapa (human in the loop). El juez no avanza nada por sí mismo.
- Todo se define en Markdown. No generes scripts de Python ni TypeScript.
- Usa `docs/rubricas/planificacion_judge_rubric.md` como base para la rúbrica de Planificación. Reutiliza sus criterios, pero con IDs estables (`PLA-01`, `PLA-02`, ...).

### Paso 1: estructura
Crea, si no existen, estos archivos:

```
docs/calidad/
├── AGENTE_CALIDAD.md
├── expertos/
│   ├── planificacion/
│   │   └── experto.md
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

Las rutas de `auditorias/` son destinos para logs y solo se crean cuando se solicita guardar uno.

### Paso 2: `AGENTE_CALIDAD.md`
Define el comportamiento del juez:
- Rol: juez de calidad. No genera ni corrige artefactos.
- Entradas: artefacto, etapa, tipo de artefacto, experto de la etapa y rúbrica(s) específicas correspondientes.
- Selección: usa la rúbrica por tipo de artefacto; no apliques una rúbrica de otra categoría por analogía. Si no existe una rúbrica aplicable, informa que falta y no inventes criterios.
- Procedimiento: evaluar criterio por criterio, citando evidencia textual o sección.
- Veredicto: `APROBADO`, `APROBADO CON OBSERVACIONES` o `RECHAZADO`, con umbrales de la sección 4 de la guía.
- Salida: siempre muestra el informe en consola con el formato de la sección 5 de la guía. Solo si la persona solicita guardar un log, crea una copia Markdown del informe en `docs/calidad/auditorias/<fase>/<tipo_artefacto>/`.
- Log auditable: agrega etapa, tipo e identificador del artefacto, fecha y hora UTC, rúbrica aplicada y veredicto; conserva el informe y sus evidencias citadas. Incluye la ruta o versión del artefacto si está disponible, sin inferirla. Usa el nombre `<YYYYMMDDTHHMMSSZ>_<id_artefacto>.md`, sanea el identificador para usarlo como nombre de archivo y, si ya existe, agrega un sufijo incremental en vez de sobrescribirlo.
- Reglas: no inventar evidencia, indicar explícitamente cuando falte información, no evaluar código.
- Privacidad y errores: no copies el artefacto completo ni incluyas credenciales o secretos en el log. Si no se puede guardar, informa el error en consola y no afirmes que el log fue creado.

### Paso 3: borradores por etapa y tipo de artefacto
Para **Planificación**, **Diseño** y **Pruebas**, crea:
1. **Un experto por etapa** (`expertos/<fase>/experto.md`): perfil, qué debe contener cada tipo de artefacto, errores típicos y referencias a las rúbricas de esa etapa. Formato del ejemplo 8.1 de la guía.
2. **Una rúbrica por tipo de artefacto** (`rubricas/<fase>/<tipo_artefacto>.md`): tabla con ID, criterio, severidad si falla y condición de aprobado. Formato del ejemplo 8.2 de la guía. Escribe entre 4 y 6 criterios por rúbrica cuando los insumos alcancen para definirlos; si no, registra las preguntas abiertas en vez de inventar criterios.

La estructura inicial de rúbricas está en el Paso 1. Si los artefactos reales del repositorio requieren otra rúbrica, agrégala en la carpeta de su etapa y actualiza el experto correspondiente. Mantén IDs estables y únicos dentro de cada etapa: conserva `PLA-01`, `PLA-02`, etc. para requisitos y usa prefijos que identifiquen el tipo para las demás rúbricas (por ejemplo, `PLA-HU-01`, `PLA-GANTT-01`, `DIS-ARQ-01`, `PRU-CP-01`).

Reglas para los borradores:
- Cada archivo de experto, rúbrica o comportamiento del agente empieza con la línea `> BORRADOR: pendiente de revisión humana.` Los logs no son borradores y no llevan esa marca.
- Usa lenguaje concreto y verificable. Evita "adecuado", "correcto" o "bien" sin criterio medible.
- Un criterio evalúa una sola cosa.
- Si un dato no está en los insumos, no lo inventes. Anótalo en la sección de preguntas abiertas.
- El juez evalúa cada combinación de artefacto y rúbrica por separado; no mezcles puntajes de artefactos distintos en un único porcentaje.
- Crea las carpetas de `auditorias/` solo cuando se solicite guardar un log; no agregues archivos placeholder ni logs automáticos.

### Paso 4: cierre
Al terminar, muestra en consola:
- Lista de archivos creados o modificados.
- Umbrales propuestos y diferencia con la rúbrica existente (90 / 75), para que el equipo decida.
- Preguntas abiertas que necesitan respuesta humana.

No crees archivos de resumen ni de reporte por defecto. Si se solicita un log, crea únicamente el registro de auditoría definido en el Paso 2 e incluye su ruta en la lista de archivos.

### Restricciones
- No modifiques `docs/prompts_calidad/guia_calidad.md` ni `docs/rubricas/planificacion_judge_rubric.md`.
- No toques código de `backend/` ni `frontend/`.
- Si un archivo ya existe, léelo y propone cambios antes de sobrescribirlo.
