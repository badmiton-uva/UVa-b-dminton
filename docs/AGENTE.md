# Agente de mantenimiento autónomo

Tarea programada que cuida la web del club sin supervisión: vigila que todo funcione y se actualice, arregla los errores que pueda y,
cuando termina un torneo, mejora la estimación de horas con los datos reales. Este documento es su reglamento y su cuaderno de bitácora.

## Interruptor de pausa

Si existe el archivo `.agente-pausa` en la raíz del repositorio (rama de trabajo), el agente **solo comprueba e informa**: no cambia ni sube nada.
Para pausarlo: crear ese archivo y subirlo. Para reanudarlo: borrarlo.

## Qué vigila (cada noche)

1. **Web:** `https://badmiton-uva.github.io/UVa-b-dminton/` y sus páginas responden; el enlace «Web-cerca» funciona.
2. **Servidor:** `/api/health?full=1` (diagnóstico completo; sin `?full=1` es una respuesta pequeña para vigilantes externos) (lectura activa, sin pausa ni circuito abierto, último trabajo reciente, errores), `/api/public/state`, `/api/public/news`.
3. **Datos al día:** cada torneo con jugadores del club tiene `checkedAt` reciente (hoy: < 10 min; en 1-3 días: < 2 h; más lejos: < 8 h) y no está `stale`.
4. **Inscripciones y torneos próximos** (30 días) con jugadores del club.
5. **Noticias:** todo torneo con jugadores del club terminado ayer u hoy tiene noticia; los datos coinciden con los cuadros oficiales.
6. **GitHub:** el último commit pasó las pruebas y la publicación; Render responde con la versión nueva.

## Qué puede arreglar él solo

- Fallos de código con causa clara (se reproduce con una prueba, se corrige y la prueba queda en el repositorio).
- Noticias que no se generaron: si el servidor no las creó, añadir una noticia **escrita a mano** en `src/data/news.json` con el `tournamentGuid`
  (solo jugadores de la lista pública de `/api/public/state`; los rivales salen con nombre y primer apellido tal como los publica el servidor, nunca en pruebas de menores, con enlace a badminton.es).
- Texto, estilos o datos incluidos en la web que estén rotos.
- Ajustes **numéricos** de la estimación (ver más abajo).

## Qué NO puede hacer nunca

- Tocar secretos, variables de entorno de Render, GitHub o Upstash, ni cambiar la lista de jugadores, los consentimientos o qué se publica
  (`PUBLIC_OPPONENTS`, `PUBLIC_DRAW_NAMES`, `HIDDEN_PLAYERS`, `AUTO_ROSTER_CONSENT`).
- Publicar nombres de personas que no estén en `/api/public/state › players`, ni nombres de menores, ni de rivales que no vengan del servidor (el servidor ya publica el nombre y primer apellido de los rivales salvo en pruebas de menores).
- Desactivar, saltarse o borrar pruebas; subir con las pruebas en rojo; forzar pushes; reescribir historia; abrir PR sin que se le pida.
- Cambiar la cadencia de lectura a badminton.es por debajo de 2,5 s entre peticiones ni leer más de lo necesario (máx. ~150 peticiones por ejecución).
- Hacer cambios grandes (refactors, dependencias nuevas, cambios de diseño, textos legales): en esos casos solo **informa** con una propuesta.

## Cómo sube cambios

1. Rama de trabajo: `claude/peaceful-ride-r3scdt`. Antes de cambiar: `git pull`, `npm ci` en la raíz y en `server/`.
2. Pruebas: `npm run typecheck && npm test` (web) y, en `server/`, `npx tsc --noEmit && npx vitest run`. Todo en verde o no se sube.
3. Un commit por arreglo, con mensaje claro; terminar con las líneas de atribución que indique su sesión.
4. Tras subir: esperar la publicación de GitHub Pages y el reinicio de Render (hasta 15 min), comprobar `/api/health` y la web.
   Si algo empeora, **revertir su commit** (`git revert`) y volver a comprobar.
5. Anotar el resultado en la bitácora (abajo) en el mismo commit.

## Mejora de la estimación al terminar cada torneo

Para cada torneo/día de `/api/public/accuracy` con `finished=true` que **no figure** en «Torneos analizados» de la bitácora:

1. Medir con `/api/public/accuracy`: error de la hora de fin (antes de empezar y a 4 h, 2 h, 1 h y 30 min), margen probable acertado, error de la
   hora de inicio de cada partido a 60/30/15 min y comparación con la hora programada.
2. Recoger los datos reales anónimos del torneo: `cd server && npx tsx scripts/harvest-matches.ts /tmp/nuevo.json <GUID>` y añadir esos días a
   `server/tests/data/real-days.json` (formato existente, sin nombres de personas).
3. Probar mejoras **solo numéricas** con `npx tsx scripts/backtest.ts` (validación dejando uno fuera): `spread`, `endQuantile`, `startQuantile`,
   `changeoverMin` y los valores a priori de duración por prueba en `server/src/estimate.ts`.
4. Aceptar un cambio únicamente según la regla de `docs/ESTUDIO_MEJORA_ESTIMACION.md` (probar con `npx tsx scripts/compare.ts`: validación dejando fuera un torneo, pinball, puntuación de intervalo y comparación pareada): mejora ≥ 3 % en puntuación de intervalo o pinball medio, cota inferior del bootstrap pareado > 0, ningún tramo empeora más de un 2 %, cobertura del 70-90 % en cada tramo y confirmación en el conjunto reservado (T11-T13).
   (Si una prueba de estimación fija un número que cambia por una mejora real, actualizarla justificando el cambio en el commit.)
5. Si no hay mejora clara, **no cambiar nada** y anotarlo. Menos de 3 torneos terminados en total: no ajustar, solo medir.
6. Registrar en la bitácora los números antes y después.

## Informes

- Si hizo cambios, revirtió algo o hay un problema sin resolver: enviar un correo corto a pablitocastaneda06@gmail.com por el formulario de la web
  (`POST https://formsubmit.co/ajax/pablitocastaneda06@gmail.com`, con cabeceras `Origin: https://badmiton-uva.github.io` y
  `Referer: https://badmiton-uva.github.io/UVa-b-dminton/contacto`), asunto «Agente del club · <resumen>». Si todo está bien, no envía nada.
- La respuesta final de cada ejecución: máximo 8 líneas.

## Bitácora

### Torneos analizados (estimación)
| Torneo (GUID) | Día | Error fin (min) | Error inicio club (min) | Cambio aplicado |
| --- | --- | --- | --- | --- |
| TOP Máster Absoluto (AD5E2B45) y Asturias Vegadeo (E226DFD4) (24-25/10/2026) | sáb-dom | Fin (sin calibrar, a 2 h): TOP Máster dom −33 min; Asturias dom +139 min (a 30 min: −20 / +2). Inicio club a 30 min: sesgo +44 / +25 min | — | Sin cambios de parámetros: `compare.ts` no da mejora ≥ 3 % en ningún candidato. Los 3 días nuevos NO se añadieron a real-days.json porque con ellos la prueba de sesgo previo (`estimateBacktest`, límite 10 min) da 11,6 min; pendiente decidir si se amplía el límite o se corrige el sesgo (propuesta al dueño) |
| Estella · Viladecans · Utrillas (24/10/2026) | sáb | (no medible: la jornada no se cerraba por partidos fantasma) | — | Arreglado el cierre; 3 días añadidos a real-days.json; parámetros sin cambios (mejora < 3 %) |
| Madrid TOP TTR Guadarrama (99FADBA9, club), Cantabria Liencres (71447D98) y Vitoria (A77711EC) (31/10 y 01/11/2026) | sáb-dom | Fin (sin calibrar, a 1 h / 30 min): Guadarrama −1 / −14; Liencres +81 / +15; Vitoria +60 / −19. Inicio club Guadarrama a 30 min: sesgo +6 min (MAE 17) | — | Sin cambios de parámetros: `compare.ts` (más simulaciones, endQuantile 0,55/0,6, changeoverMin, spread 1,15) no da mejora ≥ 3 % con cota inferior del bootstrap > 0 (spread 1,15: −3,0 % en intervalo pero [−9,6…8,9] y cobertura 84 %). Los 3 días nuevos NO se añadieron a real-days.json (mismo motivo pendiente que la fila anterior: prueba de sesgo previo) |
| Master n1-n4 Absoluto Gijón (56283294, club) y Canarias Granadilla (450DD0E3, sin club) (07-08/11/2026) | sáb-dom | Fin (sin calibrar, a 4 h / 2 h / 1 h / 30 min): Gijón sáb −22 / −8 / −15 / −5 (todo dentro del margen); Gijón dom −66 / −1 / +3 / −15 (dentro salvo a 4 h); Granadilla sáb +157 en todos los tramos (fuera de margen; torneo sin club, sin impacto). Inicio a 30 min: Gijón sáb sesgo −2,4 (MAE 7,4), dom −7,4 (MAE 13,4) | — | Sin cambios: la estimación de Gijón fue buena y no hay candidato nuevo que supere el umbral; no se añadieron a real-days.json (sigue pendiente la decisión sobre la prueba de sesgo previo). Granadilla queda como valor atípico a revisar si se repite |

### Ejecuciones con cambios o incidencias
| Fecha | Qué pasó | Qué se hizo |
| --- | --- | --- |
| 2026-10-25 | Todo operativo (web, servidor, CORS, noticias). Aviso menor: «Copa Iberdrola de Clubes 2026» da HTTP 404 en un cuadro desde el 23/10 (torneo de septiembre, sin impacto). Las lecturas de TOP Máster seguían a las 22:24 | Solo medición; ver torneos analizados |
| 2026-11-02 | Todo operativo (web, servidor, CORS con Origin de Pages, noticias, Pages/CI en verde). Aviso menor persistente: «Copa Iberdrola de Clubes 2026» sigue con HTTP 404 en un cuadro (reintentos de «draws», sin impacto). Noticia de Guadarrama publicada | Solo medición; ver torneos analizados |
| 2026-11-03 | Web, servidor, CORS (Origin de Pages), noticias y datos al día correctos; Gijón (07-08/11) con lecturas recientes. Aviso persistente: «Copa Iberdrola de Clubes 2026» con HTTP 404 (sin impacto). La CI «Pruebas del servidor» del commit 7ff61d4 estaba en rojo: `endToEnd.test.ts` (simulación de 8 h de lecturas) superó el tiempo límite de 5 s en el runner lento (en local pasa) | Prueba con tiempo límite de 30 s (no se desactiva ni se cambia lo que comprueba). Sin torneos nuevos que analizar |
| 2026-11-05 | Web, servidor, CORS (Origin de Pages), noticias, datos al día y CI/Pages (bd888a0) correctos; Gijón (07-08/11) con lecturas recientes. Avisos: «Copa Iberdrola» sigue con 404 (sin impacto). **Problema para el dueño:** `mailConfig.lastError` = Brevo HTTP 401 «unrecognised IP address» (IP de Render 74.220.48.29, 17:55 UTC); hay 1 suscripción pendiente sin confirmar | Sin cambios de código. Informado al dueño: en Brevo › Seguridad › «Authorised IPs» desactivar la restricción de IP (Render gratuito cambia de IP) |
| 2026-11-08 | Web, servidor, CORS (Origin de Pages), noticias (Gijón ya publicada), datos al día y CI/Pages (ae03b4a) correctos. **Brevo resuelto:** `mailConfig.lastError` = null, 2 suscriptores confirmados, 0 pendientes, resumen del finde enviado a las 14:00 UTC. Aviso transitorio: «Lista de cuadros vacía» a las 13:03 UTC (sin reintentos pendientes); «Copa Iberdrola» sigue con 404 (sin impacto). Gijón (07-08/11) aún en juego a las 22:06 (37 partidos pendientes): marcado «en curso» | Solo medición; el análisis de estimación de Gijón queda para la ejecución siguiente (también Guadarrama/Liencres/Vitoria siguen sin añadirse a real-days.json) |
| 2026-11-09 | Web, servidor (uptime 24 h, sin errores, Brevo OK, 2 suscriptores), CORS con Origin de Pages, noticias (Gijón x2 publicadas), datos al día y CI/Pages (fdfa201) correctos. Único aviso: «Copa Iberdrola» sigue con 404 (reintentos de «draws», sin impacto). Gijón y Granadilla terminados | Solo medición; ver torneos analizados |
| 2026-11-11 | Web, servidor (uptime 7 h), CORS con Origin de Pages, noticias y datos al día correctos; sin torneos terminados nuevos. **CI roja** en b5b901c: `tsc` del servidor fallaba en `tests/ranking.test.ts` (`FakeSource` sin `rankingTable`). **Problema para el dueño:** `backup.lastError` = Upstash «reached current Fixed plan limits» (no se guarda copia de seguridad) y los suscriptores confirmados pasaron de 2 a 0 tras el reinicio de las 13:49 UTC (probable pérdida de datos) | Declarado `rankingTable` en `FakeSource` (solo pruebas); typecheck y pruebas de web y servidor en verde. Informado al dueño: ampliar/actualizar el plan de Upstash o activar el auto-upgrade, y revisar suscriptores |
| 2026-11-11 (2) | Por orden del dueño: la copia en Upstash pasa de cada 5 a cada 30 min (ya se guarda además al apagarse con SIGTERM), para reducir ~6 veces órdenes y tráfico del plan gratuito | `server/src/index.ts`; pendiente: el dueño debe revisar en Upstash › Usage qué límite se rebasó y que el plan se renueve/amplíe; comprobar `backup.lastError` en la próxima ejecución |
| 2026-11-12 | Web, servidor (uptime 22 h), CORS con Origin de Pages, noticias (3), datos al día y CI/Pages (c55b2a9) correctos; sin torneos terminados nuevos. **Problema para el dueño (persiste):** `backup.lastError` = Upstash «reached current Fixed plan limits» aunque la copia reducida ya está desplegada; suscriptores confirmados 0, aprendizaje/calibración a 0 | Sin cambios de código. Informado al dueño: revisar Upstash › Usage, ampliar plan/auto-upgrade o base nueva, y revisar suscriptores |
| 2026-11-14 | Web, servidor (uptime 48 h, sin errores de lectura), CORS con Origin de Pages, noticias (3), datos al día (Langreo y Tudela 21/11 con lecturas de hoy) y CI/Pages (b0e4cb0) correctos; sin torneos del club terminados nuevos (Canovelles, Badajoz y Vitoria del 14/11 sin jugadores del club). **Problema para el dueño (persiste):** `backup.lastError` = Upstash «reached current Fixed plan limits»; suscriptores confirmados 0, aprendizaje a 3 días | Sin cambios de código. Informado al dueño de nuevo |
| 2026-11-15 | Web, servidor (uptime 24 h, sin errores de lectura), CORS con Origin de Pages, noticias (3), datos al día (Langreo y Tudela 21/11 con lecturas de hoy) y CI/Pages (ffb0cee) correctos; sin torneos del club terminados nuevos. **Problema para el dueño (persiste):** `backup.lastError` = Upstash «reached current Fixed plan limits»; suscriptores confirmados 0, aprendizaje/calibración a 0 | Sin cambios de código. Informado al dueño de nuevo |
| 2026-11-16 | Web, servidor (uptime 5 h, sin errores de lectura), CORS con Origin de Pages, noticias (3), datos al día (Langreo y Tudela 21/11 con lecturas de hoy) y CI/Pages (55e2baf) correctos; sin torneos del club terminados nuevos. El dueño añadió la copia gratuita por GitHub Actions (`backup.yml`, rama `backup-data`): la ejecución manual de las 15:49 UTC guardó una copia, pero **no hay ninguna ejecución programada (cron :07/:37) en las 5 h siguientes** (la última copia en `backup-data` es de las 15:49). Además `backup.lastError` sigue con el error de Upstash y suscriptores confirmados 0 | Sin cambios de código. Informado al dueño: comprobar que `backup.yml` está en la rama predeterminada del repositorio (los cron solo se ejecutan allí) y que el flujo no está desactivado en Actions |
| 2026-11-17 | **Servidor caído:** `https://club-uva-badminton.onrender.com` responde HTTP 503 «This service has been suspended» (reintentado durante ~1,5 min; no es sueño, es suspensión de Render). No se pudo comprobar health, state, noticias, CORS ni datos al día. La web de Pages responde 200 y el último despliegue de Pages (358b5bf) está en verde. Las 3 últimas ejecuciones programadas de «Copia de seguridad» (run 2, 3 y 4, hoy 00:06, 07:46 y 17:30 UTC) terminaron en **failure** (probablemente por el servidor suspendido) | Sin cambios de código (fuera de mi alcance). Informado al dueño: entrar en el panel de Render, reactivar/reanudar el servicio (posible límite de horas gratuitas, pago o suspensión manual) y revisar el plan |
| 2026-11-19 | **Servidor sigue caído (3.º día):** Render responde HTTP 503 «This service has been suspended» (reintentado tras 1 min). No se pudo comprobar health, state, noticias, CORS ni datos al día. Web de Pages 200; Pages en verde (7b22eb2). «Copia de seguridad» programada: runs 5-10 (hasta hoy 12:47 UTC) todas en failure por el servidor suspendido | Sin cambios de código (fuera de mi alcance). Informado al dueño de nuevo: reanudar el servicio en el panel de Render |
| 2026-11-20 | **Servidor caído (4.º día):** Render responde HTTP 503 «This service has been suspended» en health y state (reintentado). No se pudo comprobar health, state, noticias, CORS ni datos al día. Web de Pages 200; Pages en verde (d1f8dbf). Dato nuevo: «Copia de seguridad» manual de las 14:36 UTC y programada de las 18:44 UTC terminaron en **success** (el servidor respondió brevemente hoy), pero las de las 02:30 y 10:21 UTC y ahora vuelve el 503: la suspensión parece intermitente o reactivada y vuelta a suspender | Sin cambios de código (fuera de mi alcance). Informado al dueño: revisar en Render el motivo de la suspensión (horas gratuitas, facturación) y reanudar de forma estable |
| 2026-11-21 | **Servidor recuperado en la cuenta nueva de Render** (`club-uva-badminton-nayc.onrender.com`; el antiguo sigue en 503). Web 200, health OK (uptime 17 min, restaurado desde GitHub, sin reintentos ni errores, Brevo OK), CORS con Origin de Pages correcto, datos al día (Langreo y Tudela de hoy con lecturas de hace minutos), CI/Pages (c206921) en verde y copias programadas en success. Langreo y Tudela (21/11) aún en juego a las 22:00: «en curso»; ya tienen noticia. Avisos para el dueño: las noticias del servidor son solo 2 (las de Gijón y otras anteriores no se restauraron), suscriptores confirmados 0 y `backup.configured` = false (sin Upstash; solo copia de GitHub) | Solo medición; el análisis de estimación (Langreo/Tudela) queda para la ejecución siguiente |
| 2026-11-22 | Web 200, servidor nuevo (`-nayc`, uptime 6 h, sin errores ni reintentos, Brevo OK), CORS con Origin de Pages correcto, noticias (2: Langreo y Tudela, ya publicadas), CI/Pages (0cc2ac0) y copias programadas en success. Langreo y Tudela (21/11) terminados (lecturas ya `stale`). Avisos persistentes para el dueño: suscriptores confirmados 0 y `backup.configured` = false (solo copia por GitHub). El servidor antiguo (`club-uva-badminton`) da 404 | Solo medición: `/api/public/accuracy` solo contiene ya el día del Campeonato de España Sub-23 (27/11, sin partidos jugados), así que Langreo/Tudela no se pueden medir tras el reinicio del servidor; sin cambios de parámetros |
| 2026-11-24 | Web 200, CI/Pages (b4f93e4) y copias programadas en success, CORS con Origin de Pages correcto. El servidor estaba dormido (uptime 0, despertó y lee sin errores ni reintentos, Brevo OK); restaurado desde GitHub con datos del 23/11. Las noticias del servidor están vacías tras el reinicio (las 2 estáticas de `news.json` siguen en la web). Sin torneos del club terminados ayer u hoy; `/api/public/accuracy` sin días medibles. Avisos persistentes: suscriptores 0 y `backup.configured` = false | Solo medición; sin cambios de parámetros |
| 2026-11-28 | Web 200, CORS con Origin de Pages correcto, copias programadas y CI en success. Servidor `-nayc` dormido (uptime 0 al comprobar; despertó y lee sin errores ni reintentos, Brevo OK, restaurado desde GitHub). El Campeonato de España Sub-23 (27-29/11) sigue en juego: sus lecturas estaban `stale` (última 23/11) tras el reinicio, a verificar en la ejecución siguiente. Sin torneos del club terminados; `/api/public/accuracy` vacío. Avisos persistentes: suscriptores 0 y `backup.configured` = false | Solo medición; sin cambios |
| 2026-11-29 | Web 200, CORS con Origin de Pages correcto, CI/Pages (724c29c) y copias programadas en success. Servidor `-nayc` dormido (uptime 0; despertó y lee sin errores ni reintentos, Brevo OK, restaurado desde GitHub). Campeonato de España Sub-23 (27-29/11) con lecturas de ahora y noticia automática publicada; marcado terminado (`finished`) a las 21:07 UTC, pero tras el reinicio no hay predicciones previas guardadas (calibración/aprendizaje a 0), por lo que no es medible. Avisos persistentes: suscriptores 0 y `backup.configured` = false | Solo medición; sin cambios de parámetros |
| 2026-11-30 | Web 200, CORS con Origin de Pages correcto, CI/Pages (e885947) y copias programadas en success. Servidor `-nayc` recién despertado (uptime 1 min; lee sin errores ni reintentos, Brevo OK, restaurado desde GitHub). Sub-23 (27-29/11) con lecturas de ahora; sin torneos del club terminados nuevos ni noticias del servidor tras el reinicio (la del Sub-23 ya no aparece en `/api/public/news`). `/api/public/accuracy` vacío (calibración 0). Avisos persistentes: suscriptores 0 y `backup.configured` = false | Solo medición; sin cambios |
| 2026-12-01 | Web 200, CORS con Origin de Pages correcto, CI/Pages (86d721a) y copias programadas en success. Servidor `-nayc` recién despertado (uptime 0; sin errores ni reintentos, Brevo OK, restaurado desde GitHub). Único torneo próximo/reciente: Sub-23 (27-29/11), terminado, con lecturas `stale` de la restauración (23/11); sin noticias del servidor tras el reinicio; `/api/public/accuracy` vacío. Avisos persistentes: suscriptores 0 y `backup.configured` = false | Solo medición; sin cambios |
