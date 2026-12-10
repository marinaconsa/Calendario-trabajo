# Control de teletrabajo

App web para iPhone que controla los días de teletrabajo por trimestre natural. Está hecha en un único archivo (`index.html`), sin dependencias ni servidor, y guarda los datos en el propio dispositivo.

## Qué hace

- Calcula cuántos días de teletrabajo te quedan en cada trimestre según el porcentaje de presencialidad exigible.
- Calendario táctil: tocas un día y le asignas un estado.
- Resumen fijo arriba con los días de teletrabajo disponibles, una barra de progreso y las cifras del cálculo.
- Saldos de vacaciones y de días de libre disposición.
- Exportación del trimestre a CSV o PDF.
- Copia de seguridad y restauración de los datos.
- Interfaz en español, estilo iOS, con modo claro y oscuro y botones grandes para usar con una mano.

## Cómo se calcula

El periodo de cálculo es el trimestre natural (ene-mar, abr-jun, jul-sep, oct-dic). Solo cuentan los días entre semana.

1. **Jornadas efectivas** = días laborables del trimestre menos los días con estados que no computan (por defecto: vacaciones, libre disposición, baja médica y festivo).
2. **Presencia exigible** = 60% de las jornadas efectivas, con redondeo tradicional (0,5 o más sube; menos de 0,5 baja).
3. **Teletrabajo máximo** = jornadas efectivas − presencia exigible.
4. **Te quedan** = teletrabajo máximo − teletrabajo marcado en el calendario.

Si marcas más teletrabajo del permitido, el resumen se pone en rojo y muestra los días de más.

Los estados que sí computan como jornada efectiva (por defecto: comisión de servicio, permiso y ausencia TyM) cuentan como días presenciales y no consumen teletrabajo.

## Estados del calendario

Un día sin estado se considera trabajo presencial en la oficina.

| Estado | Computa como jornada efectiva (por defecto) | Notas |
|---|---|---|
| Oficina (sin estado) | Sí | Por defecto |
| Teletrabajo | Sí | Consume 1 día |
| Teletrabajo ½ | Sí | Consume 0,5 días |
| Vacaciones | No | Descuenta del saldo de vacaciones |
| Ausencia TyM | Sí | |
| Libre disposición | No | Descuenta del saldo de libre disposición |
| Libre disposición ½ | Medio día | Resta 0,5 de las jornadas efectivas y 0,5 del saldo |
| Comisión de servicio | Sí | |
| Permiso | Sí | |
| Baja médica | No | |
| Festivo | No | |

En **Ajustes** puedes cambiar qué estados computan como jornada efectiva.

## Saldos

- **Vacaciones:** 21 días por año, que se pueden gastar del 1 de enero de ese año al 30 de junio del siguiente. En la primera mitad del año se gastan antes los días pendientes del año anterior. Cada día cuenta como 1.
- **Libre disposición:** los días totales cambian cada año (2027 viene con 3) y se gastan del 1 de enero al 31 de diciembre. Se pueden usar enteros (1) o por mitades (0,5).
- Los saldos se calculan con lo marcado en el calendario. Las vacaciones pendientes del año anterior solo aparecen desde el primer año en que hayas marcado algo.

## Festivos

Los festivos nacionales de cada año (incluido Viernes Santo) se cargan solos la primera vez que abres ese año en el calendario. En Ajustes puedes elegir el año y recargarlos: los días festivos pasan a estado Festivo, aunque ya tuvieran otro estado. Los festivos autonómicos o locales se añaden tocando el día en el calendario.

## Ajustes

- Porcentaje de presencialidad exigible (60% por defecto).
- Tipo de redondeo: tradicional, siempre al alza o siempre a la baja.
- Vacaciones por año y días de libre disposición de cada año.
- Qué estados computan como jornada efectiva.
- Recarga de festivos nacionales por año.
- Restaurar parámetros por defecto o borrar todos los días marcados.

## Exportar y copia de seguridad

- **CSV:** resumen del trimestre y una fila por día laborable (estado, jornada efectiva, teletrabajo). Usa `;` como separador, para abrir bien en Excel en español.
- **PDF:** resumen del trimestre y lista de los días con estado.
- **Copia de seguridad:** archivo `.json` con todos los días y ajustes, o copia al portapapeles. Se restaura desde archivo o pegando el texto, siempre con confirmación antes de reemplazar los datos.

Se exporta el trimestre que esté abierto en el calendario.

## Instalación en el iPhone

La app necesita estar alojada en una dirección web.

1. Sube `index.html` (y, si quieres uso sin conexión, `sw.js`) a un alojamiento estático. Por ejemplo, GitHub Pages: sube los archivos a un repositorio y activa **Settings → Pages** con la rama `main` y la carpeta raíz.
2. Abre la dirección en **Safari**.
3. Toca **Compartir → Añadir a pantalla de inicio**.

Con `sw.js` en la misma carpeta, la app funciona sin conexión después de la primera visita.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (HTML, CSS y JavaScript) |
| `sw.js` | Opcional. Guarda la app para usarla sin conexión |

## Datos y privacidad

- Todo se guarda en el almacenamiento local del navegador (`localStorage`). No se envía nada a ningún servidor.
- Los datos están ligados a la dirección web: si cambias de dirección, empiezas vacío. Elige una definitiva.
- En iOS, el icono de la pantalla de inicio y Safari pueden tener datos separados. Haz una copia de seguridad antes de cambiar de uno a otro.
- Si borras los datos del navegador, pierdes lo anotado. Conviene hacer copias de vez en cuando.

## Limitaciones conocidas

- Las vacaciones solo se pueden marcar como día entero.
- Los festivos precargados son solo los nacionales.
- Los saldos y el cálculo dependen de lo que marques en el calendario.
- Un medio día de libre disposición resta 0,5 de las jornadas efectivas; si en tu empresa se computa de otra forma, hay que ajustarlo.
