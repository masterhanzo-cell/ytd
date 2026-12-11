# Progress — ytd (descargador de música desde YouTube)

Registro de desarrollo del CLI `/home/antonio/Nextcloud/YTD/ytd.py`.

---

## 2026-11-04 — Sesión 2: publicación en GitHub + hito «confianza» y «verify»

### Publicado en GitHub
- ✅ Repo público: https://github.com/masterhanzo-cell/ytd (rama `main`,
  gh CLI autenticado en el equipo del usuario).
- ✅ `.gitignore` (excluye estado local, cache, y notas antiguas solo locales).
- ✅ Commits iniciales: código, README revisado y progress.md.

### v1.4 — Puerta de confianza (identificaciones dudosas) [hito 1]
- ✅ `evalua_confianza()`: marca como dudosa cuando el score de AcoustID
  < 0.5 o el título de la huella diverge del de YouTube (Jaccard sobre
  tokens normalizados < 35%).
- ✅ `decide_meta()` con prompt interactivo: `[s]aceptar huella`
  `[y]usar título de YouTube` `[m]editar a mano` (artista/título/álbum/nº
  con valores por defecto) `[n]omitir` (≈ dejan la pista pendiente).
- ✅ Respeta `confirm_low_confidence` del config y flujos no interactivos:
  en `ytd dl --yes` / `ytd fix --yes` / `ytd verify --fix --yes` se auto-acepta.
- ✅ El flujo `fix` mapea `[y]` → «dejar las etiquetas actuales» (sin movimiento).
- ⚠️ Pendiente de ejercicio real con prompts (por ahora se ha usado --yes;
  el camino interactivo está compilado y probado estructuralmente).

### v1.4 — `ytd verify` (auditoría de biblioteca) [hito 2]
- ✅ Sin red: comprueba etiquetas ID3 faltantes (artista/título/álbum),
  carátulas, nombre ⇒ etiquetas (con tolerancia de sufijos «(2)» al detectar
  duplicado vs renombrado), ficheros fuera de su carpeta de álbum (álbumes
  autotitulados incluidos), ficheiros sin registro en `library.json` y entradas
  huérfanas de `library.json`.
- ✅ `--red`: agrupa por artista+álbum, consulta el release en MusicBrainz y
  confronta nº de pista vs título (matches por similitud). Con reintentos
  503/429 generales (`_mb_get_retry`).
- ✅ `--fix`: dos fases —
  1. deduplicación: borra los duplicados **idénticos** (comparación MD5) y
     reasigna las rutas de `library.json` a la copia canónica;
  2. loop `fix_auto_one` (huella + MusicBrainz + retag + move) sobre el resto,
     incluyendo las incidencias encontradas por `--red`.
- ✅ Cambio en el flujo fix que da un resultado visible importantes:
  `fix_auto_one` usa la miniatura de YouTube como respaldo de carátula
  buscando la URL desde `library.json`/`queue.json` (antes el fix dejaba sin
  carátula los match sin cover art en CAA).

### Auditoría real resultante (muestra del resultado en mi biblioteca — 394 ficheros)
- ✅ Casos «(2)» de Dream Theater resultaron ser **tomás distintas de live**
  (fingerprints diferentes): verify los dej función «para revisión» por diseño
  (correcto: MD5 divergía; solo eran duplicados a niveles «byte»).
- ✅ Las carátulas faltantes (Symbolic, bonus de SBG…) quedaron pendientes y
  se resolvieron con que ai hija. Tras el `--fix`: 31 → 11 incidencias.
- ℹ️ Restante (decisiones del usuario): 3 pistas DT sin match acústico,
  «posible duplicado» de tomas live distintas (sale bien conservar), y el caso
  Clearlight/Spiritual Healing (dos listings de YouTube cuyos AUDIO real no
  corresponde al título — el fingerprint responde honesto a lo que suena).

### Ideas para siguientes versiones
- [ ] Confirmación interactiva cuando el score de AcoustID sea bajo ✓ (hecho v1.4)
- [ ] `ytd repair-only-tags` (retag sin re-consulta API).
- [ ] Modo `--dry-run`.
- [ ] Fallback a servidores Invidious/Piped si YouTube bloquea.
- [ ] Respaldos del título de YouTube → búsqueda MusicBrainz cuando AcoustID no
       vuelve con match (los «Artista desconocido»).
- [ ] `ytd dedupe` interactiva por huella (candidato: los «(2)» DT).

---

## 2026-11-03 — Sesión 1: versión base + puesta a punto identificación

### Construcción inicial (v1.0 → v1.1)
- ✅ CLI completa contra `yt-dlp` + `ffmpeg`: MP3 **CBR 320 kbps**.
- ✅ **Cola persistente** en `~/.local/state/ytd/queue.json`; enlaces de video
  o de playlist; soporte YouTube Music; `Ctrl+C` seguro (el progreso se guarda).
- ✅ Subcomandos: `add`, `dl`, `queue`, `retry <n>` / `retry failed`,
  `search "texto"` (top-5 con elección interactiva), `clean`, `config`,
  `doctor`, `help`.
- ✅ Deduplicación por id de vídeo (`library.json`); si la biblioteca ya
  tiene un id y el fichero existe, se salta la descarga.
- ✅ Etiquetado ID3 completo con `mutagen` (título, artista, álbum, año,
  nº pista, carátula APIC), v2.3 para máxima compatibilidad.
- ✅ Carátulas: Cover Art Archive → fallback miniatura de YouTube.
- ✅ Config en `~/.config/ytd/config.toml` (creada automáticamente), con
  `acoustid_api_key`, `music_dir`, `ytdlp_extra`.
- ✅ `doctor`: comprueba yt-dlp/ffmpeg/fpcalc/mutagen/clave API + música dir.

### Puesta a punto del sistema de identificación
- ✅ *(bug)* `yt-dlp: no such option: --discard-warnings` → quitado el flag.
- ✅ *(bug)* AcoustID por GET → **POST** (las huellas son largas; la API
  oficial lo recomienda). Petición validada sin errores.
- ✅ *(aclaración)* La API key de **aplicación** (https://acoustid.org/new-application)
  es distinta de la clave **personal** de la cuenta de AcoustID; el doctor
  se reescribió para validarla con un mini-lookup real (`invalid API key`
  vs `invalid fingerprint` como discriminante).
- ✅ *(bug)* Respuestas de AcoustID: el campo es **`recordings`** (plural);
  se leía `recording` → ahora la identificación devuelve matches correctos.
- ✅ *(bug)* MusicBrainz con `fmt=json`: el release trae `media[].tracks[]`
  (no `medium-list`/`track-list`); `select_release` reescrito acorde.
- ✅ *(bug)* `library.json` nunca se escribía al terminar cada track; ahora se
  persiste a cada éxito y se re-encolan automáticamente las pistas marcadas
  `done` cuyo fichero ya no existe (biblioteca borrada a mano).
- ✅ `music_dir` ajustado al XDG real (`~/Música/YTD`, no `~/Music/YTD`).
- ✅ Reintentos automáticos ante MusicBrainz **503/429/5xx**
  (3 reintentos con backoff: 3s/6s/9s) — verificado en playlists grandes.

### Selector de release (núcleo de la detección de álbum)
- ✅ Múltiples grabaciones candidatas por huella de AcoustID (antes solo
  la primera, a veces versiones «live»/demo emparejadas por error).
- ✅ Preferencia: **estudio > live** (filtra títulos con «(live…», «rehearsal»,
  «(demo…», «MTV», «session»), posición de pista **coherente con el
  tamaño del disco** (`pos ≤ track-count`), y **edición original > reedición**
  (desempate por fecha más antigua).
- ✅ *Verificación empírica*: tracklists de MusicBrainz comparados a mano
  (Leprosy 1988 8 pistas, SBG 1987 10+bonus, Spiritual Healing 8, Human 8,
  Symbolic 9, TSOP 9+bonus): la biblioteca resultante casa al 100% con el
  orden oficial; se corrigieron los residuos («22 - Pull the Plug» → 05,
  «01 - Open Casket» → 06, «14/15 - Together as One/Secret Face» → 03/04
  y el resto «(drum & bass)» desapareció).

### Nuevo comando `ytd fix` (reparación sin re-descargar)
- ✅ `ytd fix` → re-identifica las pistas **sin álbum** (huella nueva +
  MusicBrainz + retag + move).
- ✅ `ytd fix --todo` → re-identifica TODA la biblioteca (limpia también el
  cache de huellas para recalcular con el selector actual).
- ✅ `ytd fix <file.mp3>` → fichero concreto, siempre re-identifica.
- ✅ Corrección manual: `--artista --album --titulo --pista --anio --cover`
  (lo omitido mantiene el valor previo; `--cover` acepta cualquier JPG/PNG).
- ✅ Mueve el fichero a su destino final y actualiza `library.json`.
- ✅ *(bug fix)* suffix «(2)» cuando el fichero fuente ya ocupaba el nombre
  destino (`final_path(..., src=...)`).

### Hallazgo interesante
- ℹ️ La playlist «Death - Discography» tenía **un vídeo mal etiquetado por
  el uploader** («Spiritual Healing» con el audio de «Without Words» de
  Clearlight). AcoustID score 0.967 → el audio real se identificó con éxito;
  el sistema creó la carpeta Clearlight correspondiente. Para resolver del
  lado del usuario: pillar el audio correcto de otro vídeo
  (`ytd search "Death - Spiritual Healing"`) y borrar el fichero del falso positivo.

### Resultado final de la prueba real
```
~/Música/YTD/Death/...          63 pistas (discografía completa, numeradas y con carátulas)
  Scream Bloody Gore/…          12 (10 de LP + 2 bonus)
  Leprosy/…                     8
  Spiritual Healing/…           7 de 8 (falta la homónima: falso positivo en la playlist)
  Human/…                       8
  Individual Thought Patterns/… 10
  Symbolic/…                    9
  The Sound of Perseverance/…   9
Clearlight/…                    1 (audio subido mal por el autor de la playlist)
```

### Ideas para siguientes versiones
- [ ] Confirmación interactiva cuando el score de AcoustID sea bajo
      (< 0.5) o cuando el título de la huella diverge mucho del de YouTube.
- [ ] `ytd repair-only-tags` (retag sin re-consulta API).
- [ ] Modo `--dry-run`.
- [ ] Fallback a servidores Invidious/Piped si YouTube bloquea.

## v1.5 — Editor visual de metadatos (`ytd edit`)

### Qué se añadió
- Subcomando `ytd edit <archivo.mp3>` (+ flag `--yes`): panel interactivo
  con el estado actual del fichero (artista, título, álbum, pista, año,
  carátula) y sugerencias ordenadas por prioridad:
  1. huella acústica (AcoustID, recalculada al vuelo con caché);
  2. búsqueda de grabaciones en MusicBrainz (WS2 search `recording`)
     por título+artista actuales; fallback a solo título.
- Las sugerencias se muestran legibles («Panic Attack — Dream Theater»),
  no como rids crudos.
- Al elegir una sugerencia se recuperan álbum/pista/año/carátula desde
  MusicBrainz (con `select_release` + Cover Art Archive), se muestra una
  **vista previa** completa y se pide confirmación antes de mover/retag.
- Si la sugerencia no trae carátula, **se conserva la existente** (evita
  perder arte al reaplicar).
- `[e]` → edición manual campo a campo (ahora incluye **año**);
  `[g]` → guardar tal cual (normaliza ruta canónica); `[q]` → salir.
- Helpers nuevos: `_truncar`, `_mb_search_recordings`, `_meta_desde_recording`,
  `_apply_meta`, `_estado` (panel).

### Pruebas hechas
- `printf 'q\n' | ytd edit <real>`: panel + sugerencias OK, sin mutación.
- Ciclo completo en sandbox (`/tmp/opencode/testlib`, config local con
  `music_dir` falso): sugerencia huella aplicada → fichero movido a
  `Death/Symbolic/03 - Empty Words.mp3`, ID3 correctos y **APIC sí**
  (carátula conservada). Sandbox borrado.

### Notas
- `ytd edit` funciona sobre cualquier ruta (no solo la biblioteca); el
  destino final siempre se calcula dentro de `music_dir`.
- La sección nueva del README es la 8b (entre «Cómo funciona» y
  «Solución de problemas»).

## v1.6 — `ytd stats` (salud de la biblioteca de un vistazo)

### Qué se añadió
- Subcomando `ytd stats`: escaneo local rápido (sin red) de `music_dir` y
  muestra: nº de MP3, tamaño total, duración total (mutagen MP3), nº de
  artistas/álbumes y per-artistas top.
- Salud de etiquetas: carátulas faltantes, ficheros sin álbum, «Artista
  desconocido», duplicados y numeración con huecos.
- Duplicados en DOS niveles para evitar ruido:
  * **en un mismo álbum** (artista+título repetidos en la misma carpeta) →
    alerta real (casi siempre sufijos «(2)»);
  * «mismo tema en varios discos» → línea informativa (live/compilaciones,
    es normal).
- Álbumes incompletos: nº máximo de pista > nº de ficheros con esa pista
  → lista los números presentes (p. ej. Death/Spiritual Healing 1,2,3,4,6,7,8).
- Cola y registro: pendientes/hechas/fallidas de la cola y entradas
  obsoletas de library.json, con los comandos de corrección sugeridos.
- Helpers: `_bytes_h`, `_duracion_h`, `_duracion_mp3`.

### Prueba real (biblioteca del usuario)
- 538 MP3 · 7.9 GiB · 58 h 18 min · 5 artistas · 60 álbumes.
- Detecta: 2 «Artista desconocido», 43 ficheros duplicados en 21 grupos,
  4 entradas obsoletas, 2 fallidas en cola — coincide con lo conocido.


## v1.7 — Fallback inteligente (título de YouTube → MusicBrainz)

### Qué se añadió
- `_mb_fallback_meta(yt_title)`: cuando AcoustID no da match, busca el tema
  en MusicBrainz (WS2 search `recording`) usando el título de YouTube
  limpio («Sepultura - Territory (Live) (2022 Remaster)» → art «Sepultura»,
  tema «Territory»). Añadido helper `_para_busqueda()`: quita paréntesis
  clasificadores ((Live), (2022 Remaster), [HQ]…) y palabras live/remaster.
- Validación estricta del candidato: título con similitud ≥ 50 % Y artista
  coherente (si había artista en el título). Si no hay artista adivinado y
  varios artistas reclaman el mismo título → ambigüedad → None (seguro).
- Enchufado en DOS flujos:
  * `process_one` (descargas nuevas): antes de caer a «título de YouTube»,
    prueba el fallback; el resultado pasa por `decide_meta` (con --yes /
    config se auto-acepta tras las advertencias).
  * `fix_auto_one` (reparación sin re-descargar): si no hay match de
    huella, recupera el título original de YouTube desde library.json
    (`_yn_titulo_origen`) porque suele incluir el artista, y luego fallback.
- `cmd_edit`: cuando no hay ninguna sugerencia por etiquetas, también
  consulta con el título original de YouTube («búsqueda YT».
- **Bug corregido**: `cleanup_title` borraba «Artista - Título» entero
  (patrón `[-|]` interpretaba el separador como ruido de canal) → la
  similitud del control de confianza quedaba viciada y el fallback no
  conseguía artista/título. Ahora solo limpia «| Canal» y similares.

### Pruebas (caso real: «Artista desconocido/Territory (Live)»)
- Con artista en el título → Sepultura/Territory + álbum + pista + carátula ✔
- Sin artista en el título y 4-6 artistas con «Territory» → None seguro ✔
  (correcto: es un tema repetido en Chaos A.D./Under a Pale Grey Sky/Metal
  Veins; es decisión humana con `ytd edit`)
- Sandbox de fix_auto_one descarta el movimiento si el fallback no cuadra ✔

### Notas
- El prompt de confianza ahora dice «huella:» o «sugerencia:» según origen.

## v1.8 — Modo desatendido con revisión humana posterior

### Motivación (petición del usuario)
En playlist grandes, el prompt de confianza bloquea el proceso cuando no
hay nadie que decida. La solución pide: por defecto interactivo; opción
explícita para desatendido que «escoja la opción más probable, siga
bajando, y al final pase fix con atención humana».

### Qué se añadió
- Flag global `--desatendido` (alias de `-y/--yes`) en `ytd dl`, `ytd <URL>`,
  `ytd add` (y aplica igual a `fix`/`verify --fix`).
- Registro de revisión `~/.local/state/ytd/revision.json`: cada resolución
  automática (score bajo, título divergente, sin match con etiquetas YT)
  Widritas {vid → {title, motivo}} para el pase humano. Helpers
  `_revision_marca`, `_revision_quitar`.
- `decide_meta` marca `meta["_auto"] = motivos` solo en la rama de
  auto-aceptación (no cuando decide el humano).
- `process_one`: quita la marca interna antes de etiquetar; si hubo
  `_auto` llama `_revision_marca(vid, yt_title, …)`; si la identificación
  fue limpia limpia cola cualquier revision previa del vid (re-descargas).
- Subcomando `ytd revision [--yes]`: lista las pistas pendientes con su
  motivo, localiza el fichero vía library.json y ejecuta `fix_auto_one`
  (interactivo, o `--yes`); quita del registro lo resuelto/fichero
  desaparecido. Resumen final con pendientes.
- `process_queue` avisa al terminar: «N pistas quedaron resueltas
  automáticamente → ytd revision».

### Prueba (con mocks, sin red)
- download/acoustid falsos: score 0.15 → auto-aceptación y marca con
  motivos; fichero creado con etiquetas del match; revision.json registra
  {vidmock1 → motivo completo}; `_revision_quitar` lo limpia; comandos
  `ytd revision` y `ytd help` operativos.


## v1.9 — Normalización de volumen (`ytd normalizar`)

### Decisiones (elegidas por el usuario)
- Ambos modos: etiquetas ReplayGain por defecto + re-codificación con
  `--rehacer` para uniformidad en cualquier dispositivo.
- Descargas nuevas: etiqueta ReplayGain automática (config
  `normalizar = true`, objetivo `normalizar_target = -18` LUFS).

### Qué se añadió
- `_medir_lufs(path)` → ffmpeg `loudnorm` pass-1 (decodifica y mide
  LUFS integrado + pico dB; ~2-4 s por MP3).
- `_ganancia_para(i, tp, target)`: ganancia lineal al objetivo, limitada
  por pico (no clipea: gain ≤ -1.0 dB - peak). None si |Δ| < 0.2 dB.
- `_escribir_rgain`: RVA2 (canal 1, desc «track») + TXXX
  REPLAYGAIN_{REFERENCE_LOUDNESS,TRACK_GAIN,TRACK_PEAK} estándar, id3v2.3.
- `_quitar_rgain`, `_tiene_rgain`, `normalizar_etiquetas` (mide+escribe),
  `normalizar_rehacer` (re-encode libmp3lame 320k con `volume=XdB` y
  re-escribe etiquetas existentes vía tag_mp3; NO guarda ReplayGain para
  no aplicar la normalización dos veces).
- `cmd_normalizar`: sobre un archivo o toda la biblioteca; cachea la
  medición en cache.json bajo clave «vol» por ruta (?), respeta ya
  etiquetados (o `--fuerza`), pide confirmación si >5 ficheros (o `--si`),
  reporta por pista «LUFS → +X dB», resumen final con consejo.
- `process_one`: tras tag_mp3, si cfg.normalizar → normalizar_etiquetas
  con aviso de la ganancia aplicada.
- Config: nuevas claves `normalizar`, `normalizar_target` (+DEFAULT_CONFIG,
  cmd_config muestra el estado).

### Bug encontrado por la prueba
- RVA2 de mutagen NO acepta listas en gain/peak (pese a su declaración de
  tipo): pasar floats (`gain=gain_db, peak=10**(tp/20)`).

### Pruebas reales (sandbox con ficheros de la biblioteca)
- Etiquetado: 01 - Symbolic → -9.0 LUFS → -8.96 dB; RVA2 leído
  (-8.9609, peak 1.1844), TXXX coherente.
- Idempotente: 2ª pasada sin --fuerza → «ya tiene ReplayGain».
- --rehacer: re-codifica, RVA2 ausente (correcto: la ganancia se cocinó).
- --quitar limpia todo.


## v2.0 — `ytd dedupe` (duplicados por huella acústica)

### Diseño
- Detección por AUDIO real, no por nombre: `fpcalc_full` huella completa
  (sin -length) + comparación Hamming bit a bit entre enteros de 32 bits
  (`_sim_fp`), con penalización de longitud distinta.
- Poda por duración: solo se comparan pistas con duración ±2 s → las
  tomas live u otras versiones nunca se marcan de error y el O(n²) se
  reduce drásticamente.
- Umbral por defecto 0.98 (copias del mismo master; otra canción da ~0.5).
- Canónico por grupo: sin sufijo «(2)» y menor ruta; el resto se borra
  (con confirmación por grupo salvo --si) junto con su entrada de
  library.json (IMPORTANTÍSIMO: si no, dl re-encolaría el borrado) y se
  purga de las cachés fp/vol.
- Caché de huellas en cache.json clave «fp» {ruta: {fp, dur, size}} con
  invalidación por tamaño; 2ª pasada instantánea.
- Flags: ruta (o toda la biblioteca), --borrar, --si (o -y global),
  --umbral.

### Bugs del camino
- base64 de chromaprint: alfabeto URL-safe SIN padding → urlsafe_b64decode
  (+ relleno explícito). Con b64decode estándar los '-'/'_' se descartaban
  y toda similitud daba 0.0.

### Pruebas (sandbox)
- 4 ficheros: Symbolic + Symbolic (2) + Symbolic (2) en Leprosy + Leprosy:
  1 grupo detectado, canónico correcto «Symbolic.mp3», 2 borrados,
  30.2 MiB liberados, vidB/vidC fuera de lib, caché purgada.
- Copia idéntica → sim 1.0; canción distinta → 0.52 (excluida por duración).
- Sin --borrar: solo reporte, sin prompt.

## v2.0.1 — fix crítico de `dedupe` + incidente documentado

### Bug
- Tras el pulido de etiquetas, la rama de borrado quedó INcondicional:
  el modo solo-reporte borraba los no-canónicos sin confirmación.
- Regresión añadida: en sandbox, modo reporte con grupo real → ningún
  fichero borrado (assert); `--borrar --si` → borra solo el resto.
- Etiquetas honestas por modo: «★ canónico / ≈ copia» en reporte,
  «✔ conserva / ✖ borra» al aplicar.

### Incidente (transparencia)
- La pasada real de Dream Theater (reporte) con el bug borró
  ATTACK…/01 - Perfect Strangers.mp3 (o0KD3jaBxAM) sin confirmar.
- Recuperado al 100%: re-descarga del mismo vídeo (la huella dio
  Perfect Strangers — Dream Theater [ATTACK of the 50ft EAR INFECTION],
  ReplayGain -8.72 dB), fix_manual a la ruta original y registro
  restaurado en library.json. revision.json limpio.
- Aprendizaje: las pasadas de destrucción SIEMPRE deben estar puertas
  por (borrar and (si or confirmed)); la prueba de regresión queda.


### Limpieza real con v2.0.1
- Pasada real DT (--borrar --si): grupo «Perfect Strangers» resuelto según
  decisión del usuario → conserva A Change of Seasons/03, borra ATTACK…/01;
  12.8 MiB liberados, carpeta ATTACK vacía eliminada, entrada lib e ítem
  de cola (o0KD3jaBxAM) depurados.
- Mejora durante la limpieza: cmd_dedupe ahora también remove el ítem
  done de queue.json del fichero borrado (si no, dl lo re-encolaría).

## v2.1 — `ytd clean --todo`
- A petición del usuario (aunque después re-hizo nada): flag `--todo`
  vacía la cola entera con confirmación (o `--si`); `clean` a secas
  sigue quitando solo las «done».
- Probado en sandbox (done+pending+failed → []) y usado en real:
  cola de 1696 entradas → 0.

## v2.2 — `ytd retry --buscar` (rescate de pistas caídas)
- Petición del usuario: si un vídeo ya no existe (error 1) o es exclusivo de
  YouTube Music Premium, que `ytd` busque la pista en YouTube y la re-encole.
- `ytd retry failed --buscar` / `ytd retry N --buscar`:
  - consulta = artista de la playlist (limpiando «discography», «album»…) +
    título de la pista;
  - 6 resultados, puntuados por parecido (Jaccard), canal del artista,
    «- Topic», «official»; penaliza cover/playthrough/lección/reacción/
    recopilatorio/full album, directos no pedidos, intros <60 s y vídeos
    >15 min;
  - descarta candidatos que ya estén en library.json (evita duplicados);
  - interactivo: top 5 con % y duración (Enter = 1, n = dejar como está);
  - `--si`: elige el mejor si ≥35 % y descarga sin preguntar;
  - guarda en el ítem `rescatado = {de, de_vid, titulo}` y conserva el
    título original para la identificación acústica.
- Caso real detectado: 27 de Animals as Leaders + 1 de Bozzio/Levin/Stevens
  fallaban con «This video is only available to Music Premium members»
  (URLs music.youtube.com). El rescate encuentra las versiones normales.
- Probado en sandbox (selección interactiva, `--si`, baja confianza, ya en
  biblioteca, retry clásico intacto) y con búsquedas reales de YouTube.

## v2.2.1 — fix --todo sin destruir cachés + miniaturas rápidas
- Incidente: `ytd fix --todo` hacía `CACHE_FILE.unlink()` y borraba TODA la
  caché (huellas completas de dedupe y medidas de volumen incluidas). Ahora
  solo elimina las claves de identificación y conserva `fp` y `vol`.
- `extract_thumbnail` construye la URL de `i.ytimg.com` a partir del id del
  vídeo (sin `yt-dlp -J`); enrich reintenta con `hqdefault` si no hay
  `maxresdefault`. La re-identificación completa pasa de horas a minutos.
- `--si` aceptado como alias de `--yes` en `fix`, `edit`, `verify` y
  `revision` (antes solo en clean/dedupe/retry/normalizar).
- Probado en sandbox: `fix --todo` conserva fp/vol y borra lo viejo;
  extracción de id para watch/youtu.be/shorts/music.youtube.

## v2.3 — `ytd audit` (faltantes por álbum, extras y etiquetas dudosas)

### Implementación
- `ytd audit [patrón]` cruza cada grupo `Artista/Álbum` de la biblioteca con
  el tracklist de **MusicBrainz** y, si falla, de **Deezer**:
  `--fuente auto|mb|deezer` (`auto` = 1 intento de MB y caída rápida a
  Deezer; `mb` = 4 reintentos; `deezer` = directo).
- Caché en `~/.local/state/ytd/audit.json`: claves `artista|álbum` (MB) y
  `deezer:artista|álbum` (Deezer). `--refrescar` la ignora; se guarda cada
  10 álbumes para poder cortar sin perder trabajo.
- Salida: completos, incompletos con faltantes reales, dudosos (artista,
  álbum, single/outtake, edición combinada), sin match, extras de edición,
  versiones extra, sobrantes, sueltos y carátulas ausentes.
  `--informe` escribe el detalle; `--limite` y `--patron` permiten pruebas.
- `--encolar` busca en YouTube solo los faltantes reales de matches fiables
  (`sim_artista ≥0.5`, `sim_album ≥0.6`), evita vids ya en biblioteca/cola y
  salta dudosos; `--si` elige el mejor resultado ≥50 %.

### Cruce de pistas
- `_norm_titulo`, `_sim_album`, `_tokens_track`, `_sim_track`: tolerancia a
  prefijos, títulos de 1 carácter (`§1`, `H.`), créditos `feat./ft.`,
  mayúsculas, tildes, puntuación y **palabras juntas/erratas**
  (`Chemo Therapy` = `Chemotherapy`, `Necro Morph` = `Necromorph`,
  `Cadeverous` ≈ `Cadaverous`) mediante `difflib` sobre el título compacto.
- `Ka$cade` → `Kascade` (normalización `$`→`s`), `Echoes` =
  `Echoes (RADAR O.S.T)` (comparación sin paréntesis), y discos múltiples
  con posición `disco-pista` (p. ej. `2-03`) sin depender de `TPOS`.
- `_cruza_album` asigna cada pista esperada a su mejor candidata y **no
  consume las demás**: antes, «Parabol» gastaba «Parabola» como versión
  extra y Tool/Lateralus marcaba «Parabola» como faltante. Las pistas
  locales sobrantes se asocian después a la esperada más parecida (versión
  extra) o quedan como fuera de edición.

### Clasificación de extras
- `_BONUS_RE` / `_es_bonus`: demos, remasters, remixes, instrumentales,
  versiones, ediciones, directos de edición deluxe, sesiones, tomas,
  «re-recorded», pistas de batería/ritmo, karaoke, acústico, orquestal,
  O.S.T, «unreleased», «jam», «original», etc.
- `_es_live_album`: en un disco en directo las pistas «live» son el álbum,
  no extras.
- Grupos de 1-2 pistas contra ediciones de ≥4 → dudosos «single/outtake».
- Ediciones combinadas (`&`/`/`) con directo y grupo local <50 % → dudosos
  «combinado» (evita contar como faltantes un duplicado parcial, p. ej.
  Kamelot *Poetry for the Poisoned & Live From Wacken*).
- Ediciones combinadas sin directo: las pistas más allá del último número
  local se consideran bonus (p. ej. *Morbid Visions / Bestial Devastation*).
- Álbum instrumental: «Instrumental» en el título no convierte sus pistas en
  bonus (TesseracT *One (instrumental)*).

### Auditoría real (Deezer, 233 álbumes)
- **134 completos · 39 incompletos · 42 dudosos · 18 sin match**.
- **94 faltantes reales · 108 extras de edición · 285 versiones extra ·
  45 fuera de edición · 5 sueltos/sin identificar · 288 carátulas ausentes**.
  (Evolución: 120/53/128 antes de *Weightless*; 121/52/119 tras descargar
  sus 9 pistas; 124/49/111 tras corregir el cruce; 128/45/104 tras
  reetiquetar 7 ficheros; 131/42/99 tras las correcciones adicionales de
  dudosos; 134/39/94 tras mover 4 sueltos y retag 2 pistas.)
- Casos grandes: Sepultura/*The Roots of Sepultura* 15 (las pistas están en
  *Roots*), Dream Theater/*Live Scenes From New York* 13 (directo; hay un
  duplicado parcial en *Metropolis 2000*), Meshuggah/*Chaosphere Reloaded*
  8 (las pistas base están en *Chaosphere*), Tool/*Ænima* 5, TesseracT/
  *War of Being (instrumentals)* 5. Animals as Leaders/*Weightless* ya está
  completa (12/12).
- Falsos positivos corregidos: *Leprosy* deluxe, *Six Degrees*, *The Last
  Will and Testament*, *Ka$cade*, *Chemotherapy*, *Necromorph*,
  *Changing Perspectives*, *Cadaverous Mastication*, *Morbid Visions*,
  *Parabol/Parabola*.
- Etiquetas cruzadas detectadas y corregidas (7): `Abominant/The Negation`
  → Decapitated (`Sensual Sickness`), `Andreas Steinhöfel/Lateralus` → Tool
  (`Disposition`), `Clearlight/Spiritual Healing` → Death (`Spiritual
  Healing`), `Pete Seeger/Ænima` y `Sounds of Blackness/Ænima` → Tool
  (`Cesaro Summability`, `Intermission`), `The Rebel/10,000 Days` y
  `Tool/Vicarious` → Tool/*10,000 Days* (`The Pot`, `Vicarious`). Resultado:
  Tool/*10,000 Days*, *Lateralus*, Death/*Spiritual Healing* y
  Decapitated/*The Negation* completos; Tool/*Ænima* baja de 8 a 6.
  Movimientos hechos con `ytd fix --artista/--album/--pista`; copia de
  seguridad en `/tmp/opencode/fix_tags_backup.tgz`.
- Correcciones adicionales tras revisar los dudosos con AcoustID (8 grupos):
  - `Deicide/Türkisch` → Deicide/*Insineratehymn* (`Bible Basher`, 2 copias;
    AcoustID; el título «Türkisch» era un señuelo).
  - `Deicide/Vol 4` → Deicide/*Legion* (`Dead but Dreaming`, 2 copias;
    AcoustID; no era Black Sabbath/*Vol. 4*).
  - `Deicide/Chop Your Own Head Off` → Deicide/*The Stench of Redemption*
    (`Homage for Satan` + `Homage for Satan (666 mix)`; la compilación
    Various Artists se vacía).
  - `Tool/Soulville` → Tool/*Ænima* (`Eulogy`; AcoustID; no era Ben Webster).
  - `Parallel or 90 Degrees/A Change of Seasons` → Parallel or 90 Degrees/
    *The Corner of My Room* (`The Media Pirates`; no era Dream Theater).
  - `Holy Dragons/Karma` → Holy Dragons/*Judgement Day* (`Kamelot`; no era
    Kamelot/*Karma*).
  - `Tool/Undertow Outtakes` → Tool/*Undertow* (`4°`).
  - `TesseracT/The Art of Sysyphus, Vol. 72`: título `Off Matter-Resist`
    → `Of Matter – Resist`.
  Resultado: Deicide/*Insineratehymn*, *Legion* y *The Stench of Redemption*
  completos; Tool/*Ænima* pasa de 6 a 5 faltantes y *Undertow* de 2 a 1;
  Tool/*Undertow* solo pierde `Intolerance`. Copia de seguridad en
  `/tmp/opencode/fix_tags_backup2/`.
- Dudosos que **no** se tocaron porque AcoustID confirma que son correctos:
  `Amon/Sacrificial` y `Amon/Feasting the Beast` (demos históricos de Amon,
  no la compilación Deicide), `R.A.V.A.G.E./Piece of Time` (demo de
  R.A.V.A.G.E., no el álbum de Atheist), `Caroline Hall/Ivory Tower`,
  `Decapitated/The Eye of Horus`, los tributos de Opeth, etc. Los avisos de
  Deezer son falsos positivos por títulos genéricos.
- 80 de los 104 faltantes originales tenían un posible fichero local en
  otro álbum (etiqueta/folder equivocado) y 25 ya estaban en la cola (todas
  hechas, bajo otro álbum/versión). Tras las correcciones quedan 94
  faltantes; antes de descargar, revisar el contexto: muchos se arreglan
  moviendo/reetiquetando.
- TSV regenerados en `~/Música` (`auditoria_faltantes.tsv`,
  `auditoria_faltantes_contexto.tsv`, `auditoria_dudosos.tsv`,
  `auditoria_bonus.tsv`, `auditoria_versiones.tsv`,
  `auditoria_sobrantes.tsv`, `auditoria_sin_match.tsv`) e informe
  `auditoria.txt`. `library.json` limpio: 10 entradas obsoletas eliminadas
  (2232 vídeos).
- Sueltos rescatados (4): `Artista desconocido/Invincible.mp3` → Tool/
  *Fear Inoculum* (04), `Eunoe (Intro) (2021 Remaster).mp3` → Sepultura/
  *Dante XXI* (12), `Territory (Live) (2022 Remaster).mp3` → Sepultura/
  *Live in São Paulo* (14), `About to Crash.mp3` → Dream Theater/*Six
  Degrees of Inner Turbulence* (07). Retags: `About to Crash (reprise)`
  → pista 12 `About to Crash (Reprise)`; Kamelot/*One Cold Winter’s Night*
  `Elizabeth, Parts I–III` → pista 13 `Elizabeth (Part I, II & III)`.
  Resultado: *Fear Inoculum* solo pierde `Culling Voices`; *Dante XXI*,
  *Live in São Paulo* y *One Cold Winter’s Night* completos; *Six Degrees*
  solo pierde `I. Overture`.
- Cola preparada con 26 pistas reales (`queue.json`, `origen: auditoria`):
  Tool/*Ænima* (5), Sepultura/*Against* (4), Sepultura/*Sepulquarta* (2),
  Meshuggah (4), Kamelot (3), Deicide (2), Dream Theater/*Octavarium*,
  Decapitated/*Blood Mantra*, Opeth/*Heritage* y Sepultura/*Chaos A.D.*
  (`Chaos B.C.`). Se excluyeron los artefactos de edición (*The Roots of
  Sepultura*, *Live Scenes From New York*, *Chaosphere Reloaded*,
  instrumentales de TesseracT), los duplicados que ya están en otro álbum
  (p. ej. `Spheres of Madness`, `Blessed`, `Wither`, `Ritual`, `The Curse`,
  `Dead Embryonic Cells`, `A Hora…`, covers de Opeth) y los que no tienen
  fuente individual fiable (`I. Overture`, `Kill the Christian(s)` en
  directo, `One Day` / `We Are Not Separate` en directo). Copia de
  `queue.json` en `/tmp/opencode/queue_backup_*.json`.
- `dedupe` real: 0 duplicados acústicos; las «versiones extra» son audio
  distinto (directos, remixes, demos), no copias exactas.

### yt-dlp y fallos de descarga
- yt-dlp del sistema `2026.08.19` no resolvía el desafío `n`/SABR; el error
  de las 14 fallidas era `yt-dlp terminó con código 1`.
- Instalado a nivel usuario `yt-dlp 2026.12.6` + `yt-dlp-ejs 0.9.0` en
  `~/.local` (el `~/.local/bin/yt-dlp` tiene prioridad sobre `/usr/bin`).
  Causa: EJS 0.8.0 incompatible con deno 2.9.5. Probado con
  `Wp7vOztu0xQ` (Somnarium): descarga correcta.
- Las 14 fallidas: 9 son *Weightless* (faltantes reales) y 5 son del
  álbum autotitulado (ya presentes en la biblioteca; serían duplicados).
  Reintentadas las 9 de *Weightless* con `ytd dl --desatendido`: 9/9
  descargadas, ReplayGain aplicado y álbum completo (12/12). Las 5 del
  autotitulado se dejan como están para no duplicar.

### Pruebas
- `python3 -m py_compile ytd.py` y auditoría completa repetida varias veces
  con caché Deezer (~23 s), más TSV de faltantes/dudosos/bonus/versiones/
  sobrantes/sin match y contexto (fichero local/cola) en `~/Música`.
- Reintento real de las 9 pistas de *Weightless*: 9/9 descargadas y
  auditadas como álbum completo. La biblioteca pasa a 2322 MP3.
- Reetiquetado real de 7 ficheros con `ytd fix`: 4 álbumes pasan a completos
  y la auditoría final queda en 238 álbumes (128 completos, 45 incompletos,
  104 faltantes, 47 dudosos).
- MusicBrainz siguió devolviendo 503 intermitentes; Deezer fue la fuente
  estable. Reauditar con `--fuente mb` cuando vuelva el servicio.

### Cierre de la biblioteca (2026-12-09)
- Auditoría final con Deezer: **231 álbumes · 173 completos · 0 incompletos ·
  42 dudosos · 16 sin match · 0 pistas faltantes**. Extras: 104 de edición,
  287 versiones extra y 42 fuera de edición; carátulas ausentes: 46.
- Los 68 faltantes iniciales se resolvieron con copias/relabel de duplicados
  exactos (49 pistas), extracción de directos sin pista individual y
  descargas puntuales:
  - *Live Scenes From New York*: 11 pistas copiadas de *Metropolis 2000* y
    `Regression`/`Erotomania` reetiquetadas a 1-01 y 3-01.
  - *The Roots of Sepultura* (15), *Chaosphere Reloaded* (8), *Rare Trax*
    (2), *The True Human Design*, *Contradictions Collapse*, *Nihility*,
    *Winds of Creation*, *Black Clouds*, *Arise*, *Beneath the Remains*,
    *Morbid Visions*, *My Arms*, *One (instrumental)* Nascent/Acceptance y
    *Live Scenes* completados con copias.
  - *The Expedition*: `Expedition`, `One Day` y `We Are Not Separate`
    copiados de *Siége Perilous*/*Dominion* (los dos últimos son estudio en
    esa edición; el grupo local ya usaba duraciones de estudio).
  - *Opeth/In Cauda Venenum*: descargadas las tres versiones inglesas
    (`Garden of Earthly Delights`, `Dignity`, `Next of Kin`).
  - *TesseracT/War of Being (instrumentals)*: descargados los 5 temas que
    faltaban del canal oficial; *One (instrumental)*: `Epiphany` extraído
    del vinilo instrumental (versión de 89 s, no la de 107 s del álbum de
    2011) y `Nascent` vocal copiado del álbum *One* para el single.
  - *Meshuggah/Rare Trax*: `Cadaverous Mastication (2001)` descargado del
    canal oficial.
  - *Deicide/Once Upon the Cross*: `Kill the Christian` extraído del
    capítulo 620–797 s del álbum completo. Para *Doomsday L.A.* y *When
    London Burns* se usó una versión en directo de `Kill the Christians`
    (Vosselaar), no la toma exacta de cada DVD.
  - *Dream Theater/Six Degrees*: `I. Overture` extraído del vídeo conjunto
    (0–410 s). *Kairos*: el tema 15 se reetiquetó como `4648` (Deezer
    publica ahí el medley de 502 s). *Lamentations*: `Ending Credits`
    movido a la pista 8; *Donington '96* unificado con el grupo del
    apóstrofo tipográfico.
- `_cruza_album` pasó de recorrer los temas esperados en orden a una
  asignación global por puntuación. Así una versión parecida ya no consume
  la pista exacta de otro tema; se corrigió el falso positivo de
  *The True Human Design*.
- `library.json`: 28 entradas obsoletas eliminadas y 113 ficheros locales
  registrados; queda con 2414 entradas para 2414 MP3. Se movió a
  `~/Música/_duplicados_fuera/` una copia instrumental de `War of Being
  (2)` que estaba dentro del álbum vocal.
- Carátulas: 261 ficheros de 34 álbumes con match Deezer fiable recibieron
  portada (de 307 a 46 ausentes). No se tocaron los grupos sin match fiable.
- `ytd dedupe` (sin `--borrar`) detectó 62 grupos de copias acústicas, casi
  todos duplicados de edición intencionados; el informe quedó en
  `~/Música/duplicados_acusticos.txt`. No se borró ningún fichero.
- Pendiente/esperado: los 42 dudosos y 16 sin match son en su mayoría
  compilaciones, singles, bootlegs o ediciones con títulos genéricos; los
  avisos de Deezer son falsos positivos. Quedan 46 carátulas, sobre todo
  *The Roots of Sepultura* (Deezer la confunde con *Roots*), *Dead
  Embryonic Cells / Get In Line*, *Ten Years After/Essential* y bootlegs.
- No se borraron los duplicados acústicos intencionados de las ediciones
  (*Roots*/*The Roots of Sepultura*, *Chaosphere*/*Chaosphere Reloaded*,
  *Live Scenes*/*Metropolis 2000*, etc.): `verify` los marca como «posible
  duplicado», pero son necesarios para que cada edición esté completa. No
  ejecutar `verify --fix` ni `dedupe --borrar` sin revisar antes.

### Limpieza de pistas repetidas (2026-12-11)
- Ejecutado el plan dry-run de 79 álbumes con acciones sobre ficheros reales:
  **281 movimientos** a `~/Música/_duplicados_fuera/` y reetiquetado/
  renumeración de las pistas conservadas. No se borró ningún fichero.
- Tras el primer pase se detectaron y corrigieron 6 copias exactas más
  (Meshuggah *Destroy Erase Improve* y *Chaosphere Reloaded*, Opeth
  *In Cauda Venenum*). Total movido en esta limpieza: **287 ficheros**
  (3,3 GiB; 288 contando el traslado previo de *War of Being (2)*).
- Se normalizaron `TIT2`, `TRCK`, `TPOS`, `TALB`, `TPE1` y `TPE2`, y se
  renombraron los ficheros para que el nombre coincida con las etiquetas
  (discos múltiples con prefijo `1-01`, `2-01`). `library.json` quedó con
  2127 entradas, 0 obsoletas y títulos sincronizados con el ID3.
- Casos destacados: *Arise* (13 pistas, `Intro (Arise Sessions)` y
  `Desperate Cry (Scott Burns Mix)`), *Roots* (bonus `Mine`, `War`,
  `Kaiowas (live)`), *Breaking the Fourth Wall* (2 CD con `TPOS` 1/2),
  *Under a Pale Grey Sky* (28 pistas), *TesseracT/One* (11 pistas + 4
  versiones alternativas), *Destroy Erase Improve* (12 pistas).
- Comprobación propia: **0 posiciones repetidas** y **0 copias exactas**
  (título completo + duración ±2,5 s) en toda la biblioteca.
- Auditoría posterior con Deezer: **231 álbumes · 173 completos · 0
  incompletos · 43 dudosos · 15 sin match · 0 pistas faltantes**;
  102 extras de edición, 1 versión extra, 42 fuera de edición y 5 carátulas
  ausentes. Biblioteca: **2127 MP3 · 25,5 GiB · 190 h 57 min · 25 artistas**.
- Carátulas: 40 añadidas tras la limpieza (Dream Theater, Devil Doll,
  *The Roots of Sepultura*, Opeth, *Dead Embryonic Cells / Get In Line*).
  Quedan 5 sin fuente fiable: *Sacrilegium* (hidden track), *Attitude*,
  *Ten Years After/Essential*, el directo de Tool de 1993 y *Ænima (Demo)*.
- Informe de movimientos para revisión: `~/Música/duplicados_movidos.tsv`
  (287 filas). Rollbacks completos en
  `/tmp/opencode/ytd_cleanup/rollback-*.json`. De los 287 movimientos, 213
  eran copias con diferencia ≤2 s; 34 con diferencia >5 s son versiones
  alternativas/remaster conservadas en el respaldo, no restauradas
  automáticamente.
- `ytd stats` sigue avisando de 21 temas con el mismo título pero duración
  distinta (versiones alternativas legítimas) y de 58 álbumes con huecos de
  numeración; la auditoría no cuenta faltantes reales.
