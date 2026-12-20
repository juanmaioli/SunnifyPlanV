# 🎵 Sunnify Web Client (Next.js)

Frontend web de Sunnify, desarrollado con Next.js 15, Tailwind CSS, shadcn/ui y ejecutado con **Bun**.

## 1. 📋 Requisitos Previos

- **Bun** 1.0 o superior.
- Una API de backend activa (despliegue en Render o Flask en local).

## 2. 🚀 Desarrollo Local

1. Instalá las dependencias:

```bash
bun install
```

2. Iniciá el servidor de desarrollo:

```bash
bun dev
```

Abrí `http://localhost:3000`.

## 3. 🌐 Endpoint de la API

Por defecto, el cliente apunta al backend en Render:

```text
https://sunnify-spotify-downloader.onrender.com/api/scrape-playlist
```

Para desarrollo local, actualizá `components/sunnify-app.tsx` o usá variables de entorno.

## 4. 🛠️ Scripts Disponibles

| Comando             | Descripción                                 |
| :------------------ | :------------------------------------------ |
| `bun dev`           | Inicia el servidor de desarrollo de Next.js |
| `bun run build`     | Compila la aplicación para producción       |
| `bun start`         | Inicia el servidor de producción            |
| `bun run lint`      | Ejecuta el linter del proyecto              |
| `bun run typecheck` | Verifica los tipos con TypeScript           |
| `bun run format`    | Formatea el código con Prettier             |

## 5. 🔧 Solución de Problemas

- **Arranques en frío**: El plan gratuito de Render se suspende tras inactividad; la primera consulta puede demorar hasta 50 segundos.
- **Errores de CORS**: El backend Flask usa `flask-cors`, que permite todos los orígenes por defecto.
- **Errores de compilación**: Verificá tener **Bun** instalado y ejecutá `bun install` primero.

## 6. 📄 Licencia

Consultá el archivo `LICENSE` en la raíz del repositorio.
