# 🎵 Sunnify Plan V &middot; Descargador de Playlists de Spotify

> **Descargá playlists, álbumes y canciones de Spotify a archivos de audio locales con carátulas y metadatos completos.**  
> Libre, de código abierto y multiplataforma. Aplicación de escritorio moderna con CLI headless integrado. Sin cuentas ni suscripciones.

---

## 🌟 Características Principales

- 🌐 **Interfaz Íntegramente en Español:** Textos, botones, diálogos de ajustes, etiquetas de pistas y mensajes de estado localizados al español.
- 🪟 **Ventana Estándar y Movible:** Diseño moderno y movible con barra de título nativa del sistema operativo y tarjeta integrada.
- 📋 **Pegado Inteligente al Clic:** Al hacer clic en el campo de enlace, limpia el contenido previo y pega automáticamente la URL del portapapeles.
- 🔔 **Notificaciones de Finalización:** Alerta nativa en la bandeja del sistema (`QSystemTrayIcon`) informando si las descargas finalizaron con éxito o con advertencias.
- 🎨 **Ícono Oficial de Spotify:** Integración del ícono gráfico de Spotify tanto en la barra de tareas como en la cabecera principal de la ventana.
- 🌓 **Interfaz Adaptable:** Se sincroniza automáticamente con la paleta de colores del sistema (modo claro y oscuro nativo).
- 📁 **Nomenclatura Personalizada de Canciones:** Formato `"Artista - Track - Título"` por defecto (`Artist - 01 - Song.mp3`).
- 💿 **Carpetas de Álbum Inteligentes:** Formato de carpeta por defecto `"Artista - Año - Álbum"` (`The Beatles - 1969 - Abbey Road`).
- 🎬 **Exportación de Enlaces de YouTube:** Botón para guardar la lista de canciones encontradas en un archivo HTML estilizado con tema oscuro y nombrado automáticamente como el álbum.
- 🏷️ **Metadatos y Carátulas Automáticas:** Extracción e incrustación automática de carátulas en alta resolución y etiquetas ID3.
- ⚠️ **Gestión de Descargas Fallidas:** Panel interactivo para visualizar y copiar al portapapeles la lista de pistas no completadas.
- ⚡ **Descargas en Paralelo:** Descarga acelerada multihilo con cancelación inmediata y segura.
- 🎛️ **Múltiples Formatos:** MP3, M4A, Opus (128 / 192 / 256 / 320 kbps), FLAC y WAV (lossless).
- 💻 **CLI Headless Potente:** Automatizá descargas desde la terminal, scripts o entornos de servidor.

---

## 🚀 Instalación y Uso Rápido

### 1. ⚙️ Requisitos
- **Python 3.10+**
- **FFmpeg** instalado en el sistema

### 2. 📦 Instalación Rápida con Script (Recomendado)

Podés instalar la aplicación, crear el entorno virtual, configurar los accesos de escritorio e instalar los iconos automáticamente:

```bash
./INSTALL.sh
```

Para desinstalarla por completo del sistema:

```bash
./UNINSTALL.sh
```

### 3. 🛠️ Instalación Manual

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r req.txt
```

### 4. ▶️ Ejecución

Para iniciar la aplicación gráfica:

```bash
python Spotify_Downloader.py
```

Para utilizar la herramienta por línea de comandos (CLI):

```bash
python sunnify_cli.py download "https://open.spotify.com/playlist/..."
```

---

## ⚙️ Formatos de Nombre y Carpetas

### Nombres de Archivo de Audio
| Opción en Ajustes | Ejemplo Generado |
| :--- | :--- |
| **Artist - Track - Song** *(Por defecto)* | `The Beatles - 01 - Yesterday.mp3` |
| **Artist - Song** | `The Beatles - Yesterday.mp3` |
| **Song - Artist** | `Yesterday - The Beatles.mp3` |
| **Song only** | `Yesterday.mp3` |

### Formato de Carpetas
| Tipo de Descarga | Formato de la Carpeta | Ejemplo |
| :--- | :--- | :--- |
| **Álbum** | `{Artista} - {Año} - {Álbum}` | `The Beatles - 1969 - Abbey Road` |
| **Playlist** | `{Playlist} - {Dueño}` | `Top 50 Global - Spotify` |
| **Canción Individual** | Carpeta raíz seleccionada | `~/Music/Sunnify/` |

---

## 🌐 Cliente Web (Bun + Next.js)

El repositorio incluye un cliente web en `web-app/sunnify-webclient` ejecutado con **Bun**:

```bash
cd web-app/sunnify-webclient
bun install
bun dev
```

---

## 🧪 Pruebas Unitarias

Para ejecutar la suite de pruebas completa:

```bash
pytest tests/
```

---

## 👤 Autor y Mantenimiento

- **Autor:** Juan Gabriel Maioli
- **Licencia:** Uso Educativo
