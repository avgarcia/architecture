# NNNN — Título corto de la decisión

<!--
Convención:
- Fichero: docs/adr/NNNN-titulo-en-kebab.md (NNNN = número secuencial con ceros, p.ej. 0007).
- Título: frase nominal corta que nombra la decisión, no la conclusión. "0007 — Comunicación entre bounded contexts".
- Un ADR = una decisión. Si necesitas dos decisiones, dos ADR.
- Plantilla MADR completa. Borra los comentarios <!-- --> al rellenar.
-->

- **Estado**: propuesto <!-- propuesto | aceptado | rechazado | obsoleto | sustituido por [ADR-XXXX](XXXX-...md) -->
- **Fecha**: AAAA-MM-DD
- **Decisores**: <!-- quién decide -->
- **Consultados**: <!-- opcional: con quién se contrastó -->
- **Informados**: <!-- opcional: a quién se comunica -->
- **Requisitos relacionados**: <!-- opcional: REQ-042, REQ-051 -->

## Contexto y planteamiento del problema

<!-- 2-3 frases: qué situación obliga a decidir y qué problema concreto se resuelve. Si ayuda, formula la pregunta clave. -->

## Drivers de la decisión

<!-- Fuerzas que condicionan la elección. Enlaza con tus RNF cuando apliquen. -->

- <!-- p.ej. Rendimiento: latencia p99 < 200 ms -->
- <!-- p.ej. Mantenibilidad: el equipo ya domina X -->
- <!-- p.ej. Coste operacional en Kubernetes -->

## Opciones consideradas

- **Opción A** — <!-- nombre -->
- **Opción B** — <!-- nombre -->
- **Opción C** — <!-- nombre -->

## Decisión

**Elegida: Opción X**, porque <!-- justificación en una o dos frases que conecte con los drivers de arriba -->.

### Consecuencias

- **Positivas**: <!-- qué mejora; qué se desbloquea -->
- **Negativas**: <!-- qué coste, deuda o restricción se asume conscientemente -->

### Confirmación

<!-- Cómo se verifica que la decisión se respeta en la práctica: regla ArchUnit, check de CI, revisión, métrica. Sin esto, un ADR es solo una intención. -->

## Pros y contras de las opciones

### Opción A — <!-- nombre -->

- Bueno, porque <!-- ... -->
- Malo, porque <!-- ... -->

### Opción B — <!-- nombre -->

- Bueno, porque <!-- ... -->
- Malo, porque <!-- ... -->

### Opción C — <!-- nombre -->

- Bueno, porque <!-- ... -->
- Malo, porque <!-- ... -->

## Diagrama (opcional)

<!-- C4 (contexto o contenedores según el alcance de la decisión). Borra esta sección si la decisión no es estructural. -->

```mermaid
C4Context
    title Contexto — <título>
    Person(usuario, "Usuario")
    System(sistema, "Sistema", "Descripción")
    Rel(usuario, sistema, "Usa")
```

## Más información

<!-- Opcional: enlaces a investigación (informe del agente investigador-adr), benchmarks, ADR relacionados, tickets. -->
