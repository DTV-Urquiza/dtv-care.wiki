# Arquitectura Técnica de DTV Care

**DTV Care** sigue una arquitectura híbrida ligera basada en **Tauri v2**, separando de forma limpia la interfaz web reactiva (Frontend) de las operaciones nativas de sistema operativo, procesos y criptografía ligera (Backend Rust).

---

## 1. Capas de la aplicación

### Frontend (`src/`)
- **Stack:** React 19, TypeScript 5.8, Vite 8 y Tailwind CSS v4.
- **Capa de servicio (`src/services/dtvApi.ts`):** abstrae las llamadas `invoke(...)` y listeners de eventos de Tauri v2 (`scan-progress`, `freshclam-progress`, `usb-detected`, `one-click-progress`, `tray-quick-check`), proporcionando además un modo de vista previa con datos simulados cuando se abre fuera del runtime Tauri.
- **Fuente única de marca (`src/config/branding.ts`):** centraliza nombre, versión, identificador `com.dtvurquiza.dtvcare`, URLs y datos del taller de DTV Urquiza S.L.

### Backend (`src-tauri/src/`)
| Archivo | Responsabilidad |
| :--- | :--- |
| `lib.rs` | Inicialización de plugins (`dialog`, `notification`, `opener`, `shell`), estados gestionados (`ScannerState`, `FreshclamState`, `HealthState`, `OneClickState`, `TraySettingsState`, `UsbMonitorState`), System Tray y registro de los 27 comandos IPC. |
| `commands.rs` | Definición de comandos `#[tauri::command]`, orquestación de la *Revisión Completa en 1 Clic* y guardado mediante diálogo nativo del informe técnico `.txt`. |
| `scanner.rs` | Ejecución asíncrona de `clamscan` con Tokio (`BufReader` sobre `stdout`/`stderr`), estimación acotada de archivos, envío automático de detecciones a cuarentena, cancelación con `child.kill()` y prueba EICAR. |
| `updater.rs` | Resolución de binarios (`resource_dir/bin/` → `PATH`), ocultación de consolas en Windows (`CREATE_NO_WINDOW`), generación de `freshclam.conf`, parseo de cabeceras `.cvd`/`.cld`, ejecución streaming de `freshclam` y comprobación de GitHub Releases. |
| `quarantine.rs` | Aislamiento seguro en formato `.dtvq`, cálculo de hash SHA-256 por bloques, movimiento entre particiones con respaldo copia+borrado, restauración verificada y borrado definitivo. |
| `health.rs` | Métricas en vivo con `sysinfo` (deduplicando subvolúmenes Btrfs en Linux), escaneo e interpretación JSON de `smartctl -a -j` para NVMe y SATA/ATA, re-lanzamiento elevado (UAC / `pkexec`) y constructor del informe técnico `.txt`. |
| `optimizer.rs` | Análisis y limpieza en 2 pasos con bloqueo de rutas sensibles (`is_forbidden_path`) y sin seguir enlaces simbólicos; escaneo y actualización de paquetes con `winget`, `apt`, `dnf` y `flatpak`. |
| `usb_monitor.rs` | Bucle Tokio cada 3 segundos sobre `sysinfo::Disks` para detectar nuevas unidades extraíbles, emitir `usb-detected` y lanzar notificación nativa. |
| `storage.rs` | Persistencia local en `app_data_dir` con escritura atómica (`archivo temporal + sync_all + rename`) y bloqueo interno (`STORAGE_LOCK`) para `settings.json`, `history.json` y `quarantine.json`. |
| `branding.rs` | Fuente única de verdad corporativa en el backend Rust. |

---

## 2. Resolución de binarios y rutas de datos

### Prioridad de búsqueda de binarios (`updater::resolve_binary`)
1. `app.path().resource_dir()/bin/` (donde Tauri v2 coloca los binarios portátiles de `src-tauri/resources/bin/` en los instaladores Windows).
2. `app.path().resource_dir/` (respaldo directo).
3. Directorios listados en la variable de entorno `PATH` del sistema (comportamiento habitual en Linux con `clamav` y `smartmontools` del sistema).

### Directorio de datos (`app_data_dir`)
Corresponde al identificador `com.dtvurquiza.dtvcare`:
- `settings.json`: preferencias (`theme`, `usbShield`, `minimizeToTray`).
- `history.json`: hasta 200 registros cronológicos.
- `quarantine.json`: índice de archivos aislados.
- `quarantine/*.dtvq`: contenedores neutralizados de cuarentena.
- `clamav-db/`: bases de firmas descargadas por `freshclam` (`daily`, `main`, `bytecode`).
- `freshclam.conf`: archivo autogenerado apuntando a `database.clamav.net` y `clamav-db/`.

---

## 3. Especificación del formato `.dtvq`

```text
+------------------+-------------+--------------------------------------------+
| Bytes 0..3       | Byte 4      | Bytes 5..N                                 |
| Magic: "DTVQ"    | Versión: 1  | Carga útil original XOR clave en flujo     |
+------------------+-------------+--------------------------------------------+
```

- La verificación de integridad en restauración compara el **SHA-256** calculado al desofuscar contra el almacenado en `quarantine.json` antes de mover el fichero a su ruta original.

---

## Módulos añadidos en v2.0.0

| Módulo Rust | Responsabilidad |
| :--- | :--- |
| `realtime_shield.rs` | Observador `notify`, *debounce* de 1,5 s, cola secuencial, selección `clamdscan`/`clamscan`, acción (cuarentena/aviso) y estadísticas persistentes (`realtime_stats.json`). |
| `startup_manager.rs` | Lectura/conmutación de programas de inicio: `HKCU\...\Run` + `StartupApproved` (Windows) y `.desktop` con `Hidden` (Linux). |
| `network_diag.rs` | Diagnóstico de conectividad, latencias TCP, DNS, IP local y puerta de enlace con semáforo y consejos. |
| `auth.rs` | OAuth 2.0 + PKCE con servidor loopback efímero, sesión en `keyring`/bóveda AES-256-GCM, vinculación por código y envío de informes. |
| `health.rs` | Auditoría de seguridad de solo lectura y puntuación 0–100; informe técnico enriquecido. |

**Eventos en vivo añadidos:** `realtime-shield-status`, `realtime-threat-detected`, `tray-shield-toggled` y `auth-state-changed`.

**Configuración centralizada:** `branding.rs` / `branding.ts` contienen `DTV_API_BASE_URL`, el portal de vinculación y el Client ID de Google (`DTV_GOOGLE_CLIENT_ID` en compilación).

---

## Módulos y controles añadidos en v3.0.0

| Módulo | Responsabilidad |
| :--- | :--- |
| `tech_mode.rs` | Perfil Técnico 100 % exclusivo del propietario: verificación `Ed25519` (`ed25519-dalek`) sobre `dtv-tech.key` con `DTV_TECH_ED25519_PUBKEY`, hash privado `DTV_TECH_PIN_HASH` (deshabilitado si no está configurado), roles `owner` / `technician`, bloqueo 5/60 s, auto-bloqueo 30 min y `TechState::require()`. |
| `tech_diagnostics.rs` | Suite profunda sin drivers de kernel externos: estrés CPU (30/60 s) con detector de *Thermal Throttling* y corte a 92 °C, test RAM profundo (máx. 40 % libre, 3 pasadas), Disco Pro 4K IOPS + SMART log, batería eléctrica (W/V/ciclos/AC), auditoría TPM/Secure Boot/BitLocker/LUKS/licencia, traductor de 20 códigos BSOD, auditor de tareas/servicios, Red Pro (estabilidad/jitter + velocidad en memoria contra `speed.cloudflare.com`), monitor USB en vivo y generador de Hoja HTML/PDF con logotipo en Base64 y `escape_html` anti-XSS. |
| `commands.rs` (`public_settings`, `apply_settings_guard`) | Oculta `tech_pin_hash` siempre e `internal_notes` fuera de Modo Técnico; impide desactivar Escudo, USB, Piloto Automático o auto-actualizaciones cuando `client_lock_protection` está activo. |
| `src/views/HardwareBenchTab.tsx` | Banco de Pruebas interactivo (pantalla fullscreen, teclado ISO-ES, ratón/touchpad + doble clic fantasma, audio L/R/estéreo/barrido + micrófono 3 s en memoria, webcam FPS, USB en vivo y GPU WebGL 30 s). |

**Eventos adicionales:** `tech-mode-changed`, `tech-console-line`, `tech-thermal-tick`, `tech-usb-event`.

**Variables de compilación / GitHub Secrets:** `DTV_GOOGLE_CLIENT_ID`, `DTV_TECH_PIN_HASH`, `DTV_TECH_ED25519_PUBKEY`.
