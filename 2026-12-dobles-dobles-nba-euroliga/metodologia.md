# Metodología: ¿Se regalan los dobles-dobles en la NBA?

Esta página explica de dónde salen los datos, cómo se han tratado y qué límites tienen. Todas las cifras y gráficos de la pieza salen de un único análisis por código, que se puede volver a ejecutar de principio a fin.

## Fuentes

- **NBA:** NBA Stats (stats.nba.com), mediante el cliente de código abierto `nba_api`. Uso los registros de cada jugador y de cada equipo en cada partido (*game logs*) y, solo para validar, el ritmo oficial (PACE) de cada equipo.
- **Euroliga:** Euroleague Basketball ([euroleaguebasketball.net](https://www.euroleaguebasketball.net/)). Los datos se descargan de su API pública de resultados (live.euroleague.net): uso el *box score* de cada partido. Sus condiciones permiten mencionar estas estadísticas siempre que se enlace a [euroleaguebasketball.net](https://www.euroleaguebasketball.net/).
- **Validación externa:** NBA.com, ["Domantas Sabonis leads NBA in double-doubles for third straight season"](https://www.nba.com/news/domatas-sabonis-leads-nba-in-double-doubles-for-third-straight-season) (14 de abril de 2025).

Descarga: 7 de diciembre de 2026.

**Licencias.** Las estadísticas de la NBA solo pueden usarse con fines informativos y no pueden republicarse como base de datos. Por eso la pieza solo muestra cifras agregadas, no los datos de cada jugador en cada partido. Con los datos de la Euroliga sigo el mismo criterio.

## Qué datos entran

- **Periodo:** temporada regular de 2022-23, 2023-24, 2024-25 y 2025-26 en las dos ligas. No entran el play-in, los playoffs, la Final Four ni la final de la NBA Cup.
- **Partidos:** 4.920 en la NBA y 1.298 en la Euroliga (306 por temporada y 380 en 2025-26, cuando la liga pasa a 20 equipos). La tasa de dobles-dobles de 2025-26 en la Euroliga (1,4%) no se aparta de las demás temporadas.
- **Prórrogas:** se incluyen. Son el 5,1% de los partidos de la NBA y el 4,3% de los de la Euroliga.
- **Actuación:** cada partido de cada jugador que juega al menos un minuto. Son 104.875 en la NBA y 27.900 en la Euroliga. Se descartan 378 y 182 actuaciones de menos de un minuto.

## Definiciones

- **Doble-doble:** 10 o más en al menos dos de estas cinco categorías: puntos, rebotes, asistencias, robos y tapones. Un triple-doble (10 o más en tres) cuenta también como doble-doble.
- **Minutos:** redondeados al minuto entero en las dos ligas, porque los registros de la NBA no dan los segundos.
- **Promediar un doble-doble:** media de temporada de 10 o más en al menos dos categorías. El resultado de la Euroliga (ningún caso) es el mismo con un mínimo de 1, 10, 15 o 20 partidos. En la NBA cuento los casos con al menos 15 partidos.
- **Posesión:** cada ataque de un equipo. La estimo con la fórmula habitual: tiros de campo intentados + 0,44 × tiros libres intentados − rebotes ofensivos + pérdidas. Para cada partido uso la media de los dos equipos y la divido entre los minutos reales del partido, para que las prórrogas no la inflen.
- **Ritmo:** posesiones por minuto. Con mi cálculo, la NBA tiene un 17% más que la Euroliga (84,6 frente a 72,2 por cada 40 minutos). Con el PACE oficial de NBA.com, la diferencia es del 15%, porque mi fórmula sale un 1,8% por encima del dato oficial en la NBA. Por eso el texto dice "entre un 15% y un 17%".
- **Posesiones en pista de un jugador:** sus minutos multiplicados por el ritmo de su partido. Es una **estimación**: supone que el ritmo es el mismo con él en pista y en el banquillo.

## Cómo se calcula cada cifra de la pieza

- **5 veces más dobles-dobles:** 8.571 de 104.875 actuaciones en la NBA (8,17%) frente a 422 de 27.900 en la Euroliga (1,51%).
- **Reparto de minutos en proporción al partido:** minutos de cada actuación entre la duración reglamentaria (40 o 48). El jugador que más juega de cada equipo está en pista de media el 75,5% del partido en la Euroliga y el 75,8% en la NBA. La conclusión se mantiene sin prórrogas (74,7% frente a 75,0%).
- **"Con los minutos de la NBA, del 1,5% a alrededor del 3%":** aplico las tasas de la Euroliga por tramo de minutos al reparto de minutos de la NBA. Sale un 3,2%. Según lo que se suponga para el tramo de 35 o más minutos, que en la Euroliga tiene pocos casos, va del 2,6% al 3,7%.
- **Mismos minutos, entre 2 y 2,7 veces:** cociente de tasas por tramo (20-24: 2,4; 25-29: 2,4; 30-34: 2,7; 35 o más: 1,9).
- **Producción por minuto y por posesión:** sumas de puntos, rebotes y asistencias de toda la liga entre minutos jugados o entre posesiones en pista. La comparación por posesión es casi la misma cuenta dividida entre el ritmo, así que no es una prueba independiente: solo confirma que el extra por minuto coincide con el extra de ritmo.
- **Efecto listón:** solo actuaciones de 30 a 34 minutos, para comparar con los mismos minutos. Para cada listón de 4 a 12, calculo qué parte de las actuaciones llega a ese valor en dos categorías a la vez.
- **Mismas posesiones, entre un 25% y un 50% más:** cocientes por tramos de posesiones en pista de 50 o más, donde la NBA hace el 96% de sus dobles-dobles (50-59: 1,26; 60-69: 1,30; 70 o más: 1,47).
- **Lo que queda sin explicar, entre un 14% y un 70%:**
  - Euroliga con el reparto de posesiones de la NBA: del 4,8% al 6,4% según el supuesto para el tramo de 70 o más, frente al 8,2% de la NBA (×1,28 a ×1,69).
  - NBA con el reparto de posesiones de la Euroliga: 1,73% frente a 1,51% (×1,14).

## Márgenes de error

Los intervalos de confianza del 95% de los gráficos se calculan por remuestreo (*bootstrap*) de jugadores enteros, con 500 repeticiones y semilla fija. Remuestrear jugadores, y no partidos sueltos, evita tratar los muchos partidos de un mismo jugador como si fueran datos independientes.

## Validaciones

- Los cinco líderes de dobles-dobles de la NBA en 2024-25 coinciden con los que publica NBA.com.
- En la Euroliga, los puntos de los jugadores suman el total del equipo en los 2.596 registros de equipo y partido, y los minutos suman 200 por equipo en los partidos sin prórroga.
- El ritmo de la NBA se ha contrastado con el PACE oficial (ver "Definiciones").

## Limitaciones

- **Talento.** No se puede medir con estos datos. Ni siquiera comparando por posesión, porque cada jugador se enfrenta a rivales de su misma liga. Por eso la pieza no afirma que el talento no influya: dice que minutos y ritmo explican buena parte de la diferencia y que queda un resto sin explicar.
- **Posesiones estimadas.** Las posesiones de cada jugador son una estimación, y sus intervalos son amplios (el tramo de 70 o más va de 0,87 a 3,15). Por eso el gráfico principal del mecanismo (el listón) usa minutos, que se miden directamente.
- **Tramos abiertos.** En los tramos "35 o más minutos" y "70 o más posesiones", la Euroliga tiene pocos casos (473 y 78) y muchos vienen de partidos con prórroga (el 67% en el tramo de 70 o más posesiones). Sus cifras son poco precisas.
- **Elección del corte.** Comparar "35 o más minutos" en partidos de 48 y de 40 minutos es injusto. Por eso el reparto de minutos se mide en proporción a la duración del partido. Con cortes distintos (60%, 70%, 80% del partido), la ventaja cambia de una liga a otra, y la media es casi idéntica (46,8% frente a 47,2%).
- **Criterio de los anotadores.** Puede variar entre ligas y pabellones, sobre todo en asistencias y rebotes. No se puede medir con estos datos.
- **Jugadores de las dos ligas.** Los 52 jugadores con al menos 15 partidos en cada liga se cruzan por nombre, descartando un homónimo. Casi todos son suplentes en la NBA, así que solo sirven como ejemplo.
- **Temporada 2025-26 de la NBA.** La tasa de dobles-dobles baja al 7,2%, mientras que en las temporadas anteriores estaba entre el 8,4% y el 8,6%. Coincide con menos actuaciones de 35 o más minutos (11,7%, frente a entre el 14,7% y el 16,2% antes). No he investigado la causa, y no cambia las conclusiones.
- **Solo cuatro temporadas.** El dato de que nadie promedia un doble-doble en la Euroliga vale para este periodo. No permite actualizar cifras históricas.
