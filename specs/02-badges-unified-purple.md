# SPEC 02 — Badges con color morado unificado

> **Status:** Implementado
> **Depends on:** SPEC 01
> **Date:** 2026-12-17
> **Objective:** Unificar el color de todos los badges del Tech Stack en morado `8250DF` con logo blanco, eliminando el efecto multicolor actual.

## Por qué existe esta spec

Tras la SPEC 01 los badges son compactos (`flat-square`), pero cada uno conserva el color de marca de su tecnología (naranja, rojo, verde, azul, negro, gris…). El resultado es visualmente ruidoso. Esta spec resuelve **solo el color**: un único tono morado `8250DF` en todos.

## Alcance

**Dentro:**

- Los 24 badges de `README.md` pasan a color de fondo `8250DF`.
- `logoColor=white` en todos los badges que tienen logo.
- Se mantienen `style=flat-square`, el `logo=...` de cada badge, el texto visible, el orden y el `alt`.
- Badges hoy grises o negros (Mockito, Kafka, Socket.io, Vitest, Next, PNPM, React) también pasan a `8250DF`.

**Fuera de alcance:**

- Cambiar textos/nombres visibles (p. ej. `postgres` → `PostgreSQL`).
- Añadir, quitar o reordenar tecnologías.
- Colores para encabezados, texto u otros elementos del README.
- Cambios en `CLAUDE.md`, `.claude/`, `.agents/` o `skills-lock.json`.

## Modelo de datos

Esta feature no introduce estructuras de datos. Solo modifica `README.md`.

Convención de badge resultante (ejemplo):

```text
https://img.shields.io/badge/<texto>-8250DF?style=flat-square&logo=<logo>&logoColor=white
```

- Un único color de fondo: `8250DF` (sin `#`, formato shields.io).
- Se eliminan parámetros de color específicos de marca (`%23ED8B00`, `badgeColor=...`, `logoColor=ffdd54`, etc.).
- Mockito no tiene logo: queda `Mockito-8250DF?style=flat-square`.

## Plan de implementación

1. Migrar la categoría `Languages` (Java, TypeScript, Python) a `8250DF` + `logoColor=white`. El README sigue renderizando.
2. Migrar `Backend & Data` (Spring Boot, NestJS, Node.js, Kafka, Socket.io, PostgreSQL, MongoDB, Redis).
3. Migrar `Testing & Quality Assurance` (JUnit 5, Mockito, Vitest, Jest, Playwright).
4. Migrar `DevOps & Tools` (Docker, GitHub Actions, Git, PNPM, Postman).
5. Migrar `Frontend & UI` (React, Next.js, Tailwind CSS).
6. Revisar la vista previa en GitHub y confirmar que logos y texto se leen sobre el morado.

## Criterios de aceptación

- [x] Los 24 badges de `README.md` usan `8250DF` como color de fondo.
- [x] Ningún badge contiene otro color hexadecimal (ni `%23XXXXXX`, ni `badgeColor`, ni nombres como `black` o `grey`).
- [x] Todo badge con `logo=` incluye `logoColor=white`.
- [x] Todos los badges conservan `style=flat-square`.
- [x] Los textos visibles, el orden y los `alt` no cambian respecto a SPEC 01.
- [x] Siguen existiendo 24 badges, repartidos 3 / 8 / 5 / 5 / 3 por categoría.
- [x] La vista previa de GitHub renderiza sin imágenes rotas y los logos se distinguen sobre el morado.

## Decisiones tomadas y descartadas

- **Sí:** color único `8250DF` en todos. Elimina el efecto multicolor, que es el objetivo.
- **Sí:** mantener logos en blanco. Conserva el reconocimiento de cada tecnología con uniformidad.
- **No:** quitar logos. Pierde identificación visual sin ganar nada de uniformidad.
- **No:** estilo de dos partes (label oscuro + mensaje morado). Menos uniforme y más denso.
- **Sí:** no tocar textos ni `alt`. Mantiene la spec acotada al color; la normalización de nombres puede ir en otra spec.
- **Sí:** el color lo eligió el usuario (`8250DF`); no se reabre.

## Riesgos identificados

| Riesgo                                                       | Mitigación                                                                           |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Logo blanco con poco contraste sobre el morado en algún caso | Revisar la vista previa en GitHub; si alguno no se ve, ajustar solo ese `logoColor`. |
| Pérdida de pistas de marca (todos iguales)                   | Aceptado: es el efecto buscado.                                                      |

## Lo que **no** está en esta spec

- Cambios de texto, nombres o `alt` de los badges.
- Altas, bajas o reordenamiento de tecnologías.
- Estilos de otros elementos del README.
- Cambios en archivos fuera de `README.md` (salvo `specs/`).
