# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es este repo

Repo de perfil de GitHub (`Maur025/Maur025`). No hay código, build, lint ni tests. El único contenido real es `README.md`, que GitHub renderiza como perfil de Mauro (desarrollador backend Java/Spring Boot).

## Estructura de README.md

- Secciones: About Me, Tech Stack (Languages, Backend & Messaging, Databases, Testing & QA, DevOps & Tools, Frontend & UI), Currently Learning.
- Cada tecnología es un badge `img.shields.io` (`style=for-the-badge`) dentro de un bloque `<p align="left">`. Para añadir una tecnología, copiar el formato de un badge existente en la categoría correspondiente (con `alt` descriptivo).
- El README está en inglés; mantener ese idioma y el uso de emojis en los encabezados.
- Historial de commits: mensajes cortos en inglés, imperativo (p. ej. "Add badges for ...", "Revise README ...").

## Otros directorios

- `.claude/` y `.agents/` (sin trackear): skills instaladas (`spec`, `spec-impl` de `Klerith/fernando-skills`, registradas en `skills-lock.json`). No son parte del perfil.
