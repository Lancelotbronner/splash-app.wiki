# 📸 Galería Visual de Todos los Módulos

**[🇬🇧 English](Visual-Tour.md)** &nbsp;·&nbsp; **[🇪🇸 Español](Visual-Tour.es.md)**

Cada módulo de **Splash Monitor** está optimizado para la experiencia nativa de macOS en Apple Silicon.

## 1. 🕹️ Servidor y Lanzadores de Agentes (con Claude Cowork y DeepSeek Harness)

<img src="screenshots/module-server.png" width="850" alt="Servidor y Agentes de Código" />

<b>Módulo de Control del Servidor:</b> Inicia y detiene el servidor Splash en un solo clic, cambia el modelo en caliente, configura el puerto, estado recurrente GDN en BF16 (-50% RAM), presupuesto de tokens de razonamiento, caché SSD persistente y lanza agentes autónomos: <b>Claude Cowork</b> (activación de app nativa con aliases para evitar errores 404), <b>Claude Code CLI</b>, <b>OpenCode</b>, <b>Codex</b>, <b>Hermes</b>, <b>Pi Agent</b> y <b>DeepSeek Harness (`dsh`)</b>.

## 2. 📊 Dashboard de Tokens y Rendimiento Metal

<img src="screenshots/module-dashboard.png" width="850" alt="Dashboard de Tokens y Rendimiento Metal" />

<b>Módulo de Rendimiento en Tiempo Real:</b> Monitorea velocidades de generación de tokens (DECODE y PREFILL en tok/s), ratio de acierto y reutilización de KV Cache, deduplicación de tokens, aceptación especulativa DFlash 2, latencias TTFT/ITL y uso de memoria unificada Metal (M3/M4/M5).

## 3. 🔌 Aplicaciones y Clientes Conectados

<img src="screenshots/module-connectedApps.png" width="850" alt="Apps Conectadas y Clientes Activos" />

<b>Módulo de Clientes Conectados:</b> Inspección automática de conexiones TCP activas contra el puerto de inferencia, reconociendo clientes como <b>Claude Desktop / Cowork</b>, <b>DeepSeek Harness</b>, Cursor IDE, VS Code y Chatbots con sus íconos nativos y estado de transmisión.

## 4. 📖 Guía Rápida de Conexión y Gateway

<img src="screenshots/module-connectedApps-guide.png" width="850" alt="Guía de Conexión de Clientes" />

<b>Módulo de Guía de Conexión:</b> Pasos y comandos de un clic para configurar el Gateway local en Claude Desktop, Cursor IDE, VS Code (Cline/Continue), Chatbox y scripts Python (OpenAI SDK / LangChain).

## 5. 📦 Gestor de Modelos y Telemetría de Descargas

<img src="screenshots/module-models.png" width="850" alt="Gestor de Modelos de Hugging Face" />

<b>Módulo de Modelos:</b> Control de modelos locales en disco con espacio utilizado, cambio en caliente y exploración del catálogo de Hugging Face con soporte para cuantizaciones oficiales NVIDIA (NVFP4 / FP8), variantes GGUF, guía asistida para repositorios protegidos (403 Gated) y modo `--language-only` para modelos de código y texto.

<img src="screenshots/module-modelDownload.png" width="850" alt="Telemetría de Descarga en Vivo" />

<b>Telemetría de Descarga en Tiempo Real:</b> Medición en vivo de la tasa de transferencia en MB/s (`⚡️ 34.8 MB/s`), barra de progreso continuo, contador exacto de GB descargados frente al total esperado y detección de fases (acelerador especulativo DFlash2, pesos del modelo y ensamblado Splash).

## 6. 🧪 Test y Diagnóstico de Modelos (Model Lab)

<img src="screenshots/module-modelTesting.png" width="850" alt="Test y Diagnóstico de Modelos" />

<b>Módulo de Test y Diagnóstico:</b> Suite completa de verificación en un clic con Smoke Test (salud del servidor, disponibilidad Metal, plantilla Jinja, OpenAI Chat, Anthropic Messages y llamadas a herramientas/JSON), Benchmarking de velocidad con cálculo del factor de aceleración del KV Cache y Playground interactivo de inferencia local.

## 7. ⚙️ Configuración del Sistema

<img src="screenshots/module-settings.png" width="850" alt="Configuración del Sistema" />

<b>Módulo de Ajustes:</b> Selector de idioma (Español Dominicano 🇩🇴 / English 🇬🇧 / macOS automático), configuración del ícono en la barra de menú superior de macOS y frecuencia de refresco.

## 8. ℹ️ Acerca de Splash Monitor

<img src="screenshots/module-about.png" width="850" alt="Acerca de Splash Monitor" />

<b>Módulo Informativo:</b> Información de versión, arquitectura nativa en Swift 6 y Metal, licencia abierta MIT y créditos del proyecto.
