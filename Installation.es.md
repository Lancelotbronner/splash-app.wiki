# 📥 Instalación

**[🇬🇧 English](Installation.md)** &nbsp;·&nbsp; **[🇪🇸 Español](Installation.es.md)**

## Requisitos Previos — Motor Splash de Inco AI

Splash Monitor es un monitor gráfico para el motor de inferencia local [Splash de Inco AI](https://github.com/incoai/splash). Antes de instalar Splash Monitor, necesitas tener Splash instalado en tu Mac:

```bash
# Agregar el tap oficial de Inco AI e instalar Splash
brew install incoai/tap/splash
```

> 📋 **Requisitos del motor Splash** (según [incoai/splash](https://github.com/incoai/splash)):
> - Mac con Apple Silicon **M3 o posterior**
> - **macOS 26.4** (Tahoe) o posterior
> - **36 GB** de memoria unificada (48 GB o más recomendado)
>
> Los modelos se descargan automáticamente en el primer uso. Consulta los modelos disponibles en [huggingface.co/incoai](https://huggingface.co/incoai).

## Opción A — Homebrew Cask (Recomendada)

La forma nativa y recomendada en macOS. Al instalar mediante Homebrew, macOS no aplica cuarentena de navegador y la app abre de inmediato:

```bash
brew install --cask hometrix/tap/splash-monitor
```

> ⚠️ **Comprueba la versión que instala el cask.** El cask del tap es un fichero aparte (`hometrix/homebrew-tap`) y puede quedarse atrás respecto a las publicaciones de este repositorio. Verifica con `brew info --cask splash-monitor`. Si el cask está atrasado, usa la Opción B o C, que siempre apuntan a la última publicación.

## Opción B — Instalación en 1 Línea (Terminal / Script)

La forma más rápida si no deseas usar Homebrew tap:

```bash
curl -fsSL https://raw.githubusercontent.com/Lancelotbronner/splash-app/main/scripts/install.sh | bash
```

> ⚡️ Este comando consulta la última publicación en GitHub, descarga el DMG oficial, **verifica su suma SHA-256** contra el fichero `SHA256SUMS` publicado y aborta si no coincide, lo monta, copia la app a `/Applications` y la abre automáticamente. Fija una versión concreta con `SPLASH_MONITOR_TAG=<versión>`.

## Opción C — Descarga Manual del DMG

1. **Descarga** el último instalador y su fichero `SHA256SUMS` desde la [página de Releases de GitHub](https://github.com/hometrix/SplashMonitor/releases).

   ```bash
   shasum -a 256 -c SHA256SUMS   # debe imprimir "OK"
   ```

2. Haz doble clic en el `.dmg` descargado y arrastra **Splash Monitor** a **Aplicaciones**.

> 🛡️ **Si macOS muestra: "Apple no ha podido verificar que no contenga software malicioso..."**
> Este aviso lo impone macOS a todas las apps de código abierto sin licencia de pago de Apple. Para abrirla:
> 1. Ve a **Ajustes del Sistema** en tu Mac.
> 2. Haz clic en **Privacidad y seguridad** (en la barra lateral) y baja hasta **Seguridad**.
> 3. Pulsa el botón **"Abrir de todas formas"** (*Open Anyway*).
>
> *O por Terminal (1 segundo):*
> ```bash
> xattr -d com.apple.quarantine ~/Downloads/SplashMonitor*.dmg
> ```
