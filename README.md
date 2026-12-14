# 🏙️ LATAM RP — Core Bot Engine v3.0
> **Motor integral de verificación civil V-Sync, auditoría táctica de Staff, moderación de seguridad y redacción analítica con Google Gemini IA.**  
> *Desarrollado y optimizado por gg.haze para la comunidad oficial de LATAM Roleplay.*

---

## 📋 Tabla de Contenidos
- [Características Principales](#-características-principales)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación y Puesta en Marcha](#-instalación-y-puesta-en-marcha)
- [Variables de Entorno (.env)](#-variables-de-entorno-env)
- [Módulos y Comandos Slash (26 Comandos)](#-módulos-y-comandos-slash)
- [Seguridad y Persistencia](#-seguridad-y-persistencia)
- [Licencia](#-licencia)

---

## ⚡ Características Principales

### 🛡️ 1. División de Auditoría y Expedientes Disciplinarios
* **Ranking Táctico de Staff con Escalafón:** Clasificación con soporte para más de 10 puestos. Incluye categorización automática de **🟢 [PROMOTE]** (Top 3 moderadores) y **🔴 [DEMOTE]** (Últimos 4 puestos con alerta de descenso).
* **Puntuación Ponderada en Tiempo Real:** 
  * `Baneos`: 5 pts | `Tickets`: 3 pts | `Expulsiones`: 3 pts | `Timeouts`: 2 pts | `Warns`: 1 pt.
* **Expediente de Antecedentes Civiles:** Comando `/warn` con registro atómico en base de datos, notificación previa por DM y evaluación de nivel de riesgo (`Bajo`, `Medio`, `Crítico`).
* **Protección contra Borrados Accidentales:** Comando `/clearwarns` protegido por botones de confirmación interactiva de 15 segundos.

### 🔗 2. Sistema de Identidad Civil (V-Sync Roblox)
* **Portal Web OAuth2:** Autenticación oficial de Discord conectada a la API de Roblox con validación de seguridad anti-bots.
* **Sincronización Automática de Servidor:** Formateo estricto del apodo en Discord: `[Usuario_Roblox] | Nombre_Discord` (respetando el límite de 32 caracteres) y asignación automática de roles (`Ciudadano`, `Verificado`).
* **Visualización de Fichas e Identidad:** Renderizado 3D de avatares de cuerpo completo y headshots circulares en alta resolución.

### 🔨 3. Moderación y Seguridad de Servidor
* **Doble Jerarquía Estricta:** Comprobación automática para impedir que moderadores sancionen a usuarios con roles superiores o equivalentes, o que el bot intente sancionar a miembros con rango superior al suyo.
* **Notificaciones Preventivas por DM:** Envío de causa y moderador responsable al infractor antes de ejecutar expulsiones o baneos.
* **Depuración de Mensajes:** Purga de chat en lote con detección de límite de antigüedad de 14 días nativo de Discord API.

### 🤖 4. Integración Analítica con Google Gemini IA
* **Auditoría Ejecutiva de Staff (`/staff-evaluar`):** Evaluación de rendimiento de moderadores mediante IA basada en volumen de sanciones, coherencia y actividad reciente.
* **Comunicados Asistidos con Pre-visualización (`/anuncio`):** Redacción corporativa de anuncios con selector de tono y sistema de confirmación privada (Publicar / Descartar) antes de emitir menciones masivas (`@everyone` / `@here`).
* **Resumen de Conversaciones (`/ai-resumir`):** Síntesis ejecutiva en 3 puntos de la actividad reciente de cualquier canal de texto.

### 🕵️ 5. Cypher Heuristic Engine V2
* **Detección Pasiva Multibot:** Rastrea e indexa de forma autónoma sanciones y llamados de atención generados por bots externos (DracoGuard, Dyno, Carl-bot) sumando los puntos al staff humano responsable.
* **Detección de Tickets por Chat:** Reconocimiento de prefijos de reclamo (`-claim`, `!atender`, `?reclamar`) en canales de soporte.

---

## 🏛️ Arquitectura del Sistema

```text
├── data/
│   ├── database.json        # Base de datos transaccional en memoria
│   └── database.bak.json    # Copia de seguridad automática anti-corrupción
├── logs/                    # Historial de logs por fecha (ej. cypher_2026-12-14.log)
├── public/                  # Frontend estático del portal web V-Sync
├── src/
│   ├── bot/
│   │   ├── client.js        # Inicialización del cliente, eventos y motor heurístico
│   │   ├── panel.js         # Constructor del panel de verificación V-Sync
│   │   └── cogs/            # Comandos Slash modulares
│   │       ├── admin.js         # Auditoría analítica con IA
│   │       ├── ai_anuncios.js   # Generador de anuncios, resúmenes y telemetría
│   │       ├── expediente.js    # Warns, estadísticas y tabla de ranking staff
│   │       ├── identity.js      # Consultas y vinculación de Roblox
│   │       └── moderation.js    # Sanciones tácticas (ban, kick, mute, purge)
│   ├── config/
│   │   └── env.js           # Sanitización y validación estricta de variables de entorno
│   ├── database/
│   │   └── db.js            # Motor de persistencia en disco con debounce y respaldo
│   ├── server/
│   │   └── app.js           # Servidor Express, endpoints OAuth2 y filtro anti-DDoS
│   └── utils/
│       ├── discord.js       # Asignador de roles y sincronizador de apodos
│       ├── gemini.js        # Integración REST con Google Gemini API (x-goog-api-key)
│       ├── logger.js        # Consola estilizada en colores ANSI + volcado a archivo
│       └── roblox.js        # Validador de usuarios y caché de avatares de Roblox
├── index.js                 # Punto de entrada y captura de fallos críticos
├── package.json             # Dependencias del proyecto
└── .env.example             # Plantilla de variables de entorno requeridas
