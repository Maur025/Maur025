# SPEC 01 — Refresco visual y depuración del README

> **Status:** Implementado
> **Depends on:** —
> **Date:** 2026-12-17
> **Objective:** Rediseñar `README.md` con header centrado, badges `flat-square` compactos y contenido resumido, quitando lo redundante y las dependencias de terceros.

## Por qué existe esta spec

El README actual es largo y repetitivo: badges `for-the-badge` ocupan mucho espacio, "Currently Learning" lista 8 intereses que no se están cursando, los links de contacto duplican la bio de GitHub y las stats dependen de servicios externos. Esta spec resuelve **apariencia y depuración**; la mejora del contenido de fondo va en specs posteriores.

## Alcance

**Dentro:**

- Header centrado: título `Hi there, I'm Mauro! 👋` + subtítulo `Backend Developer · Java & Spring Boot`.
- Eliminar los badges de contacto (LinkedIn, Email).
- About Me: un párrafo corto + 3 bullets con emoji.
- Tech Stack con badges `style=flat-square`, una línea por categoría.
- Fusionar `Databases` dentro de `Backend & Messaging` → `Backend & Data`.
- Quitar badges: JavaScript, Express.js, SQLite.
- "Currently Learning" reducido a lo que se cursa hoy, en texto sin badges.
- Eliminar la sección `GitHub Stats` completa.
- Eliminar el bloque HTML comentado final (plantilla GPRM).
- Mantener el README en inglés y los emojis en encabezados (según `CLAUDE.md`).

**Fuera de alcance (para otras specs):**

- Reescribir o ampliar el contenido de fondo (nuevo About Me, proyectos destacados, secciones nuevas).
- Nuevo mecanismo de métricas/stats del perfil (se evaluará después, sin dependencia de terceros frágiles).
- Reintroducir los intereses (Rust, Kotlin, Dart, Haskell, Flutter, Android, Game Design, ML).
- Cambios en `CLAUDE.md`, `.claude/`, `.agents/` o `skills-lock.json`.

## Modelo de datos

Esta feature no introduce estructuras de datos. Solo modifica `README.md`.

Estructura objetivo del README:

```text
<div align="center">  → H1 + subtítulo
## 🚀 About Me        → párrafo + 3 bullets
## 🛠️ Tech Stack
   ### 💻 Languages            → Java, TypeScript, Python
   ### ⚙️ Backend & Data       → Spring Boot, NestJS, Node.js, Kafka, Socket.io, PostgreSQL, MongoDB, Redis
   ### 🧪 Testing & QA         → JUnit 5, Mockito, Vitest, Jest, Playwright
   ### 🐳 DevOps & Tools       → Docker, GitHub Actions, Git, PNPM, Postman
   ### 🌐 Frontend & UI        → React, Next.js, Tailwind CSS
## 🎯 Currently Learning      → Claude course, Clean Architecture with AI
```

Convenciones:

- Badges con `style=flat-square` (reemplaza `for-the-badge`), conservando `logo`, color y `alt` descriptivo.
- Un único bloque `<p align="left">` por categoría, todos los badges en el mismo bloque.

## Plan de implementación

1. Reemplazar el header por un bloque centrado (`<div align="center">`) con H1 y subtítulo; borrar el bloque de badges de contacto. El README sigue renderizando bien.
2. Reescribir "About Me" (párrafo corto + 3 bullets con emoji: Clean Code & Architecture, Design Patterns & Microservices, Testing & QA).
3. Migrar todos los badges del Tech Stack a `flat-square` y quitar JavaScript, Express.js y SQLite.
4. Fusionar `Databases` en `Backend & Messaging`, renombrándola `Backend & Data`.
5. Reducir "Currently Learning" a los dos cursos activos en texto plano.
6. Eliminar la sección `GitHub Stats` y el bloque HTML comentado final; dejar un único separador `---` entre secciones.

## Criterios de aceptación

- [x] `README.md` no contiene ningún badge con `style=for-the-badge`.
- [x] No hay badges ni links de LinkedIn ni de Email.
- [x] El H1 y el subtítulo `Backend Developer · Java & Spring Boot` están centrados.
- [x] No existen badges de JavaScript, Express.js ni SQLite.
- [x] No existe la categoría `Databases`; PostgreSQL, MongoDB y Redis están bajo `Backend & Data`.
- [x] Cada categoría del Tech Stack tiene un único bloque de badges.
- [x] "Currently Learning" lista solo el curso de Claude y el de Clean Architecture con AI, sin badges.
- [x] No hay referencias a `github-profile-summary-cards.vercel.app` ni `streak-stats.demolab.com`.
- [x] No queda el bloque comentado `<!-- ... GPRM ... -->`.
- [x] Todo el README está en inglés y cada encabezado conserva su emoji.
- [x] La vista previa de GitHub renderiza sin imágenes rotas.

## Decisiones tomadas y descartadas

- **Sí:** `flat-square` en una línea por categoría. Más denso y limpio; reduce el scroll.
- **No:** mantener `for-the-badge` o tabla Categoría | Tecnologías. Menos compacto.
- **Sí:** header centrado, resto alineado a la izquierda. Da identidad sin perder legibilidad en secciones largas.
- **Sí:** quitar contacto (LinkedIn/Email). Ya está en la bio de GitHub; es redundante.
- **Sí:** quitar GitHub Stats. Depende de servicios de terceros que suelen caer; se evaluará una alternativa en otra spec.
- **Sí:** "Currently Learning" solo con lo que se cursa hoy. Los intereses no activos son ruido; pueden volver en otra spec.
- **Sí:** fusionar Databases en Backend & Data. Reduce categorías sin perder información.
- **Sí:** quitar JavaScript, Express.js y SQLite. Quedan implícitos por TypeScript, Node.js y PostgreSQL.
- **Sí:** eliminar el bloque HTML comentado final. No se renderiza y es ruido (asumido por defecto, no discutido explícitamente).
- **Sí:** el contenido de fondo no se toca aquí. Esta spec es solo apariencia y depuración.

## Riesgos identificados

| Riesgo                                                        | Mitigación                                                                      |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `flat-square` cambia el aspecto de algunos logos/colores      | Revisar la vista previa en GitHub y ajustar `logoColor` si algún logo no se ve. |
| Texto exacto de los cursos activos no está definido (nombres) | Usar `Claude course` y `Clean Architecture with AI`; ajustar al revisar.        |

## Lo que **no** está en esta spec

- Contenido nuevo o reescritura de fondo del perfil.
- Nuevas métricas/stats del perfil.
- Reintroducir intereses o tecnologías eliminadas.
- Cambios en archivos fuera de `README.md` (salvo `specs/`).
