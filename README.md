# LunaC — Ecosistema de Aplicaciones para Android TV y Android

Suite de aplicaciones nativas, ligeras y sin anuncios para **Android TV, Google TV / Chromecast, celulares y tablets**, desarrolladas por **ChrisQuinta**.

> Este repositorio almacena únicamente los **Releases oficiales (`.apk`)** y el manifiesto de actualizaciones automáticas (`updates.json`).

---

## Aplicaciones incluidas

### 1. LunaC-TV (`LunaC-TV.apk`)
Launcher minimalista y fluido para Android TV / Google TV:
- **Pantalla principal personalizable:** reloj en formato AM/PM, monitor en vivo de **CPU, RAM y espacio libre**, barra superior con botones configurables (AirPlay, Ajustes TV, Comandos ADB, Depuración ADB, Alexa y Búsqueda por voz).
- **Fondos de pantalla dinámicos:** 23 wallpapers 16:9 integrados, **Cambio automático** por intervalo y **Modo según el clima** (cambia el fondo en tiempo real según el clima y hora del día).
- **Home Widgets:** *Up Next*, *Clima*, *Now Playing*, **LunaC-DSP**, **Alexa Smart Home** (encender/apagar luces, enchufes e interruptores desde Home), *Entradas* y *Control*.
- **Voz nativa y Alexa:** botón físico de micrófono del control remoto integrado para buscar/reproducir en YouTube, Spotify, Stremio o abrir apps; más comandos de voz y rutinas de Amazon Alexa.
- **Centro de Actualizaciones LunaC:** busca, descarga e instala nuevas versiones de las 5 apps directamente desde este repositorio en *Settings → System → Actualizaciones LunaC*.

### 2. LunaC-Debloat (`LunaC-Debloat.apk`)
Herramienta nativa de debloating y optimización para Android TV y Android (celulares/tablets), **100% sin computadora**:
- **Emparejamiento inalámbrico integrado (Android 11–15):** vinculación directa con código de 6 dígitos y **notificación rápida estilo Shizuku**, con auto-configuración permanente (`adb_allowed_connection_time = 0`).
- **Base de datos con semáforo de seguridad:** clasifica apps de Google TV, TCL, Samsung, Xiaomi y AOSP en **Seguro**, **Precaución** y **Crítico**.
- **Acciones rápidas:** *Debloat rápido* en lote, limpieza de cachés (`pm trim-caches`), deshabilitar/desinstalar para usuario 0 y **Restaurar todo** con historial persistente.

### 3. LunaC-Blink (`LunaC-Blink.apk`)
Visor nativo de cámaras **Blink** para Android TV (sin necesidad de PC ni servidor intermedio):
- Autenticación OAuth v2 + 2FA, vista en vivo con audio, **Multiview** adaptable a la pantalla con audio en la cámara seleccionada y badges **OFFLINE**.
- Visor de **Clips guardados** con miniaturas y opción configurable para descartar automáticamente los clips generados por Live View.

### 4. LunaC-Mirror (`LunaC-Mirror.apk`)
Receptor nativo de **AirPlay** y transmisión directa desde Windows para Android TV:
- Integrado directamente con **LunaC-TV** (pausa automáticamente el audio de otras apps al iniciar transmisión y lo reanuda al finalizar).
- Compatible con iPhone, iPad, Mac y transmisión directa de baja latencia desde Windows.

### 5. LunaC-DSP (`LunaC-DSP.apk`)
Procesador de audio DSP del sistema para Android TV:
- Perfiles de audio (**Auto, Películas, Series, Fútbol, Rock, Noche**), ecualizador, DBFB, Surround+ y control directo desde el Home Widget de **LunaC-TV**.

---

## Descarga y actualizaciones automáticas
- Descarga siempre la última versión desde [**Releases**](https://github.com/chrisquinta/LunaC/releases/latest).
- Una vez instalado **LunaC-TV**, puedes actualizar todas las apps automáticamente desde **Settings → System → Actualizaciones LunaC**.

---

## Historial de cambios (Changelog)

### v1.0.2 (2026-12-28)
- **LunaC-Mirror (1.0.2)**: Corregido bloqueo del SurfaceView de video cuando llegaba audio/NowPlaying antes o junto con el stream de video AirPlay; ahora el video siempre muestra imagen completa y mantiene la superficie activa.

### v1.0.1 (2026-12-28)
- **LunaC-TV (1.0.1)**: El Centro de Actualizaciones ahora permite **instalar en 1 clic todas las apps de LunaC que falten** en dispositivos nuevos y refresca el cajón de apps automáticamente.
- **LunaC-Mirror (1.0.1)**:
  - Nombre AirPlay unificado a **LunaChris** (migrando nombres anteriores automáticamente).
  - **Siempre disponible**: inicio automático al encender o actualizar el TV (startOnBoot = true), WifiLock + MulticastLock para evitar que mDNS duerma y re-anuncio automático al reconectar Wi-Fi.
  - **Audio mejorado en video y música**: buffer AudioTrack ampliado (3x/4x sin cortes ni chasquidos), prioridad de hilo de audio (THREAD_PRIORITY_AUDIO), perfil CONTENT_TYPE_MUSIC/MOVIE y volumen limpio sin atenuación excesiva.

### v1.0.0 (2026-12-28)
- **Rebranding unificado** de todo el ecosistema a **LunaC** (`LunaC-TV`, `LunaC-Debloat`, `LunaC-Blink`, `LunaC-Mirror`, `LunaC-DSP`), manteniendo compatibilidad de actualización directa.
- **LunaC-TV (`v1.0.0`):**
  - Nuevo **Centro de Actualizaciones LunaC** conectado a GitHub Releases (`updates.json`) con instalación automática vía ADB local o instalador nativo.
  - Nuevo **Home Widget de Alexa Smart Home** con estado real en vivo y encendido/apagado en 1 clic.
  - 15 nuevos wallpapers 16:9 + modos **Cambio automático** y **Según el clima**.
  - Búsqueda por voz nativa enlazada al botón físico de micrófono del control remoto.
  - Monitor de **CPU / RAM / Espacio** debajo del reloj e interruptores en Settings para ocultar cualquier botón superior.
- **LunaC-Debloat (`v1.0.0`):**
  - Primera versión estable con emparejamiento ADB inalámbrico sin PC (SPAKE2 + TLS 1.3), notificación rápida estilo Shizuku, base de datos de seguridad y restauración en 1 clic.
- **LunaC-Blink (`v1.0.0`):**
  - Vista en vivo con audio, Multiview adaptable con foco D-pad, visor de clips con miniaturas y opción para no guardar clips de Live View.
- **LunaC-Mirror (`v1.0.0`):**
  - Receptor AirPlay y stream directo integrado con pausa/reanudación automática de audio en LunaC-TV.
- **LunaC-DSP (`v1.0.0`):**
  - Procesador de audio DSP con integración directa al Home Widget y control rápido desde LunaC-TV.
