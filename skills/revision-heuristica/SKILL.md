---
name: revision-heuristica
description: Revisa si una interfaz se puede usar sin tropiezos, recorriendo tareas completas y contrastándolas con las diez heurísticas de usabilidad de Jakob Nielsen. Entrega pocas fallas ordenadas por gravedad, cada una con lugar, consecuencia, evidencia y arreglo. Úsalo cuando ya hay un borrador, prototipo, captura o producto y pidan una evaluación heurística, una revisión de usabilidad, saber por qué una pantalla confunde o qué corregir antes de probar con usuarios. No juzga si el diseño es bonito ni reemplaza las pruebas con personas.
license: MIT
metadata:
  author: Daniel Gómez (oddradiocircle)
  version: 0.1.0
---

# Revisión heurística

Una heurística es una regla general que ayuda a detectar problemas probables. Esta revisión limpia lo evidente antes de gastar el tiempo de un usuario real (Jakob Nielsen y Rolf Molich, 1990).

## La idea central

**Encuentras problemas posibles, no comprobados. Entrega los pocos que importan.**

Una lista de sesenta detalles esconde las cinco fallas que impiden terminar la tarea.

## Qué necesitas

- Quién usa la interfaz y qué tarea quiere terminar. Si no lo sabes, pregunta: sin tarea no hay gravedad.
- La interfaz: dirección para abrirla, prototipo o capturas de cada paso y estado.
- El vocabulario del usuario y las reglas del negocio, si las hay.

No pidas las razones del diseño antes de terminar tu lista: te harían ver lo que se quiso hacer y no lo que quedó.

## Proceso

1. **Recorre la tarea completa** como la persona que la hace, de principio a fin. Anota dónde dudas, dónde retrocedes y qué no sabes si funcionó.
2. **Recorre los caminos difíciles:** vacío, cargando, error, dato mal escrito, cancelar a la mitad y volver después.
3. **Pasa las diez heurísticas** por cada paso, con las preguntas de `references/heuristicas.md`.
4. **Mira entre pantallas, en una pasada aparte.** Compara nombres, estados y datos de una pantalla a otra. Las revisiones hechas con IA fallan justo ahí y al reconocer algunos componentes y convenciones (Zhong, McDonald y Hsieh, 2025).
5. **Escribe cada hallazgo** con el formato de abajo. Sin evidencia no hay hallazgo.
6. **Ponle gravedad** de 0 a 4 y descarta los 0.
7. **Junta las repeticiones.** Diez síntomas de la misma causa son un hallazgo.
8. **Entrega** de cinco a siete fallas principales. El resto va en una lista corta, de una línea cada una.

## Gravedad

Combina tres cosas: a cuántos les pasa, qué tan difícil es salir del problema y si vuelve cada vez (Nielsen, 1994).

| Nivel | Qué significa | Qué hacer |
| :--- | :--- | :--- |
| 4 | Impide terminar la tarea, o hace perder dinero o datos | Corregir antes de publicar |
| 3 | La mayoría se traba o termina con error | Corregir pronto |
| 2 | Molesta, pero se supera | Prioridad baja |
| 1 | Detalle de apariencia | Solo si sobra tiempo |
| 0 | No es un problema de uso | Descartar |

Explica cada número en media línea, con esas tres cosas: «3: le pasa a casi todos y vuelve cada día». Si la falla puede costar dinero o datos, es 4 aunque no sepas qué tan seguido ocurre.

Si varias quedan con el mismo número, ordénalas por lo que conviene corregir primero. Pon antes la que daña sin que la persona se dé cuenta y la que aparece al seguir el camino normal. Di en la conclusión cuál va primero y por qué.

La frecuencia real no la sabes sin datos de uso. Escríbela como estimación.

## Cuando la decisión es importante

Una sola revisión encontró en promedio el 35 % de los problemas en los proyectos de Nielsen (1994), que recomienda de tres a cinco evaluadores trabajando por separado antes de comparar.

Si puedes usar varios agentes, dale a cada uno solo la tarea y la interfaz, sin las listas de los demás. Junta los hallazgos y promedia la gravedad. Avisa que varios agentes del mismo modelo comparten puntos ciegos: no equivalen a varias personas.

## Qué entregas

```md
# Revisión heurística: <producto o pantalla>

**Conclusión:** <se puede probar ya con usuarios, o qué hay que corregir antes: cuál va primero y por qué. Si algo que no pudiste revisar puede costar dinero o datos, dilo aquí>
**Tarea revisada:** <quién y qué quiere lograr>

## Fallas principales

### 1. <la falla en palabras del usuario> (gravedad <n>: <por qué>)
- **Dónde:** <pantalla y zona, con captura>
- **Qué pasa:** <lo que se ve>
- **Consecuencia:** <qué le cuesta a la persona>
- **Heurística:** <número y nombre>
- **Arreglo:** <en una línea>

## Detalles menores
## Por comprobar con usuarios
## No pude revisar
```

## Reglas

- Describe lo que se ve, no lo que supones del código.
- Una convención de la plataforma no es una falla.
- Si algo funciona bien y corre riesgo de perderse en el rediseño, dilo en una línea. No agregues elogios por cortesía.
- No corrijas la interfaz, salvo que lo pidan.
- No hagas compras, envíos ni borrados reales para probar un flujo.
- No digas que la interfaz «es usable» porque pasó la revisión. Eso lo muestran las personas al usarla.

## Referencias

- `references/heuristicas.md`: las diez heurísticas, qué preguntar y las falsas alarmas frecuentes.
- `references/fuentes.md`: de dónde sale cada idea y qué tan firme es.

## Créditos

Creado por Daniel Gómez ([oddradiocircle](https://github.com/oddradiocircle)), a partir de ideas publicadas por Jakob Nielsen y Rolf Molich. No está avalado por Nielsen ni por Nielsen Norman Group.
