# Solución de Problemas - spotDL

## Problema: Errores SSL Certificate Verify Failed

Si ves errores como:
```
URLError: <urlopen error [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed>
```

### Solución: Instalar certificados SSL de Python

En macOS, ejecuta el script de instalación de certificados:

```bash
# Para Python 3.10
/Applications/Python\ 3.10/Install\ Certificates.command

# O si tienes otra versión, busca el script correspondiente
# Ejemplo para Python 3.11:
/Applications/Python\ 3.11/Install\ Certificates.command
```

Después de ejecutar el script, vuelve a intentar la descarga.

## Problema: "No results found" para canciones conocidas

Si ves errores como:
```
LookupError: No results found for song: Michael Jackson - Beat It
```

Pero sabes que la canción existe en YouTube, el problema es que el **filtrado de resultados es demasiado estricto**.

### Solución: Desactivar el filtrado estricto

Usa la opción `--dont-filter-results`:

```bash
./run.sh download "URL de Spotify" --audio youtube --dont-filter-results
```

Esto hará que use el primer resultado encontrado en lugar de filtrar por coincidencia exacta de nombre y artista.

**Nota:** Esto puede descargar versiones incorrectas ocasionalmente, pero encontrará muchas más canciones.

### Si aún tienes problemas: Actualizar yt-dlp

Si después de desactivar el filtrado sigues teniendo errores de descarga, actualiza yt-dlp:

```bash
export PATH="$HOME/.local/bin:$PATH"
cd /Users/cr7/Workspace/spotify-downloader
uv sync --upgrade-package yt-dlp
```

## Problema: Errores de descarga con YouTube Music

Si ves errores como:
```
AudioProviderError: YT-DLP download error - https://music.youtube.com/watch?v=...
```

### Solución 1: Usar YouTube en lugar de YouTube Music (Recomendado) ✅

YouTube es más estable y no requiere autenticación. Cambia el proveedor de audio:

```bash
# Usar YouTube normal (más estable)
# IMPORTANTE: --audio debe ir DESPUÉS de la URL
./run.sh download "URL de Spotify" --audio youtube

# O con uv run
export PATH="$HOME/.local/bin:$PATH"
uv run spotdl download "URL de Spotify" --audio youtube
```

### Solución 2: Usar múltiples proveedores con fallback

Si YouTube Music falla, automáticamente intentará con YouTube:

```bash
./run.sh download "URL de Spotify" --audio youtube-music youtube
```

Esto intentará primero con YouTube Music, y si falla, usará YouTube.

### Solución 3: Usar cookies de YouTube (Avanzado)

Si quieres seguir usando YouTube Music, puedes usar cookies:

1. **Instalar extensión del navegador para exportar cookies:**
   - Chrome/Edge: [Get cookies.txt LOCALLY](https://chrome.google.com/webstore/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc)
   - Firefox: [cookies.txt](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/)

2. **Exportar cookies:**
   - Ve a music.youtube.com
   - Inicia sesión
   - Exporta las cookies a un archivo `cookies.txt`

3. **Usar las cookies:**
   ```bash
   ./run.sh --cookie-file cookies.txt download "URL de Spotify"
   ```

### Solución 4: Usar otros proveedores alternativos

También puedes usar otros proveedores:

```bash
# SoundCloud
./run.sh download "URL de Spotify" --audio soundcloud

# Bandcamp
./run.sh download "URL de Spotify" --audio bandcamp

# Piped (instancia alternativa de YouTube)
./run.sh download "URL de Spotify" --audio piped
```

## Proveedores de audio disponibles

- `youtube` - YouTube normal (más estable, recomendado)
- `youtube-music` - YouTube Music (puede requerir cookies)
- `soundcloud` - SoundCloud
- `bandcamp` - Bandcamp
- `piped` - Instancia alternativa de YouTube

## Ejemplo completo con YouTube (recomendado)

```bash
# Descargar una playlist usando YouTube (más estable)
./run.sh download "https://open.spotify.com/playlist/..." --audio youtube

# Con múltiples proveedores (fallback automático)
./run.sh download "URL" --audio youtube-music youtube
```

## Verificar qué proveedor está usando

Por defecto usa `youtube-music`. Para cambiarlo permanentemente, puedes crear un archivo de configuración:

```bash
./run.sh --generate-config
```

Esto crea un archivo de configuración en `~/.spotdl/config.json` donde puedes cambiar el proveedor por defecto.

## Notas importantes

- **YouTube Music** puede tener límites de velocidad y requerir autenticación
- **YouTube normal** es más estable y no requiere autenticación
- Los errores de rate limiting son temporales, puedes esperar unos minutos y reintentar
- Usar múltiples proveedores con `--audio` permite fallback automático

