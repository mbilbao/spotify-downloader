# Cambios y Mejoras Implementadas

## Mejoras Añadidas

### 1. Carpeta de salida: `mp3/`
Todos los archivos descargados se guardan automáticamente en la carpeta `mp3/` en lugar del directorio actual.

### 2. Subcarpeta con nombre de la playlist
Se crea automáticamente una subcarpeta dentro de `mp3/` con el nombre de la playlist de Spotify.

### 3. Formato del nombre con posición en la lista
El formato del nombre del archivo incluye la posición en la lista:
- **Formato**: `mp3/{list-name}/{list-position} - {artists} - {title}.{output-ext}`
- **Ejemplo para playlist**: `mp3/Bingo Esteve 25/001 - Michael Jackson - Beat It.mp3`
- **Ejemplo para canción individual**: `mp3/ - Artista - Canción.mp3` (sin nombre de lista ni posición)

### 3. Reducción de threads para evitar rate limiting
El número de threads concurrentes se reduce automáticamente a 3 (en lugar del valor por defecto de 4) para evitar problemas de rate limiting con Spotify.

### 4. Configuración automática
El script `run.sh` aplica automáticamente estas configuraciones cuando usas el comando `download` sin especificar `--output` o `--threads`.

## Cómo funciona

Cuando ejecutas:
```bash
./run.sh download "URL de playlist" --audio youtube --dont-filter-results
```

El script automáticamente añade:
```bash
--output "mp3/{list-name}/{list-position} - {artists} - {title}.{output-ext}" --threads 3
```

Esto crea una estructura como:
```
mp3/
└── Bingo Esteve 25/
    ├── 001 - El Canto Del Loco - Zapatillas.mp3
    ├── 002 - Chayanne - Madre Tierra (Oye).mp3
    ├── 003 - Buhos - Volcans.mp3
    └── ...
```

## Personalización

Si quieres cambiar el formato, puedes especificarlo manualmente:

```bash
# Formato personalizado sin carpeta mp3
./run.sh download "URL" --output "{list-position} - {title}.{output-ext}"

# Formato personalizado con otra carpeta
./run.sh download "URL" --output "mis_canciones/{list-position} - {artists} - {title}.{output-ext}"
```

## Variables disponibles

Puedes usar estas variables en el formato `--output`:
- `{list-position}` - Posición en la lista (con padding de ceros)
- `{list-length}` - Total de canciones en la lista
- `{list-name}` - Nombre de la playlist
- `{artists}` - Lista de artistas
- `{artist}` - Artista principal
- `{title}` - Título de la canción
- `{album}` - Nombre del álbum
- `{output-ext}` - Extensión del archivo (mp3, flac, etc.)

Para ver todas las variables disponibles:
```bash
./run.sh --help | grep -A 20 "output"
```

