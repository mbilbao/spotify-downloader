# Instrucciones para ejecutar spotDL

## Problema resuelto ✅

El proyecto ahora está configurado correctamente con todas las dependencias instaladas.

## Formas de ejecutar el proyecto

### Opción 1: Usar el script helper (Más fácil) 🎯

```bash
./run.sh --help
./run.sh download "URL de Spotify"
./run.sh web
```

### Opción 2: Usar `uv run` (Recomendado)

```bash
# Asegurar que uv está en el PATH
export PATH="$HOME/.local/bin:$PATH"

# Ejecutar spotdl
uv run spotdl --help
uv run spotdl download "URL de Spotify"
uv run spotdl web
```

### Opción 3: Activar el entorno virtual manualmente

```bash
# Activar el entorno virtual
source .venv/bin/activate

# Ahora puedes usar python3 directamente
python3 -m spotdl --help
python3 -m spotdl download "URL de Spotify"
python3 -m spotdl web

# O usar spotdl directamente
spotdl --help
spotdl download "URL de Spotify"
spotdl web

# Cuando termines, desactivar el entorno virtual
deactivate
```

### Opción 4: Agregar alias permanente a tu shell

Agrega esto a tu `~/.zshrc`:

```bash
# spotDL helper
alias spotdl-run='cd /Users/cr7/Workspace/spotify-downloader && export PATH="$HOME/.local/bin:$PATH" && source .venv/bin/activate && spotdl'
```

Luego ejecuta:
```bash
source ~/.zshrc
```

Y podrás usar:
```bash
spotdl-run --help
spotdl-run download "URL de Spotify"
```

## Ejemplos de uso

```bash
# Descargar una canción (usa YouTube Music por defecto)
# Los archivos se guardan en la carpeta mp3/
./run.sh download "https://open.spotify.com/track/..."

# Descargar una playlist usando YouTube normal (más estable)
# IMPORTANTE: --audio debe ir DESPUÉS de la URL
# Los archivos se guardan en mp3/Nombre de la Playlist/ con formato: mp3/Playlist/001 - Artista - Canción.mp3
./run.sh download "https://open.spotify.com/playlist/..." --audio youtube --dont-filter-results

# Descargar con múltiples proveedores (fallback automático)
./run.sh download "URL" --audio youtube-music youtube --dont-filter-results

# Iniciar la interfaz web (se abre en http://localhost:8800)
./run.sh web

# Ver todas las opciones disponibles
./run.sh --help
```

## Configuración automática

El script `run.sh` incluye configuración automática:

- **Carpeta de salida**: Todos los archivos se guardan en `mp3/`
- **Subcarpeta por playlist**: Se crea una subcarpeta con el nombre de la playlist dentro de `mp3/`
- **Formato del nombre**: `mp3/{list-name}/{list-position} - {artists} - {title}.{output-ext}`
  - Para playlists: `mp3/Bingo Esteve 25/001 - Artista - Canción.mp3` (con nombre de playlist y padding de ceros)
  - Para canciones individuales: `mp3/ - Artista - Canción.mp3` (sin nombre de lista ni posición)

**Estructura de ejemplo:**
```
mp3/
└── Bingo Esteve 25/
    ├── 001 - El Canto Del Loco - Zapatillas.mp3
    ├── 002 - Chayanne - Madre Tierra (Oye).mp3
    └── ...
```

Si quieres cambiar el formato, puedes usar `--output`:

```bash
# Formato personalizado
./run.sh download "URL" --output "mis_canciones/{list-position} - {title}.{output-ext}"
```

## ⚠️ Problema común: Errores con YouTube Music

Si ves errores como `AudioProviderError: YT-DLP download error`, **usa YouTube normal en lugar de YouTube Music**:

```bash
# Solución rápida (IMPORTANTE: --audio va DESPUÉS de la URL)
./run.sh download "URL de Spotify" --audio youtube

Ver `SOLUCION_PROBLEMAS.md` para más detalles y soluciones alternativas.

## Notas importantes

- **Siempre usa `uv run` o activa el entorno virtual** antes de ejecutar `python3 -m spotdl` directamente
- El entorno virtual está en `.venv/`
- Las dependencias están instaladas y listas para usar
- Si necesitas reinstalar dependencias: `uv sync`
- **Los archivos descargados se guardan automáticamente en `mp3/`**
- **Se crea una subcarpeta con el nombre de la playlist dentro de `mp3/`**
- **El formato del nombre incluye la posición en la lista** (solo para playlists)
- **Se reduce automáticamente el número de threads a 3** para evitar problemas de rate limiting

