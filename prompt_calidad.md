# Prompt: estructurar la capa de calidad y generar borradores

Usa este prompt con el agente para crear la capa de calidad descrita en [GUIA_CAPA_CALIDAD.md](/workspaces/SDLC_FULL/docs/GUIA_CAPA_CALIDAD.md).

---

## Prompt

Actúa como arquitecto de procesos de calidad para un SDLC con agentes. Tu tarea es crear la capa de calidad de este repositorio siguiendo la guía `docs/GUIA_CAPA_CALIDAD.md`.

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
│   ├── planificacion.md
│   ├── diseno.md
│   └── pruebas.md
└── rubricas/
    ├── planificacion.md
    ├── diseno.md
    └── pruebas.md
```

### Paso 2: `AGENTE_CALIDAD.md`
Define el comportamiento del juez:
- Rol: juez de calidad. No genera ni corrige artefactos.
- Entradas: artefacto, etapa, experto y rúbrica correspondientes.
- Procedimiento: evaluar criterio por criterio, citando evidencia textual o sección.
- Veredicto: `APROBADO`, `APROBADO CON OBSERVACIONES` o `RECHAZADO`, con umbrales de la sección 4 de la guía.
- Salida: informe **en consola**, con el formato de la sección 5 de la guía. No crear archivos de reporte.
- Reglas: no inventar evidencia, indicar explícitamente cuando falte información, no evaluar código.

### Paso 3: borrador de cada etapa
Para **Planificación**, **Diseño** y **Pruebas**, crea:
1. **Experto** (`expertos/<fase>.md`): perfil, qué debe contener el artefacto, errores típicos, rúbrica aplicable. Formato del ejemplo 8.1 de la guía.
2. **Rúbrica** (`rubricas/<fase>.md`): tabla con ID, criterio, severidad si falla y condición de aprobado. Formato del ejemplo 8.2 de la guía. Entre 4 y 6 criterios por fase.

Reglas para los borradores:
- Cada archivo empieza con la línea `> BORRADOR: pendiente de revisión humana.`
- Usa lenguaje concreto y verificable. Evita "adecuado", "correcto" o "bien" sin criterio medible.
- Un criterio evalúa una sola cosa.
- Si un dato no está en los insumos, no lo inventes. Anótalo en la sección de preguntas abiertas.

### Paso 4: cierre
Al terminar, muestra en consola:
- Lista de archivos creados o modificados.
- Umbrales propuestos y diferencia con la rúbrica existente (90 / 75), para que el equipo decida.
- Preguntas abiertas que necesitan respuesta humana.

No crees archivos de resumen ni de reporte adicionales.

### Restricciones
- No modifiques `docs/GUIA_CAPA_CALIDAD.md` ni `docs/rubricas/planificacion_judge_rubric.md`.
- No toques código de `backend/` ni `frontend/`.
- Si un archivo ya existe, léelo y propone cambios antes de sobrescribirlo.
