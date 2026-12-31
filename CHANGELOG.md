# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto sigue [Versionado Semántico](https://semver.org/lang/es/).

## [0.1.0] - 2026-12-31

### Added

- Skill **convenciones-ux**: qué espera encontrar la gente antes de diseñar, con conteo y evidencia de productos reales.
- Skill **revision-heuristica**: revisión por tareas con las diez heurísticas de Jakob Nielsen y pocas fallas ordenadas por gravedad.
- Skill **pruebas-con-usuarios**: preparar pruebas con personas reales, analizar las sesiones y comparar rondas.
- Skill **tiempos-de-respuesta**: metas de velocidad por acción, medición en condiciones reales y tratamiento de la espera.
- Fuentes verificadas en cada skill y casos de prueba en `evals/`.

### Changed

- **convenciones-ux**, después de la primera ronda de pruebas: límite de 700 palabras, tabla de cuatro columnas, sección de trampas de la plataforma y conteos que dicen qué se contó.
- **convenciones-ux**, después de la segunda ronda: cada conteo nombra sus productos, cada práctica no recomendada lleva enlace y se aclara cómo contar las palabras.
- **convenciones-ux**, después de la tercera ronda: el enlace debe llevar al dato y la conclusión avisa si faltó ver el producto principal. Estas dos reglas no se han probado.
- **revision-heuristica:** el ejemplo de las referencias ya no coincide con un caso de prueba. Cada gravedad lleva su porqué, y lo no revisado que pueda costar dinero o datos sube a la conclusión. Estas dos reglas se probaron en la segunda ronda.
- **revision-heuristica**, después de la segunda ronda: si varias fallas tienen la misma gravedad, la conclusión dice cuál va primero y por qué. Esta regla no se ha probado.
- **tiempos-de-respuesta**, después de la primera ronda: medir en dos pasadas, no dar percentil 75 con menos de 20 mediciones, separar los casos muy lentos y mostrar la primera señal en la tabla. Las dos pasadas y la tabla con mediciones no se han probado.
- **tiempos-de-respuesta**, después de la segunda ronda: para saber cada cuánto sale un caso raro, datos de uso real o cientos de mediciones y percentil 95; sin mediciones, tabla de tres columnas. Estas dos reglas no se han probado.
- **pruebas-con-usuarios**, después de la primera ronda: al pedir la autorización se informa quién responde por los datos, cómo contactarlo y qué derechos tiene la persona; se guarda prueba y se revisa la ley del país. Esta regla no se ha probado.
- **README** para instalar desde GitHub con `npx skills`, uno solo o los cuatro.
- Casos de prueba: el caso 1 de **convenciones-ux** cambió de ejemplo después de las rondas. La versión actual no se ha corrido.

[0.1.0]: https://github.com/oddradiocircle/usabilidad-practica/releases/tag/v0.1.0
