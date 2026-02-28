# 🚀 GitHub Release Notifier (n8n + AI)

Este proyecto es un sistema de notificaciones automatizado que monitorea repositorios de GitHub y envía alertas a Telegram cuando se publica una nueva versión (release). Utiliza **n8n** como motor de flujos, **PostgreSQL** para la persistencia y la API de **Groq (Llama 3.3)** para generar resúmenes técnicos automáticos.

## 🛠️ Stack Tecnológico

- **n8n**: Automatización de flujos de trabajo.
- **PostgreSQL**: Base de datos para usuarios, repositorios y suscripciones.
- **Docker & Docker Compose**: Orquestación de contenedores.
- **Groq AI (Llama 3)**: Generación de resúmenes técnicos en español.
- **Telegram Bot API**: Interfaz de usuario para suscripciones y alertas.

## ✨ Características

- ✅ **Suscripción vía Telegram**: Envía `dueño/repo` al bot para empezar a seguir un proyecto.
- ✅ **Validación Automática**: Verifica la existencia del repositorio y si tiene releases antes de suscribir.
- ✅ **Polling Inteligente**: Un Cronjob revisa periódicamente si hay nuevas etiquetas (tags) en GitHub.
- ✅ **Resúmenes con IA**: Si una release tiene notas, la IA las resume en 3 bullets técnicos en español.
- ✅ **Multi-usuario**: Soporta múltiples usuarios suscritos a los mismos o diferentes repositorios.

## 📂 Estructura del Proyecto

```text
.
├── docker-compose.yaml      # Orquestación de n8n y Postgres
├── init.sql                 # Esquema inicial de la base de datos
├── Subscribe.json           # Workflow: Gestión de suscripciones (Telegram -> DB)
├── CronJob-Checker.json     # Workflow: Verificación de releases y notificaciones
└── README.md                # Documentación
```

## 🚀 Instalación y Configuración

### 1. Requisitos Previos
- Docker y Docker Compose instalados.
- Un Bot de Telegram (creado vía [@BotFather](https://t.me/botfather)).
- Una API Key de [Groq](https://console.groq.com/).

### 2. Levantar la infraestructura
Copia el archivo `docker-compose.yaml` y ejecuta:
```bash
docker-compose up -d
```
Esto levantará:
- **n8n** en `http://localhost:5678`
- **Postgres** en el puerto `5432`

### 3. Configurar n8n
1. Accede a n8n e importa los archivos `.json` (`Subscribe.json` y `CronJob-Checker.json`).
2. Configura las **Credenciales** en n8n:
   - **Postgres**: Host `postgres`, DB `postgres`, User `postgres`, Pass `1234`.
   - **Telegram API**: Tu Token de Bot.
   - **HTTP Header Auth (Groq)**: Header `Authorization` con valor `Bearer TU_API_KEY`.

## 📊 Base de Datos

El archivo `init.sql` crea automáticamente las siguientes tablas:
- `users`: Almacena los `chat_id` de Telegram.
- `repos`: Lista de repositorios monitoreados y su última versión detectada.
- `subscriptions`: Relación muchos-a-muchos entre usuarios y repositorios.

## 🤖 Uso

1. Inicia el bot de Telegram.
2. Envía el nombre de un repositorio en formato `usuario/repositorio` (ej: `n8n-io/n8n`).
3. El bot confirmará la suscripción.
4. Cuando salga una nueva versión, recibirás un mensaje como este:

> 📢 **Nueva release en n8n-io/n8n**
> **Versión:** v1.23.0
> • Se optimizó el motor de ejecuciones asíncronas.
> • Se corrigió un bug en el nodo de Postgres.
> • Se añadieron mejoras de seguridad en el manejo de credenciales.
> [Ver en GitHub]

---
Desarrollado con ❤️ para automatizar el seguimiento de software open source.
