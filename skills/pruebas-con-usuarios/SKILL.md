---
name: pruebas-con-usuarios
description: Prepara pruebas de usabilidad con pocas personas reales y analiza lo que pasó en ellas. Redacta el perfil, las tareas, la guía de quien modera y la hoja de notas; luego convierte notas o transcripciones en hallazgos con evidencia y compara rondas. Úsalo cuando alguien ya puede usar un producto o prototipo y quieran probarlo con usuarios, saber por qué la gente no lo usa o se traba, redactar tareas de prueba u organizar los resultados de las sesiones. No simula usuarios, no mide demanda ni preferencia, y no reemplaza a quien observa.
license: MIT
metadata:
  author: Daniel Gómez (oddradiocircle)
  version: 0.1.0
---

# Pruebas con usuarios

Mirar a pocas personas intentar una tarea, corregir y repetir. Es la forma más directa de saber si algo se entiende sin ayuda.

## La idea central

**Las personas son reales. Tú preparas y analizas; no eres el usuario.**

Nunca inventes participantes, frases ni resultados, ni siquiera como ejemplo dentro de un informe. Un usuario simulado con IA solo sirve para ensayar la guía o proponer hipótesis, y se rotula así (Maria Rosala y Kate Moran, 2024).

## Escoge el momento

- **No ha habido sesiones:** ve a «Preparar».
- **Hay notas, grabaciones o transcripciones:** ve a «Analizar».
- **Hay más de una ronda:** analiza la nueva y ve a «Comparar rondas».

**Si la pregunta es otra, dilo antes de seguir.** Cuántos comprarían, qué porcentaje prefiere algo o si el producto hace falta no se responde con cinco personas. Eso pide datos de uso, encuestas con más gente, entrevistas o una venta real.

## Preparar

1. **La decisión.** Escribe qué va a cambiar según lo que pase. Si nada cambiaría, no hagas la prueba.
2. **A quién.** Gente parecida al usuario real, que no haya participado en el diseño. De tres a cinco personas por perfil y por ronda. Si dos perfiles usan el producto de forma muy distinta, prueba cada uno.
3. **Las tareas.** De tres a cinco. Cada una:
   - es una meta realista, con su razón («un cliente de otra ciudad pide el producto: averigua cuánto le cobrarías por el envío»);
   - pide hacer, no opinar ni explicar cómo lo haría;
   - no usa las palabras que aparecen en la pantalla ni dice dónde tocar (Marieke McCloskey, 2014).
4. **Qué cuenta como lograrlo.** Una señal que se pueda observar, escrita antes de la primera sesión.
5. **La guía de quien modera.** Usa `references/guia-moderador.md`.
6. **Permiso y datos.**
   - Pide autorización antes de observar y grabar. Di para qué, hasta cuándo se guarda, quién responde por los datos y cómo contactarlo, y qué derechos tiene la persona. Guarda prueba de la autorización.
   - Revisa la ley de datos personales del país; en Colombia, la Ley 1581 de 2012. Si participan menores de edad o se tratan datos de salud, avisa que hay más requisitos y que alguien debe revisarlos antes de la sesión.
   - Usa P1, P2 y P3 en lugar de nombres. Prueba con datos ficticios cuando los reales sean sensibles.
7. **Un ensayo** con alguien del equipo, para corregir tareas confusas. No cuenta como resultado.

**Entregas:** la decisión, el perfil con preguntas para escoger participantes, las tareas con su señal de éxito, la guía y la hoja de notas.

## Analizar

1. **Separa tres cosas** que suelen mezclarse: lo que la persona hizo, lo que dijo y lo que tú interpretas. Lo que hizo pesa más.
2. **Llena la tabla** de participantes por tarea: lo logró sin ayuda, con ayuda o no lo logró. Si quien moderó dio una pista, cuenta como «con ayuda».
3. **Agrupa por causa,** no por pantalla. Dos tropiezos distintos pueden venir de la misma palabra confusa.
4. **Cada hallazgo lleva evidencia:** quién y en qué momento (P2, 04:10). Sin evidencia en el material, no hay hallazgo.
5. **Cuenta personas, no porcentajes:** «3 de 5», nunca «el 60 % de los usuarios».
6. **Ordena por daño:** primero lo que impidió terminar, luego lo que costó mucho, luego lo que molestó. Un problema grave que le pasó a una sola persona se reporta.
7. **Propón pocos cambios** y di qué tarea se repite para saber si sirvieron.
8. **Di lo que no se puede concluir** y qué sesiones quedaron contaminadas por ayudas o fallas técnicas.

## Comparar rondas

Compara solo si se repitieron la misma tarea y la misma señal de éxito. Muestra qué cambió en el producto, qué se resolvió, qué sigue igual y qué problema nuevo apareció. Con tan pocas personas, pasar de 2 a 4 de 5 es una buena señal, no una prueba estadística.

## Por qué pocas personas

Si cada una revela en promedio el 31 % de los problemas, cinco revelan cerca del 85 % (Jakob Nielsen y Thomas Landauer, 1993). Es un promedio: en el estudio de Laura Faulkner (2003), algunos grupos de cinco hallaron apenas el 55 %. Por eso el valor está en repetir: tres rondas de cinco enseñan más que una de quince.

## Qué entregas al analizar

```md
# Resultados: <producto>, ronda <n>

**Conclusión:** <qué impidió a la gente lograrlo y qué cambiar primero>

| Tarea | P1 | P2 | P3 | P4 | P5 |
| :--- | :--- | :--- | :--- | :--- | :--- |

## Hallazgos
### 1. <qué pasó> (<n> de <total>)
- **Evidencia:** <participante y momento>
- **Causa probable:** <hipótesis>
- **Cambio:** <en una línea>

## Qué se repite en la próxima ronda
## Lo que esto no permite concluir
```

## Referencias

- `references/guia-moderador.md`: guion, frases que ayudan, frases que contaminan y hoja de notas.
- `references/fuentes.md`: de dónde sale cada idea y qué tan firme es.

## Créditos

Creado por Daniel Gómez ([oddradiocircle](https://github.com/oddradiocircle)), a partir de ideas publicadas por Jakob Nielsen y otras personas citadas en las fuentes. No está avalado por Nielsen ni por Nielsen Norman Group.
