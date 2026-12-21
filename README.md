# Shin Megami Tensei: Devil Survivor 2 Record Breaker — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-3ds/shin-megami-tensei-devil-survivor-2-record-breaker)**.

Traducción al **español de España** de *Shin Megami Tensei: Devil Survivor 2 Record Breaker* (Nintendo 3DS, Atlus, 2015), que nunca salió en español. Se ha hecho sobre la **edición americana en inglés**; no es una traducción directa del japonés.

Se distribuye como parche **XDELTA** para crear una ROM `.3ds` ya traducida, más unas pequeñas carpetas para consola por si ves los menús en inglés (p. ej. con la **actualización 1.1** del juego instalada). Necesitas tu propia copia del juego: la descarga no incluye ninguna ROM.

## Estado

La versión **1.0.6** corrige el bloqueo al elegir la ruta de Yamato en Triangulum. Incluye el guion completo, la interfaz, las tablas de datos y los rótulos gráficos. Funciona **con o sin la actualización oficial 1.1**. El **DLC** de las seis batallas descargables tiene su propio parche.

| Parte | Alcance |
|---|---|
| Guion | **43.155 textos únicos** de diálogo: historia de los dos arcos (Septentriones y Triangulum), conversaciones de Destino, combates y finales |
| Datos | **2.649 textos**: compendio de demonios, frases de fusión, subasta y títulos de capítulo |
| Interfaz | **3.313 textos** del ejecutable: menús, ayudas, habilidades, nombres, correos y perfiles de Destino |
| Texto dentro de imágenes | **299 texturas**: título, nombre del héroe, combate, estado, cabecera de días, correo, fusión, subasta, rótulos de lugar, títulos de día y frases de los finales |
| Caracteres españoles | **á é í ó ú ü ñ Á É Í Ó Ú Ü Ñ ¡ ¿ « »** en las tres fuentes del juego |

Se conservan los nombres de demonio y de hechizo de la saga (Jack Frost, Agi, Bufu…), los logotipos, los rótulos de marca y las voces originales. La terminología sigue la de nuestras traducciones de *Shin Megami Tensei IV: Apocalypse* y *Strange Journey Redux* (PS/PM, Nv, Macca…).

### Comprobaciones y límites

- Todo el texto se ha reinsertado con validación automática de etiquetas, codificación, ancho en píxeles con la fuente real del juego, líneas por cuadro y espacio disponible en el ejecutable. Los textos que no cabían en su sitio se han trasladado a un espacio nuevo del ejecutable, comprobado en el emulador.
- Traducción por lotes con biblia y glosario comunes, revisión independiente de cada lote, atribución de hablantes en los combates para el tú/usted y pasadas de unificación.
- **Prueba jugable en Azahar:** varias rondas desde partida nueva: avisos de inicio, título, nombre del héroe (teclado completo), prólogo, día 1 hasta el combate contra Bai Suzhen, combates con estado, habilidades, comandos, resultados y subida de nivel, configuración, correo, preparación de combate y **guardado real** desde el menú. Sin cuelgues ni glifos vacíos.
- El XDELTA se ha reaplicado sobre la ROM original con resultado idéntico a la ROM reconstruida, y esa ROM arranca en Azahar sin mods.
- **Consola real (New 2DS XL con Luma3DS 13.4):** juego original instalado, con y sin la actualización 1.1, más la carpeta `luma`: arranca, menús, avisos, cabecera y diálogos en castellano. Ahí se descubrió que, con un `code.ips`, Luma usa el ejecutable de la ROM base aunque haya actualización, y por eso la v1.0.3 usa una sola carpeta.
- En Azahar 2126.0 se ha probado el paso al último día de Yamato, el guardado y la recarga con y sin la actualización 1.1. También se recuperó una partida de la 1.0.5 que mostraba «???» en el mapa. El correo y Configuración abrieron con y sin el DLC. Falta medir la demora comunicada en New 3DS y probar esta versión en consola.
- Sigue en investigación un aviso de diálogo con voz y cuadro vacío en el último día de Septentriones. Si te ocurre, indica la ruta, el personaje, el evento y, si puedes, adjunta una captura a la incidencia.
- Siguen en inglés algunos rótulos gráficos menores (p. ej. «No Signal» en la imagen del móvil y logotipos de Nicaea), conservados a propósito o pendientes.
- Las ayudas largas de la parte inferior de la pantalla se desplazan como en el original: verlas cortadas en un momento dado es normal.

La traducción y la revisión se han hecho con asistencia de modelos de IA; no se atribuye una revisión humana independiente.

## Descarga

[Descarga los parches de la versión 1.0.6](../../releases). Elige **un solo parche de ROM** según la tabla de tamaños de abajo.

[![Código QR de la ficha del parche](ficha.png)](https://parchesencastellano.com/traducciones/nintendo-3ds/shin-megami-tensei-devil-survivor-2-record-breaker)

El QR abre la ficha del parche en el móvil. No instala el juego.

| Fichero | Para qué | SHA-256 |
|---|---|---|
| `desu2rb-es-v1.0.6.xdelta` | ROM completa de 4 GiB. | `c6d21f56415bef9ad5c6263b52c9c7ef6f86ca36cc07750054dc70b3ba156dc5` |
| `desu2rb-es-v1.0.6-recortada.xdelta` | ROM recortada con manual. | `065c4492350b76a17fd978308632d68029e6cf8b64438f336171a5808199486c` |
| `desu2rb-es-v1.0.6-consola.zip` | Carpeta `luma` (opción C) y carpeta de Azahar (opción A) | `ea6ef39b149386addc3603c023155f9a35c8c8d80d284ff12d4e21bca94c961e` |
| `desu2rb-es-v1.0.6-actualizacion-1.1-godmode9.xdelta` | Actualización 1.1 traducida, CIA descifrada con GodMode9 (opción D) | `ec5d91a63b5a44d052497b3fac96b6e75043ab14d15af68ca43ad6b42ca98439` |
| `desu2rb-es-v1.0.6-actualizacion-1.1-batch.xdelta` | Ídem, CIA descifrada con Batch CIA 3DS Decryptor (opción D) | `e941a10aa59958c3a2061ea349fa2692da4d366a30b5e65d29d59e29000a9f73` |
| `desu2rb-es-v1.0.6-dlc-godmode9.xdelta` | DLC traducido, CIA descifrada con GodMode9 (opción E) | `e3963336792e65ed3624a2c08f932fadc77f4f712babd2c7da3d1c742e8e711e` |
| `desu2rb-es-v1.0.6-dlc-batch.xdelta` | Ídem, CIA descifrada con Batch CIA 3DS Decryptor (opción E) | `10cff1a26890c3c4de688f2f333f4b4bdbd99da22362cde6fb0d59e94d27edd8` |

**Dos formas de descifrar una CIA, dos parches.** GodMode9 (*CIA image options → Decrypt file*) descifra la CIA tal cual: el resultado tiene siempre el mismo MD5. [Batch CIA 3DS Decryptor Redux](https://github.com/xxmichibxx/Batch-CIA-3DS-Decryptor-Redux) (Windows; responde **No** a convertir en CCI) la vuelve a montar con un ticket aleatorio: su MD5 cambia cada vez que se usa, así que no hay MD5 que comprobar. El parche de Batch ignora esos datos. Las dos variantes están diseñadas para producir la misma CIA traducida. En la 1.0.6 hemos verificado la actualización de GodMode9 con el archivo original y la de Batch con archivos de prueba sintéticos. Falta comprobar esta última con una nueva ejecución de Batch.

## Versión necesaria

| Dato | Valor |
|---|---|
| Edición | América (USA), ROM `.3ds` descifrada del juego base |
| Código de producto / Title ID | `CTR-P-ADXE` / `0004000000159500` |
| Tamaño completo | 4.294.967.296 bytes |
| SHA-256 completo | `d623197901e0befaa91205e9092a6593240b3ce5e138e9089bea428883028b2c` |

| Bytes de origen | MD5 de la copia USA descifrada | Parche |
|---:|---|---|
| 4.294.967.296 | `872b26825246bc314edbab32c8779bd6` | `desu2rb-es-v1.0.6.xdelta` |
| 3.017.236.480 | `fad85696978624a17236dd700ed760e9` | `desu2rb-es-v1.0.6-recortada.xdelta` |
| 2.988.716.032 | `6c1cfc551c5819b6f3658eda9f611831` | `desu2rb-es-v1.0.6-recortada.xdelta` |

El tamaño redondeado «2,78 GB» no identifica el archivo. Las dos copias recortadas probadas conservan el juego y el manual. El resultado recortado omite la actualización del sistema del cartucho. Esto es independiente de la actualización 1.1 del juego.

## Instalación

### Paso común para parchear la ROM

1. Conserva tus partidas y usa la copia original USA descifrada. Si actualizas desde otra traducción, vuelve a partir del original. Comprueba los bytes y el MD5 con `md5sum`, `md5` o `CertUtil -hashfile juego.3ds MD5` en Windows.
2. En [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases), elige el original y el XDELTA de la fila correspondiente. Guarda el resultado en otro archivo. Con xdelta3 puedes usar `xdelta3 -d -s original.3ds desu2rb-es-v1.0.6.xdelta traducida.cci`, sustituyendo el nombre del parche si tu copia es recortada.
3. Comprueba el MD5 de salida. Para la ROM completa es `c686468610125879afd41a667fc11f6d`. Para la recortada es `0572ea9a1eba0702539fc9a3721bdef7` (2.995.515.392 bytes).

Si aparece **XD3_INVALID_INPUT**, revisa el tamaño exacto y el MD5. Aplicar el parche completo a la copia recortada puede producir este error. No uses como origen un ZIP, un CIA, una ROM de otra región o una ya parcheada. Si el error se produce en la actualización o el DLC, comprueba el identificador y el método de la sección D o E. Descarta la salida incompleta y conserva el original.

Después, elige **una** opción:

### A. Emulador (Azahar)

1. Abre la ROM traducida. Listo.
2. Solo si instalaste en Azahar la actualización 1.1 y ves menús en inglés: clic derecho en el juego → **Open Mods Location** y copia ahí los dos ficheros de `azahar-con-actualizacion-1.1` (del ZIP).

#### Azahar en Android

1. Aplica el parche como se indica arriba. Puedes hacerlo en el ordenador y copiar solo el resultado al móvil. Si prefieres hacerlo en Android, [UniPatcher](https://github.com/btimofeev/UniPatcher) admite XDelta. Selecciona el parche, tu ROM original y un archivo nuevo de salida. Comprueba el MD5 antes de jugar. No hemos probado esta aplicación con estos archivos de gran tamaño. Si Azahar no muestra el archivo `.3ds`, [cambia su extensión a `.cci`](https://github.com/azahar-emu/azahar/discussions/670). La ROM completa necesita almacenamiento que admita archivos de 4 GiB, como el interno del móvil.
2. Añade a Azahar la carpeta que contiene el archivo traducido. Sin actualización instalada, abre el juego directamente.
3. Si tienes la actualización oficial 1.1 sin traducir, cierra el juego. [Mantén pulsada la carátula y abre el menú de carpetas](https://github.com/azahar-emu/azahar/discussions/1010). Elige la carpeta de mods. Extrae allí `code.ips` y `exheader.bin` de `azahar-con-actualizacion-1.1` del ZIP nuevo. Deben quedar directamente en `load/mods/0004000000159500/`.
4. Vuelve a abrir el juego y comprueba que los menús y el correo están en castellano. Si usas la actualización traducida sin mods, actualiza también esa traducción según la sección D.

### B. Consola sin la actualización 1.1

1. Instala o carga la ROM traducida como siempre (por ejemplo, conviértela en CIA e instálala con FBI).
2. Listo: todo sale en castellano.

### C. Consola con la actualización 1.1 instalada (recomendado)

Síntoma: menús y correos en inglés y huecos tras las letras con tilde. No hace falta desinstalar la actualización.

1. Extrae `desu2rb-es-v1.0.6-consola.zip`.
2. Copia la carpeta `luma` de dentro de `consola` a la raíz de la SD. Debe quedar `luma/titles/0004000000159500/code.ips` y `exheader.bin` (sustituye los de versiones anteriores).
3. Enciende con **SELECT** pulsado, activa **Enable game patching** y guarda.
4. Arranca el juego: todo en castellano. En el título no saldrá «Ver. 1.1»; es normal (Luma usa el ejecutable de la ROM, que es el traducido).

Al actualizar, sustituye la carpeta anterior y vuelve a aplicar el parche de ROM a la copia original.

### D. Consola con la actualización 1.1 traducida (avanzado)

Para mantener la 1.1 (lleva un arreglo de SpotPass) sin la carpeta de Luma.

1. Consigue la CIA de la actualización 1.1 (`0004000E00159500 … (v1.1.0) (U)`, 2.752.768 bytes; cifrada, MD5 `32835fc9d87b7d27cb36e4ffda98397e`) o vuelca con GodMode9 la que tengas instalada.
2. Descífrala:
   - **GodMode9** (*CIA image options → Decrypt file*): debe quedar con SHA-256 `457a23cd1e4cd81efac563ba638b4b83ca75a97b67347850bb023b4f2de580ae`. Usa `desu2rb-es-v1.0.6-actualizacion-1.1-godmode9.xdelta`.
   - **Batch CIA 3DS Decryptor**: su MD5 varía; usa `desu2rb-es-v1.0.6-actualizacion-1.1-batch.xdelta`.
3. Aplica el parche (Delta Patcher o xdelta3). El resultado, con cualquiera de los dos, tiene SHA-256 `263df23ec447b3eedabff7230dcbb59e16c29e02e9c51e93c389c4ec756b7249`.
4. Instálala con FBI encima de la oficial.
5. No uses a la vez la carpeta de la opción C: con un `code.ips` presente, Luma ignora la actualización.

Esta opción no se ha probado aún en una consola real.

### E. DLC: las 6 batallas descargables

Traduce los combates, los correos de Nicaea y el menú de las 6 batallas («Macca a la fuga», «Que crezcan los demonios», «Adicionetario», «¡Habilidades en liquidación!», «La pelea de principiantes» y «Rescate del demonio perdido»).

1. Consigue la CIA del DLC completo (`0004008C00159500 … (v0.1.0) (W)`, los 6 contenidos, 240.192 bytes; cifrada, MD5 `3a428e61f06e4aea1748b75aa757f869`).
2. Descífrala:
   - **GodMode9** (*CIA image options → Decrypt file*): debe quedar con SHA-256 `438ac694100b9c13243815496a4eb1399a66deeb909d3f02144c707e0c2fa858`. Usa `desu2rb-es-v1.0.6-dlc-godmode9.xdelta`.
   - **Batch CIA 3DS Decryptor**: su MD5 varía; usa `desu2rb-es-v1.0.6-dlc-batch.xdelta`.
3. Aplica el parche (Delta Patcher o xdelta3). El resultado, con cualquiera de los dos, tiene SHA-256 `71e56a251b254ee51aa96601deb78444fecf52edb6d32ed745322b493d96f573`.
4. Instálala con FBI (o en Azahar: *File → Install CIA*).

En Azahar se han comprobado la pestaña Descargas, la lista de seis correos y la apertura del primero. Quedan pendientes los combates descargables y la comprobación en consola.

## Cambios

### v1.0.6 — 2026-12-21

- Corregido el bloqueo en «Librarse del control» y el mapa vacío al cargar el último día de Yamato. Prueba a cargar la partida guardada antes del fallo.
- Ajustados diez textos para que el nombre del protagonista no parta palabras en los diálogos de ambos arcos.
- Nuevo XDELTA para dos copias recortadas USA. Añadidos el QR de la ficha y los pasos para Android. El DLC no cambia.


### v1.0.5 — 2026-10-25

- Parches para la actualización 1.1 y el DLC también para quien descifre la CIA con Batch CIA 3DS Decryptor (rehace la CIA con un ticket aleatorio y su MD5 cambia en cada uso). Probados con los programas de esa herramienta: varias ejecuciones dan la misma CIA traducida que la opción de GodMode9.
- Mismo parche de ROM, carpeta de consola y traducción que la v1.0.4.

### v1.0.4 — 2026-10-25

- DLC traducido: las 6 batallas descargables (combates, correos de Nicaea y menú), con un parche aparte.
- Mismo parche de ROM, carpeta de consola y actualización que la v1.0.3.

### v1.0.3 — 2026-10-25

- Una sola carpeta `luma` para consola, válida con o sin la actualización 1.1: se ha comprobado en una consola real que, si hay un `code.ips`, Luma usa el ejecutable de la ROM base y no el de la actualización, así que la carpeta lleva el parche de la 1.0 y la ROM vuelve a ser la de la v1.0. Ya no hay que mirar el título.
- Nuevo parche opcional para tener la actualización oficial 1.1 traducida, sin Luma.

### v1.0.2 — 2026-10-25

- Arreglado el cuelgue al arrancar en consola con la carpeta `luma` de la 1.0.1 cuando el juego usa el ejecutable original (1.0): ahora hay una carpeta para cada versión, y se elige mirando si el título pone «Ver. 1.1». Gracias a Bulkhead28 por probarlo en consola.
- Mismo parche de ROM, texto y gráficos que la 1.0.1.

### v1.0.1 — 2026-10-25

- Compatible con la actualización oficial 1.1: con ella instalada, los menús, los correos de Nicaea y las tildes ya salen bien (carpeta `luma` en el ZIP). Gracias a Bulkhead28 por el aviso.
- La ROM parcheada lleva ahora el ejecutable de la 1.1 traducido, con su arreglo de SpotPass.
- Mismo texto y gráficos que la 1.0. Si ya aplicaste la 1.0: sin la actualización no necesitas cambiar nada; con la actualización basta con añadir la carpeta del ZIP (no hace falta volver a parchear la ROM).

### v1.0 — 2026-10-23

- Primera versión pública: guion, interfaz, tablas de datos y rótulos gráficos en castellano.

## Créditos y aviso

Proyecto de **johanderohan / Parches en Castellano**. Juego y materiales originales de **ATLUS** y **SEGA**. Traducción de aficionados sin relación oficial con ellos.

Herramientas: utilidades propias de extracción y reinserción, [Azahar](https://github.com/azahar-emu/azahar), [3dstool](https://github.com/dnasdw/3dstool) y xdelta3. Las letras castellanas reutilizan la fuente del juego; algunos rótulos gráficos usan además letras de la fuente libre Fira Sans (licencia SIL OFL).

El repositorio contiene solo este README; el parche está en Releases. No se publican ROMs, partidas ni el guion extraído. Si encuentras un problema, abre una incidencia indicando versión del parche, emulador o consola y una captura.
