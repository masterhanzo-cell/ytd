# ytd — Descargador de música desde YouTube

CLI para descargar música de YouTube (incluido YouTube Music) en **MP3 320 kbps**,
identificar cada canción por **huella acústica** (AcoustID + MusicBrainz),
corregir su nombre, incrustar carátula y ordenarla en tu biblioteca:

```
~/Música/YTD/
└── Death/
    └── Leprosy/
        ├── 01 - Leprosy.mp3
        ├── 02 - Born Dead.mp3
        ├── 03 - Forgotten Past.mp3
        ...
        └── 05 - Pull the Plug.mp3   ← (vino de YouTube como «04 - Pull the Plug [reissue]»)
```

Bajas el enlace (o la playlist entera) y el sistema hace el resto. Todo lo
descargado queda registrado; los reintentos y las colas son persistentes
entre sesiones, y cada fichero solo se descarga una vez.

---

## 1. Instalación (solo la primera vez)

```bash
# 1) Dependencias del sistema (sudo pedirá tu contraseña)
sudo dnf install yt-dlp chromaprint-tools ffmpeg
# opcionales/recomendados:
sudo dnf install deno          # runtime JS para yt-dlp: silencia warnings y mejora extracción
pip3 install --user mutagen    # etiquetado ID3 de los MP3

# 2) Clave API de AcoustID (gratis, ~5 min)
#    NO uses la «clave personal» de tu cuenta (es para programas como Picard).
#    Registra una APLICACIÓN en https://acoustid.org/new-application y copia
#    la clave DE ESA APLICACIÓN:
nano ~/.config/ytd/config.toml     # → acoustid_api_key = "TU_CLAVE_DE_APLICACIÓN"

# 3) Verificación final
ytd doctor
```

Si todo va bien, `ytd doctor` muestra todos los checks en `[ok]`. Con la clave
mal configurada verás `[!!] AcoustID — clave inválida`; en ese caso re-copia
la clave desde https://acoustid.org (My Applications).

## 2. Uso básico

La via rápida: **pega el enlace** (vídeo o playlist) y el programa encola +
descarga + identifica + ordena todo automáticamente:

```bash
# Una canción
ytd https://youtu.be/AbCdEf12345

# Una playlist/álbum entero (YouTube o YouTube Music)
ytd https://music.youtube.com/playlist?list=PLxcJW-gP3Ijleb9AxFFLTGW0vkli3r0iO

# Busca en YouTube, elige un resultado y el programa se encarga del resto
ytd search "Daft Punk - Discovery"

# Solo encolar sin descargar ahora (para procesos por lotes luego)
ytd add https://youtu.be/xyz | ytd https://youtube.com/playlist?list=...

# Procesar la cola (pendientes que quedaron tras Ctrl+C o de `ytd add`)
ytd dl
```

Durante las descargas verás por cada pista:

```
[3/128] Infernal Death
ℹ Consultando MusicBrainz (2 candidata(s))...
✔ [3/128] → /home/tú/Música/YTD/Death/Scream Bloody Gore/01 - Infernal Death.mp3
```

- Puedes interrumpir con `Ctrl+C` **en cualquier momento**: la cola queda
  guardada al instante y `ytd dl` reanuda sin re-descargar lo ya hecho.
- Los vínculos repetidos no se descargan dos veces (deduplicación por
  id de vídeo, guardada en `~/.local/state/ytd/library.json`).

## 3. Gestión de la cola

```bash
ytd queue         # ver la cola con números (◇ pendiente / ◆ hecha / ✖ fallida)
ytd retry 7       # reintentar el elemento 7
ytd retry failed  # reintentar todas las fallidas
ytd retry failed --buscar   # buscar sustituto en YouTube para las caídas
ytd clean         # limpiar de la cola las ya hechas
ytd clean --todo  # vaciar la cola entera (hechas + pendientes + fallidas)
ytd dl            # procesar la cola pendiente
ytd revision      # repasar los ficheros resueltos automáticamente (v. 3b)
```

### 3c. Rescate de pistas caídas (`--buscar`)

Cuando un vídeo ya no existe, es privado o es exclusivo de YouTube Music
Premium, la descarga falla (`yt-dlp terminó con código 1`) y la pista queda
en **failed**. `ytd retry failed --buscar`:

1. construye una búsqueda con el artista de la playlist + el título de la
   pista (`Animals as Leaders An Infinite Regression`);
2. busca los 6 mejores resultados y los puntúa (parecido de título, canal del
   artista, sello, «- Topic»; penaliza covers, clases, recopilaciones,
   intros de 30 s y directos cuando no toca);
3. te muestra los 5 mejores con su confianza y duración para que elijas
   (Enter = el primero, `n` = dejarla como está);
4. re-encola el vídeo elegido conservando el título original para la
   identificación acústica y anota el cambio en `rescatado` (URL vieja y
   nueva, visible en `queue.json`).

Al terminar pregunta si descargar ya las rescatadas. Con `--si` elige el
mejor automáticamente (solo si supera el 35 % de confianza) y descarga sin
preguntar:

```bash
ytd retry failed --buscar         # interactivo, pista a pista
ytd retry failed --buscar --si    # desatendido
ytd retry 12 --buscar             # solo la entrada 12 de la cola
```

Reset completo (empieza de cero, borra todo el registro):

```bash
rm ~/.local/state/ytd/queue.json ~/.local/state/ytd/cache.json \
   ~/.local/state/ytd/library.json
# y si también quieres olvidar la música: rm -rf ~/Música/YTD
```

## 3b. Modo desatendido (`--desatendido`) y revisión humana (`ytd revision`)

Por defecto, cuando la identificación parece dudosa el programa **te
pregunta** — ideal para descargas pequeñas o con presencia. Para playlists
grandes donde nadie va a decidir, el modo desatendido elige siempre la
opción más probable y **no se para**:

```bash
ytd <URL de la playlist> --desatendido   # o  ytd dl --desatendido  (alias: -y / --yes)
```

Cada decisión automática (score de huella bajo, título divergente, sin
match, etc.) queda registrada en `~/.local/state/ytd/revision.json`.
Al terminar, `ytd dl` te avisa:

```bash
ytd revision          # repasa esas pistas una a una con atención humana
ytd revision --yes    # o re-identificarlas todas sin preguntar
```

`ytd revision` usa el mismo motor de corrección que `ytd fix`: recalcula
la huella, propone la mejor vía MusicBrainz (con el fallback por título)
y pregunta antes de mover/retiquetar. Cada fichero corregido sale del
registro automáticamente, así que el registro solo contiene lo que falta.

## 4. Corregir metadatos (`ytd fix`)

Re-identifica o corrige a mano **sin re-descargar** (recalcula la huella,
consulta de nuevo MusicBrainz y mueve el fichero a su sitio):

```bash
# Detecta y re-identifica pistas que no tengan álbum
ytd fix

# Re-identifica TODA la biblioteca (p. ej. tras mejorar el selector)
ytd fix --todo

# ...sin preguntas (modo desatendido)
ytd fix --todo --yes

# Re-identifica un fichero concreto
ytd fix "~/Música/YTD/Death/Human/14 - Together as One (drum & bass).mp3"

# ...o fija los datos a mano:
ytd fix archivo.mp3 --artista "Death" --album "Spiritual Healing" \
     --pista 5 --anio 1990 --titulo "Spiritual Healing" --cover caratula.jpg
```

Todos los parámetros `--artista/--album/--titulo/--pista/--anio/--cover` son
opcionales: lo que no indiques mantiene el valor existente.

Notas sobre `--todo`:

- Fuerza el recálculo de la identificación (borra solo esa parte de la
  caché), pero **conserva las huellas de `dedupe` y las medidas de volumen**
  de `normalizar` — antes se llevaba por delante ambas cachés.
- Las miniaturas de YouTube se obtienen directamente de `i.ytimg.com` sin
  invocar a yt-dlp: la re-identificación completa pasa de horas a minutos.
- **Ojo:** re-identifica todo, incluidas las correcciones hechas a mano con
  `ytd fix --artista/...` o `ytd edit`. Si tienes correcciones manuales que
  quieres conservar, usa `ytd verify` para ver incidencias y `ytd fix` sin
  `--todo`, o revisa el resultado con `ytd revision`/`ytd stats`.

## 5. Verificar la biblioteca (`ytd verify`)

Auditoría de tu biblioteca **sin usar la red** (rápido) o contra MusicBrainz:

```bash
ytd verify                    # estructural: etiquetas faltantes, carátulas,
                              # nombres ≠ etiquetas, duplicados, rutas obsoletas
ytd verify --red              # además: nº de pista/título contra MusicBrainz
ytd verify --fix              # corrige automáticamente lo que puede:
                              #   · borra duplicados idénticos (MD5)
                              #   · re-identifica los ficheros con incidencias
                              #   · limpia entradas obsoletas de library.json
ytd verify --fix --red        # auditoría completa + corrección
```

Los casos que `verify` **no** corrige solo (para que decidas tú):

- «posible duplicado» con audio **distinto**: son dos grabaciones diferentes
  (p. ej. dos tomas live de la misma canción) que acabaron con el mismo
  nombre — decide cuál conservar;
- «sin registro en library.json»: el fichero no guarda el id del vídeo de
  origen (p. ej. descargas manuales);
- falsos positivos de AcoustID mirando el AUDIO real.

Multas de confianza: cuando la huella da un **score bajo** o un título muy
distinto al de YouTube, el programa te pregunta:

```
! Identificación dudosa: título divergente de YouTube (20% de similitud)    huella:  «Spiritual Healing» — Clearlight [Spiritual Healing]
    youtube: «Death - Spiritual Healing»
  ¿Qué hago? [s]aceptar huella  [y]usar título de YouTube  [m]editar a mano  [n]omitir esta pista:
```

- Al añadir la cola con `ytd dl --yes` o `ytd fix --yes`, se acepta sin
  preguntar (útil en descargas nocturnas grandes).
- Configurable con `confirm_low_confidence = true/false` en el config.

## 5b. Duplicados acústicos (`ytd dedupe`)

`verify` detecta los duplicados por nombre; `dedupe` los detecta por
**audio real** (huella acústica completa de cada fichero, comparada bit a
bit con penalización de duración). Solo se comparan pistas con la misma
duración (±2 s): dos tomas live u otras versiones nunca salen marcadas
por error.

```bash
ytd dedupe                    # busca y lista los grupos de copias (sin tocar nada)
ytd dedupe --borrar           # borra los duplicados guardando el canónico
ytd dedupe --borrar --si      # lo mismo sin preguntar grupo a grupo
ytd dedupe Sepultura          # limita el análisis a un artista (subcarpeta)
ytd dedupe --umbral 0.95      # similitud mínima (por defecto 0,98: copias exactas)
```

- El **canónico** de cada grupo es el fichero sin sufijo «(2)»/«(3)…» y de
  menor ruta; los demás se borran junto con su registro en `library.json`.
- Las huellas completas quedan cacheadas: la 2ª pasada es instantánea.
- La primera pasada muestra el avance cada 40 ficheros y **guarda la caché
  cada 40 huellas**: se puede cortar con `Ctrl+C` y relanzar sin perder lo
  ya calculado (aprox. 1 h para 1900 pistas la primera vez).

## 5c. Auditoría de álbumes (`ytd audit`)

Compara cada álbum con su edición de referencia (MusicBrainz y, si falla,
Deezer) y dice qué pistas **faltan de verdad** (no solo huecos de
numeración), qué ficheros son extras de edición, qué versiones extra hay y
qué etiquetas de artista/álbum no cuadran.

```bash
ytd audit                          # audita toda la biblioteca (auto)
ytd audit Opeth                    # solo «Artista / Álbum» que contenga «Opeth»
ytd audit --fuente deezer          # usa Deezer si MusicBrainz da 503
ytd audit --fuente mb              # solo MusicBrainz (más reintentos)
ytd audit --informe auditoria.txt  # guarda el detalle completo en un fichero
ytd audit --limite 10              # prueba rápida con los 10 primeros
ytd audit --refrescar              # ignora la caché (audit.json)
ytd audit --encolar                # busca en YouTube las que falten y las encola
ytd audit --encolar --si           # ídem sin preguntar (mejor resultado ≥50 %)
```

- El cruce es por **nº de pista + título**, tolerante a mayúsculas, tildes,
  «(Live)», «(Remastered)», erratas y palabras juntas («Chemo Therapy» =
  «Chemotherapy»), y a discos múltiples sin `TPOS`.
- «faltantes» = pistas del álbum base que no están. Los **extras de edición**
  (demos, remasters, remixes, instrumentales, directos de una edición deluxe,
  etc.) se separan y no cuentan como hueco; en un disco en directo las pistas
  «live» sí cuentan. Los grupos de 1-2 pistas comparados con una edición de
  ≥4 se marcan como single/outtake, y las ediciones combinadas con directo y
  grupo parcial como dudosas.
- «versiones extra» = mismo título/nº pero **audio distinto** (directos,
  demos, remasters). No son duplicados acústicos: `dedupe` no los borra;
  decide tú si los conservas, los retiquetas o los quitas.
- «match dudoso» = el artista o el álbum de las etiquetas no coincide con la
  fuente (p. ej. `Andreas Steinhöfel / Lateralus` → en realidad es Tool).
  Corrígelo con `ytd edit` antes de encolar nada.
- `--encolar` solo actúa sobre matches fiables (`sim_artista ≥0.5`,
  `sim_album ≥0.6`), evita vídeos que ya estén en la biblioteca o en la cola
  y salta los dudosos. Con `--si` elige el mejor resultado ≥50 %.
- `auto` intenta MusicBrainz con un reintento y cae a Deezer si falla o no
  hay match; `mb` reintenta más y `deezer` va directo. La caché guarda ambas
  fuentes (`artista|álbum` y `deezer:artista|álbum`): la segunda pasada es
  casi instantánea.

## 6. Otros comandos

```bash
ytd config        # muestra los valores actuales y la ruta del config
ytd stats         # salud de la biblioteca de un vistazo (rápido, sin red)
ytd doctor        # comprueba dependencias (yt-dlp, ffmpeg, fpcalc, mutagen), API key
ytd help
```

## 6b. Normalización de volumen (`ytd normalizar`)

Las descargas de YouTube llegan con niveles distintos (masters modernos muy
fuertes, vídeos viejos flojos…). `ytd normalizar` hace la biblioteca sonar
homogénea:

```bash
ytd normalizar                # etiqueta ReplayGain en TODA la biblioteca
ytd normalizar archivo.mp3    # solo un fichero
ytd normalizar --rehacer      # re-codifica aplicando la ganancia (ver abajo)
ytd normalizar --quitar       # borra las etiquetas ReplayGain
ytd normalizar --fuerza       # re-mide aunque ya esté etiquetado
```

**Modo por defecto (etiquetas):** mide el LUFS real de cada pista con
`ffmpeg loudnorm` (pass-1), calcula la ganancia lineal para llevarla a
**-18 LUFS** (estándar ReplayGain, limitada por pico para no clipear) y la
escribe en las etiquetas (RVA2 + TXXX). **Sin pérdida de calidad, reversible**;
tu reproductor aplica el volumen (VLC, foobar2000, Clementine, música de
Android… comprueba el ajuste «ReplayGain» de tu player).

**`--rehacer`:** la ganancia queda fijada en el audio (re-codificación a
320 kbps). Sonará igual en cualquier dispositivo sin soporte del
reproductor — a coste de una segunda generación de compresión MP3.

- Las **descargas nuevas** se etiquetan solas (config `normalizar = true`).
- La medición se guarda en caché: re-ejecutar solo toca lo nuevo.
- Pistas ya al objetivo (±0.2 dB) se omiten con su valor.

## 7. Configuración (`~/.config/ytd/config.toml`)

| Clave              | Descripción                                              |
|--------------------|----------------------------------------------------------|
| `acoustid_api_key` | Clave **de aplicación** de AcoustID (no la personal)     |
| `music_dir`        | Carpeta destino (por defecto `~/Música/YTD`)             |
| `ytdlp_extra`      | Argumentos extra para yt-dlp, p. ej. cookies de navegador |
| `confirm_low_confidence` | Pregunta cuando la identificación parece dudosa    |
| `normalizar`       | ReplayGain automático en descargas nuevas (por defecto true) |
| `normalizar_target`| LUFS objetivo (por defecto `-18`, estándar ReplayGain)   |

Ejemplo con cookies (útil para vídeos con restricción de edad o 18+):

```toml
ytdlp_extra = ["--cookies-from-browser", "firefox"]
```

## 8. Cómo funciona la identificación

1. **Descarga**: yt-dlp extrae el audio y ffmpeg lo convierte a MP3 CBR
   320 kbps en una carpeta temporal.
2. **Huella**: `fpcalc` (Chromaprint) calcula la huella del audio resultante
   (es independiente del bitrate/nombre: identifica por «ADN» acústica).
3. **AcoustID**: la huella se consulta en AcoustID → devuelve una lista de
   grabaciones MusicBrainz candidatas con scores.
4. **Fallback por título**: si AcoustID no encuentra nada, se busca el
   título de YouTube (limpio de «(Live)», «(2022 Remaster)»…) en la base
   de MusicBrainz. Solo se acepta si similitud de título ≥ 50 % y el
   artista cuadra; si el título es ambiguo (varios artistas lo reclaman
   y no conocemos el artista), se pide decisión humana (`ytd edit`) en
   lugar de arriesgar un fichero mal clasificado.
5. **MusicBrainz**: se pregunta por álbum, año, nº de pista. El selector
   aplica reglas de calidad: prefiere la grabación de estudio (no «live»/
   demo), la posición de pista coherente con el tamaño del disco y la
   edición original sobre reediciones/remasterizaciones.
6. **Carátula**: se baja de Cover Art Archive; si no hay, se recurre a la
   miniatura del vídeo original.
7. **Re-etiquetado**: mutagen escribe ID3 (título, artista, álbum, año,
   nº pista, carátula) — el resto del audio se deja intacto.
8. **Biblioteca**: el fichero se mueve a `Artista/Álbum/NN - Título.mp3`
   o `Artista/Título.mp3` si no se identificó el álbum.

Falsos positivos: AcoustID es muy fiable, pero una playlist puede contener
un vídeo cuyo AUDIO no corresponde al título indicado por el uploader. En
ese caso el sistema etiqueta lo que el AUDIO realmente es. Solución:
descarga el tema correcto de otro vídeo (`ytd search "Artista - Tema"`) y
elimina el fichero equivocado.

## 8b. Editor visual de metadatos (`ytd edit`)

Para revisar y corregir un fichero con comodidad (muy útil para los casos que
quedaron «para revisión» en `verify`):

```bash
ytd edit archivo.mp3        # panel con estado actual + sugerencias
ytd edit archivo.mp3 --yes  # aplica directamente la mejor sugerencia
```

```
──────────────────────────────────────────────────────────────────────
  Editor de metadatos — Dream Theater/…/03 - Panic Attack (2).mp3
──────────────────────────────────────────────────────────────────────
  Fichero: Dream Theater/Chaos in Motion 2007–2008/03 - Panic Attack (2).mp3
    Artista: Dream Theater
    Título:  Panic Attack
    Álbum:   Chaos in Motion 2007–2008    Pista: 3   Año: 2008   Carátula: sí
──────────────────────────────────────────────────────────────────────
  Sugerencias (por prioridad):
    [1] Panic Attack — Dream Theater  huella
    [2] Panic Attack — Dream Theater  búsqueda
    ...
  ¿Siguiente paso? [1-N] usar sugerencia · [e]ditar campos · [g]uardar como está · [q]salir:
```

- **Sugerencia 1** = lo que AcoustID reconoce por huella; **2..N** = búsquedas
  en MusicBrainz por título/artista actuales.
- Al elegir una sugerencia se muestran los datos completos (álbum, pista, año,
  carátula) y se pide confirmación antes de mover/retiquetar.
- Si la sugerencia no aporta carátula, se conserva la existente.
- `[e]` permite editar campos a mano (artista, título, álbum, año, pista).
- `[g]` normaliza el fichero (moverlo a su ruta canónica) con las etiquetas
  actuales.

## 9. Solución de problemas

- **«yt-dlp: error: no such option»**: probablemente tu yt-dlp es una
  versión vieja / cambiaron flags. Actualiza: `sudo dnf upgrade yt-dlp`.
- **WARNING de «JavaScript runtime»**: no es fatal; instálale `deno`
  (`sudo dnf install deno`) y desaparece.
- **«MusicBrainz saturado; reintento en Xs»**: normal; el sistema reintentará
  automáticamente (hasta 4 intentos) antes de rendirse.
- **«AcoustID no respondió 400»**:
  - clave inválida/errónea → revisala con `ytd doctor`; usa la clave de
    la APLICACIÓN, no tu clave personal.
  - «Sin coincidencias acústicas»: este upload no tiene match en la base;
    entonces se busca el título de YouTube en MusicBrainz (fallback por
    título, v1.7). Si aún así no se puede (título ambiguo o sin match),
    usa `ytd edit archivo.mp3` y elige la sugerencia correcta del panel.
- **«yt-dlp terminó con código X»**: suelen ser bloqueos de YouTube.
  Usa cookies en el config (`ytdlp_extra = ["--cookies-from-browser", "firefox"]`)
  o actualiza yt-dlp.
- **Nombre mal calculado** (p. ej. «(drum & bass)» en el título):
  ejecuta `ytd fix archivo.mp3` — el selector elige la edición studio.

## 10. Ficheros de estado (dónde vive la memoria)

```
~/.config/ytd/config.toml        # configuración
~/.local/state/ytd/
├── queue.json                   # cola persistente de descargas
├── library.json                 # id de vídeo → fichero MP3 (deduplicación)
├── cache.json                   # caché huella→metadatos (acelera re-fix)
├── revision.json                # pistas resueltas en desatendido, por repasar
└── tmp/                         # temporal de cada descarga
```

---

## Registro de versión rápida

- **v2.3** — `ytd audit`: audita cada álbum contra MusicBrainz o Deezer
  (`--fuente auto|mb|deezer`), con caché en `audit.json`. Cruce tolerante
  (títulos, erratas, multi-disco), separación de extras de edición y
  directos, detección de singles/ediciones combinadas y `--encolar` para
  buscar y encolar solo los huecos reales. Incluye `--informe`, `--limite`
  y `--refrescar`.
- **v2.2.1** — `ytd fix --todo` ya no borra la caché entera: conserva las
  huellas de `dedupe` y las medidas de volumen; las miniaturas se piden
  directamente a `i.ytimg.com` (sin yt-dlp), mucho más rápido.
- **v2.2** — `ytd retry --buscar`: busca en YouTube un sustituto para las
  pistas caídas (vídeo borrado, privado o exclusivo de Music Premium),
  puntúa los resultados, permite elegir o usar `--si`, y re-encola el
  vídeo conservando el título original.
- **v2.1** — `ytd clean --todo`: vacía la cola entera de una vez (hechas +
  pendientes + fallidas) con confirmación o `--si`.
- **v2.0** — `ytd dedupe`: duplicados por huella acústica completa
  (fpcalc full + Hamming bit-a-bit, mismo umbral 0.98 por defecto y
  poda por duración ±2 s); borrado con selección de canónico y limpieza
  de library.json/caché; huellas cacheadas.
- **v1.9** — Normalización de volumen: `ytd normalizar` mide LUFS con
  ffmpeg (loudnorm pass-1) y escribe ReplayGain (RVA2 + TXXX, reversible,
  objetivo -18 LUFS limitado por pico); `--rehacer` re-codifica 320k con
  ganancia fija; `--quitar`/`--fuerza`; descargas nuevas se etiquetan solas
  (`normalizar = true`).
- **v1.8** — Modo desatendido (`--desatendido/-y/--yes` global): resuelve
  dudas automáticamente sin atorarse y registra cada decisión automática
  en `revision.json`; `ytd revision` repasa esas pistas con atención
  humana (o `--yes`). Caché de carátulas inalterada.
- **v1.7** — Fallback inteligente: cuando AcoustID no da match, se busca el
  título de YouTube en MusicBrainz (con limpieza de «(Live)»/«Remaster» y
  validación de título+artista); ambigüedades se dejan para decisión humana.
  Bug corregido: `cleanup_title` mataba «Artista - Título».
- **v1.6** — `ytd stats`: salud de la biblioteca de un vistazo — ficheros,
  tamaño, duración, catálogo, carátulas/álbum/artistas pendientes, duplicados
  en un mismo álbum, álbumes incompletos, estado de cola y registro.
- **v1.5** — `ytd edit`: editor visual interactivo de metadatos con
  sugerencias (huella AcoustID + búsqueda MusicBrainz), preview antes de
  aplicar, conservación de carátula y campo año en la edición manual.
- **v1.4** — `ytd verify` (auditoría sin red y `--red` contra MusicBrainz,
  `--fix` con deduplicación por MD5), puerta de confianza interactiva para
  identificaciones dudosas (`confirm_low_confidence`, `--yes`).
- **v1.3** — Selector multi-candidato studio/original, `ytd fix` (auto, `--todo`,
  manual), reintentos MusicBrainz, cache por huella, `~/Música/YTD` XDG.
- **v1.2** — Fix AcoustID POST, scorers MusicBrainz (media/tracks), README.
- **v1.1** — Cola persistente, dedupe, subcomandos, `doctor`.
- **v1.0** — Descarga + MP3 320k + tagging básico.
