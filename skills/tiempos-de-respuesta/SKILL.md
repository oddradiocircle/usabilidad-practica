---
name: tiempos-de-respuesta
description: Decide cuánto puede tardar cada acción de un producto digital sin estorbarle a la persona, lo mide en condiciones reales y escoge entre acelerar, avisar o dejar seguir trabajando. Úsalo al definir metas de velocidad, cuando se quejen de que algo es lento, hagan doble clic o abandonen una espera, y al diseñar cargas, avisos de progreso, procesos largos o respuestas de IA que tardan. Cubre la espera que vive la persona; no reemplaza una auditoría de infraestructura ni pruebas de carga.
license: MIT
metadata:
  author: Daniel Gómez (oddradiocircle)
  version: 0.1.0
---

# Tiempos de respuesta

La velocidad se juzga desde la persona que espera, no desde el servidor.

## La idea central

**Ponle un tiempo máximo a cada acción antes de construirla. Si no se puede cumplir, cambia la espera, no la escondas.**

## Los tres límites

De Jakob Nielsen (1993), que se apoya en Robert Miller (1968) y en Card, Robertson y Mackinlay (1991):

| Hasta | Qué siente la persona | Qué mostrar |
| :--- | :--- | :--- |
| 0,1 s | Lo hice yo, al instante | Solo el resultado |
| 1 s | Noto la demora, pero no pierdo el hilo | Nada especial; confirma que se recibió el toque |
| 10 s | Espero, con la atención a punto de irse | Señal de que está trabajando |
| Más de 10 s | Me voy a hacer otra cosa | Avance real, forma de cancelar y permiso para seguir en otra cosa |

Son órdenes de magnitud, no fronteras exactas: nadie nota la diferencia entre 0,9 y 1,1 segundos.

## Proceso

1. **Lista las acciones** de la tarea y cuántas veces al día se repiten. Una demora de 3 segundos en algo que se hace 200 veces al día cuesta 10 minutos diarios por persona; en algo mensual, casi nada.
2. **Ponle meta a cada una** según la tabla, antes de construir o de optimizar. Separa dos momentos: cuándo aparece la primera señal y cuándo termina.
3. **Mide como la persona real:** su dispositivo, su red y la cantidad de datos que maneja. Hazlo en dos pasadas: primero todas las acciones, dos o tres veces cada una; después, a fondo, solo las dos o tres peores. Si hay datos de uso real, valen más que tu prueba.
4. **No reportes solo el promedio.** Esconde los casos malos.
   - Con 20 mediciones o más, da la mediana, el percentil 75 (tres de cada cuatro veces tardó eso o menos) y el peor caso.
   - Con menos, da la mediana y todos los valores, sin percentil 75.
   - Separa los casos muy lentos, di cuántos salieron y en cuántas mediciones, e investiga su causa aparte. Si son tantos que mueven la mediana, mide más veces antes de comparar esa acción con otra.
   - Veinte mediciones no dicen cada cuánto sale un caso raro: pueden no mostrar ninguno. Para eso usa datos de uso real o cientos de mediciones, y mira también el percentil 95 (95 de cada 100 veces tardó eso o menos).
5. **Busca dónde se va el tiempo:** pantalla, red, servidor, base de datos, servicio externo o modelo de IA. Sin una medición por tramo, la causa es una hipótesis y se dice así.
6. **Escoge la salida** con la lista de abajo, empezando por la acción que más tiempo acumulado le cuesta a la gente.
7. **Vuelve a medir igual** que al principio. Deja una alerta o una prueba que avise si empeora.

**Si no puedes medir,** entrega las metas y el plan de medición. No inventes tiempos. En ese caso, deja la tabla de la entrega en tres columnas: acción, meta y salida.

## Cinco salidas, en orden

1. **Quitar.** ¿La persona necesita ese paso o esos datos ahora? Lo que no se hace no tarda.
2. **Acelerar.** El tramo más lento primero.
3. **Adelantar.** Preparar antes lo que casi seguro va a pedir, o mostrar primero lo útil y completar después.
4. **Soltar.** Hacerlo en segundo plano, dejar que la persona siga y avisarle al terminar, aunque haya cambiado de pantalla.
5. **Explicar.** Decir qué está pasando y cuánto falta. Es la última salida, no la primera.

## Esperas honestas

- El porcentaje de avance es real o no se muestra. Si no lo conoces, di el paso en que va («Leyendo página 3 de 12»).
- Responde al primer toque y evita que un segundo toque repita la acción.
- Mostrar el resultado antes de confirmarlo sirve solo si se puede deshacer. Nunca en pagos, envíos ni borrados.
- Si falla, di qué quedó guardado y cómo seguir. Una espera larga que termina en «error» cuesta el doble.
- No agregues demoras falsas para parecer que se trabaja.

## Cuando responde una IA

- Mide aparte la primera parte útil y la respuesta completa. Mostrar el texto a medida que sale ayuda con lo primero, no con lo segundo.
- Si hay varios pasos, nombra el que está en curso con las palabras de la persona, no con el nombre del modelo ni de la herramienta.
- Si suele pasar de 10 segundos, trátala como proceso largo: soltar, avisar y poder cancelar.
- Un modelo más pequeño puede bastar, pero compara la calidad antes de cambiarlo.

## Metas para páginas web

Google considera buena una respuesta a clics, toques y teclas de hasta 200 milisegundos y mala por encima de 500, en el percentil 75 de las visitas reales (INP, consultado el 2026-12-29). Confirma el valor vigente en la fuente antes de usarlo como requisito.

## Qué entregas

```md
# Tiempos: <producto o tarea>

**Conclusión:** <qué espera estorba más y qué hacer primero>
**Cómo se midió:** <dispositivo, red, datos, repeticiones, fecha>

| Acción | Veces al día | Meta: señal y final | Primera señal | Final | Casos muy lentos | Salida |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

**Dónde se va el tiempo:** <tramo y evidencia, o hipótesis>
**Qué verá la persona mientras espera:** <textos exactos>
**Cómo sabremos si empeora:** <alerta o prueba>
```

En «Primera señal» pon cuánto tarda en aparecer y qué ve la persona, o «ninguna». En «Final», la mediana con el percentil 75 o con todos los valores, según cuántas mediciones haya. Las acciones que solo tuvieron la pasada corta van con sus dos o tres valores.

## Cuidados

- No hagas pruebas de carga ni repitas acciones con efectos reales en producción sin permiso.
- Si la pantalla no se entiende, hacerla más rápida no lo arregla. Dilo.

## Referencias

- `references/fuentes.md`: de dónde sale cada idea y qué tan firme es.

## Créditos

Creado por Daniel Gómez ([oddradiocircle](https://github.com/oddradiocircle)), a partir de ideas publicadas por Jakob Nielsen y otras personas citadas en las fuentes. No está avalado por Nielsen, Nielsen Norman Group ni Google.
