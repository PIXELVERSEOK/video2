# video2 — 10 Trucos de Windows (video de YouTube)

## Auditoría del repositorio

| Elemento | Detalle |
|---|---|
| Guion | `subtitulos_v4.srt` — 243 subtítulos, 8:45 de duración. Guion en español sobre **10 trucos y ajustes de Windows** (animaciones, programas de inicio, publicidad, portapapeles, modo de juego/GPU, bloatware, almacenamiento, pantalla congelada, DNS sobre HTTPS y telemetría). |
| Imágenes | 45 archivos JPG (2752×1536, 16:9). Las imágenes **`truco1.jpg` … `truco10.jpg`** son las visualizaciones principales de cada truco; el resto son renders alternativos/duplicados (variantes Gemini y archivos con sufijos `(2)`, `0X`, etc.) utilizados como planos B. |
| README | Vacío (`# video2`). |

## Video generado

**`10_trucos_windows.mp4`** — 8:44 · 1920×1080 · 30 fps · H.264 High · audio AAC · -14 LUFS (versión de máxima calidad, ~223 MB, disponible en el workspace).

**`10_trucos_windows_github.mp4`** — copia para descargar directamente desde GitHub (~93 MB). GitHub limita los archivos de repositorio a 100 MB, por lo que esta copia fue re-codificada en 2 pases a 1380 kb/s (1080p, 30 fps) — buena calidad y tamaño acorde. El original de máxima calidad queda en el workspace.

Método de edición (pipeline reproducible en `.build/`):

1. **Ken Burns** en todos los planos (zoom in/out y paneos L→R / R→L alternados).
2. **Plano B por truco**: cada truco usa su imagen principal + un plano secundario con corte duro, para ritmo de edición.
3. **Transiciones xfade** (diseksio de 0,5 s) entre intro, hook, los 10 segmentos de truco y el cierre.
4. **Banners animados** «TRUCO N + nombre» arriba a la izquierda al abrir cada sección (desvanecido de entrada/salida).
5. **Subtítulos quemados** estilo ASS (DejaVu Sans Bold, borde + sombra, tercio inferior), sincronizados con el guion original y compensados por las transiciones.
6. **Tarjeta de título** de apertura y **tarjeta de cierre** (CTA: like/suscribirse) diseñadas con PIL.
7. **Musica de fondo** generada (120 BPM, progresión Am–F–C–G) y normalizada a -14 LUFS.
8. **Grading**: contraste/saturación suave + viñeta para unificar el look.

### Archivos del pipeline (en `.build/`)

- `make_assets.py` — tarjetas de intro/cierre y banners de cada truco.
- `make_ass.py` — convierte `subtitulos_v4.srt` a ASS estilizado (con offset por segmento).
- `make_music.py` — genera la musica de fondo (`music.wav`).
- `build_video.py` — arma y ejecuta la linea de ffmpeg (`-filter_complex`).
