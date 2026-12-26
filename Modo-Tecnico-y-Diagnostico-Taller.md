# Modo Técnico y Diagnóstico de Taller (v3.0.0)

Desde **DTV Care v3.0.0**, el **Perfil de Técnico** es **100 % exclusivo del propietario (DTV Urquiza S.L.)**: **no existe ningún PIN de fábrica ni clave privada en el código fuente público**. Todas las operaciones técnicas están protegidas en el backend Rust mediante `TechState::require()`.

El cliente final ve una interfaz limpia y, si el taller ha activado el **Candado de Taller**, puede lanzar análisis y consultar el estado del equipo pero no puede desactivar las protecciones críticas.

---

## 1. Tres métodos exclusivos de desbloqueo

No existe ningún botón visible en el perfil cliente. Pulsa **`Ctrl + Shift + T`** desde cualquier pantalla o haz **5 clics rápidos** (< 2,5 s) sobre `DTV Care v3.0.0 · DTV Urquiza S.L.` al pie de **Ajustes** para abrir el modal de acceso técnico:

1. **A. Llave USB de Taller con firma `Ed25519` (`dtv-tech.key`):**
   - La aplicación embebe únicamente la **clave pública** (`DTV_TECH_ED25519_PUBKEY`, 64 caracteres hexadecimales).
   - Pulsa **«Detectar Llave USB de Taller»** (escanea automáticamente la raíz de las unidades extraíbles buscando `dtv-tech.key`) o selecciona el archivo manualmente.
   - Rust (`ed25519-dalek`) valida firma Ed25519, formato, tamaño máximo (16 KB), rechazo de enlaces simbólicos, `issued_at`, expiración opcional (`expires_at`) y ámbito de equipo (`device_scope`).
2. **B. PIN privado de compilación (`DTV_TECH_PIN_HASH`):**
   - Si no se ha inyectado `DTV_TECH_PIN_HASH` en compilación (ni definido un PIN local por equipo una vez autenticado), el acceso por PIN queda **deshabilitado por seguridad** (`UnlockError::PinDisabled`).
   - Almacenado como `v1$<sal_hex_16B>$<hash_hex_32B>` con **20 000 rondas** de SHA-256 y comparación en tiempo constante (`security::constant_time_eq`).
   - **Protección anti fuerza bruta:** 5 intentos fallidos consecutivos → bloqueo de **60 segundos**.
3. **C. Cuenta autorizada de `dtvurquiza.com`:**
   - Al iniciar sesión en *Ajustes → Cuenta Google / dtvurquiza.com* con una cuenta cuyo `role` en la tabla `dtv_users` sea `'owner'` o `'technician'`, **Taller DTV** se desbloquea automáticamente y se revoca al cerrar sesión.

```sql
UPDATE dtv_users SET role = 'owner' WHERE email = 'propietario@dtvurquiza.com';
-- o para un técnico autorizado:
UPDATE dtv_users SET role = 'technician' WHERE email = 'tecnico@dtvurquiza.com';
```

### Generar tus credenciales y secretos en 1 comando

El repositorio incluye el script sin dependencias externas [`scripts/generate-dtv-tech-credentials.mjs`](https://github.com/DTV-Urquiza/dtv-care/blob/main/scripts/generate-dtv-tech-credentials.mjs) (Node.js ≥ 22):

```bash
node scripts/generate-dtv-tech-credentials.mjs \
  --pin TU_PIN_DE_6_A_12_DIGITOS \
  --owner "DTV Urquiza S.L." \
  --out ./dtv-secretos-locales
```

El script genera:
- `dtv-tech.key` → cópialo a la **raíz de tu pendrive USB** de taller.
- `dtv-tech-private.pem` → **guárdalo fuera del repositorio** (nunca lo subas ni lo compartas; `.gitignore` bloquea `*.key`, `dtv-tech*.pem` y `.env.local`).
- Imprime en consola los dos valores listos para pegar en **GitHub → Settings → Secrets and variables → Actions**:
  - `DTV_TECH_PIN_HASH`
  - `DTV_TECH_ED25519_PUBKEY`

### Sesión segura en memoria

- **Solo en memoria:** cerrar DTV Care cierra siempre el Perfil Técnico.
- **Auto-bloqueo por inactividad:** 30 minutos.
- **Barra ámbar superior:** `MODO TÉCNICO DTV URQUIZA · Auto-bloqueo en X min · <método> · Salir`.
- **Re-bloqueo automático de drivers críticos:** al salir, expirar o reiniciar la app, `technician_unlock_critical_drivers` vuelve a `false`.

---

## 2. Configurar Equipo del Cliente y Candado de Taller

En **Taller DTV → Control Técnico Avanzado** dispones del panel **«Configurar Equipo del Cliente (Pre-entrega)»**:

- **Ficha del equipo/orden:** alias o nombre del cliente, nº de orden de taller / referencia, fecha de entrega/revisión y **notas internas** (ocultas en el Perfil Cliente mediante `public_settings()`).
- **Candado de Taller (`client_lock_protection`):** cuando está activo, el cliente puede revisar el estado y lanzar análisis, pero **no puede desactivar** el Piloto Automático, el Escudo en Tiempo Real, la protección USB ni las actualizaciones automáticas (ni desde la interfaz ni desde la bandeja del sistema; protegido en Rust con `apply_settings_guard()`). Aparece un aviso discreto: *«Protegido por configuración de taller DTV Urquiza»*.
- **Frecuencia de mantenimiento automático:** `3`, `7`, `14` o `30` días.
- **Exclusiones, carpetas vigiladas, desbloqueo temporal de drivers críticos, política de notificaciones y PIN local por equipo.**

---

## 3. Las 5 pestañas de «Taller DTV»

### 1. Inventario y Presupuesto
- Fabricante, modelo, número de serie, placa base, BIOS, CPU y RAM total.
- **Mapa exacto de ranuras de RAM** (WMI en Windows; `/sys/class/dmi/id/*` y `dmidecode` opcional vía `pkexec` en Linux).
- **Auditoría de Firmware, Seguridad y Licencia:** TPM 2.0, Secure Boot, BitLocker / LUKS, estado de activación de Windows (sin mostrar claves), versión exacta del SO y *uptime*.
- Botón **«Copiar ficha para presupuesto»**.

### 2. Periféricos, Disco, Batería y Red Pro
- **Batería y cargador eléctrico:** tasa real en vatios (**W / mW**), voltaje (**V**), ciclos, salud %, estado AC y diagnóstico automático (p. ej. cargador flojo si está en AC descargándose).
- **Disco Pro:** benchmark secuencial seguro (128 MB, archivo temporal eliminado siempre) + **lectura aleatoria 4K (IOPS / MB/s)** + auto-test S.M.A.R.T. corto y lectura de log (`smartctl` / `nvme smart-log`).
- **Red Pro:** Wi-Fi (SSID, señal %, banda/canal, velocidad de enlace), DNS, puertos TCP locales en escucha, **test de estabilidad y microcortes** (20 sondeos TCP midiendo latencia media, *jitter* y % de pérdida) y **test orientativo de descarga** cancelable en memoria contra `speed.cloudflare.com` (HTTPS estricto, sin redirecciones).

### 3. Estabilidad, BSOD y Reparación SO
- **Traductor inteligente de BSOD:** interpreta automáticamente 20 códigos de parada frecuentes (p. ej. `0x1A MEMORY_MANAGEMENT`, `0x116 VIDEO_TDR_FAILURE`, `0x7B INACCESSIBLE_BOOT_DEVICE`, `0xEF CRITICAL_PROCESS_DIED`) en diagnóstico práctico de taller.
- **Minidumps (Windows)** y **`journalctl` / `systemd-analyze blame` (Linux)**.
- **Auditor de persistencia (solo lectura):** tareas programadas activas del usuario (`Get-ScheduledTask` / `systemctl --user list-timers` / `crontab -l`) y servicios de terceros en ejecución.
- **Reparación supervisada del SO:**
  - Windows (UAC puntual con `.ps1` constante + `.json`): `DISM /RestoreHealth`, `sfc /scannow`, **`chkdsk C: /scan`** (online no destructivo), **limpieza de caché de Windows Update** (`SoftwareDistribution\Download`), **reparar pila de red** (`ipconfig /flushdns`, `netsh winsock reset`, `netsh int ip reset`), `powercfg /batteryreport` y `mdsched.exe`.
  - Linux: `systemd-analyze blame`, `systemctl --failed`, `nvme smart-log` y recarga de red.

### 4. Banco de Pruebas (interactivo + estrés)
Cada módulo guarda su estado (**Aprobado / Fallo / No probado**) y nota técnica para el informe final:
1. **Pantalla (fullscreen):** 10 patrones (Rojo, Verde, Azul, Blanco, Negro, Grises 25 %/50 %/75 %, degradado de banding y cuadrícula de geometría); flechas/clic para avanzar y `Esc` para salir.
2. **Teclado ISO-ES:** mapa completo incluyendo `Ñ`, `F1–F12`, flechas, bloque numérico y modificadores, con código en vivo y **alerta de tecla repetida/enganchada**.
3. **Ratón y Touchpad:** botones izquierdo, derecho, central, laterales, scroll, lienzo de suavidad y **detector de doble clic fantasma (< 60 ms)**.
4. **Audio Estéreo y Micrófono:** Web Audio API (*Solo Izquierdo*, *Solo Derecho*, *Estéreo*, *Barrido*) + vúmetro en vivo y **grabación/reproducción de 3 s en memoria** (sin escribir archivos).
5. **Webcam:** selector de cámara, vista previa local, resolución real y FPS en vivo (libera el stream al cerrar).
6. **Puertos USB en tiempo real:** escucha inserciones/extracciones vía backend Rust con nombre y hora.
7. **CPU Stress + Detector de *Thermal Throttling*:** carga multinúcleo controlada de **30 o 60 s** en Rust puro con gráfica SVG en vivo (temperatura y frecuencia/uso), alerta si detecta throttling (> 85 °C con caída sostenida de frecuencia) y **corte de emergencia a 92 °C** (requiere sensores térmicos y no inicia si ya está ≥ 85 °C).
8. **GPU Stress ligero (WebGL):** canvas WebGL de 30 s midiendo FPS medios, mínimos y estabilidad visual sin dependencias externas.
9. **Test de RAM profundo (Rust puro):** selector `256 MB / 512 MB / 1 GB` limitado automáticamente a **máx. 40 % de la RAM libre**, 3 pasadas (`0x00/0xFF`, `0x55/0xAA`, PRNG) verificando 0 errores de bit.

### 5. Control Técnico Avanzado
Incluye *Configurar Equipo del Cliente*, exclusiones, carpetas vigiladas, desbloqueo temporal de drivers críticos, prueba EICAR, gestión de PIN local, exportación de informes y consola de logs crudos.

---

## 4. Hoja de Diagnóstico Imprimible (HTML/PDF) e Informe `.txt`

Desde la cabecera de **Taller DTV** puedes pulsar **«Generar Hoja de Diagnóstico de Taller»**:
- Exporta un **HTML auto-contenido listo para imprimir o guardar como PDF** con el logotipo de DTV Urquiza S.L. embebido en Base64, datos del cliente/orden, ranuras de RAM, tabla semáforo del Banco de Pruebas, batería/disco/temperaturas/firmware/BSOD y pie oficial (*Calle Urquiza, 3, Local 1, 41003, Sevilla · 657 914 376 · dtvurquiza.com*).
- Opción **«Incluir notas internas»** desactivada por defecto al entregar la hoja al cliente.
- Escapado HTML estricto (`escape_html`) anti-XSS en todos los campos dinámicos.
- Se mantiene también la exportación clásica del informe técnico completo en `.txt`.
