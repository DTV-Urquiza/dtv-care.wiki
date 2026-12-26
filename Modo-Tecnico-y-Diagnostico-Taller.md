# Modo Técnico y Diagnóstico de Taller (v2.2.0)

Desde **DTV Care v2.2.0**, el **Perfil Cliente** y el **Perfil de Técnico** están completamente separados tanto en interfaz como en el backend Rust (`src-tauri/src/tech_mode.rs` y `src-tauri/src/tech_diagnostics.rs`).

El cliente final nunca ve opciones avanzadas, logs técnicos crudos, prueba EICAR, exclusiones manuales ni herramientas del sistema operativo. El personal de **DTV Urquiza S.L.** dispone de un panel completo llamado **Taller DTV** sin instalar drivers de kernel de terceros (cero `WinRing0`, cero riesgo de BSOD por herramientas de diagnóstico).

---

## 1. Cómo activar el Perfil de Técnico (oculto)

No existe ningún botón ni enlace visible en la interfaz normal del cliente. Hay tres formas de activar la sesión técnica:

1. **Atajo global dentro de la app:** pulsa **`Ctrl + Shift + T`** desde cualquier pantalla.
2. **Gesto oculto en Ajustes:** haz **5 clics rápidos** (en menos de 2,5 s) sobre el texto `DTV Care v2.2.0 · DTV Urquiza S.L.` al pie de **Ajustes**.
3. **Cuenta de técnico (`dtvurquiza.com`):** inicia sesión en *Ajustes → Cuenta Google / dtvurquiza.com* con un usuario cuyo campo `role` en la tabla `dtv_users` sea `'technician'`. El Perfil Técnico se activa sin pedir PIN y se revoca al cerrar sesión.

Para asignar el rol a un técnico en la base de datos MySQL/MariaDB:

```sql
UPDATE dtv_users SET role = 'technician' WHERE email = 'tecnico@dtvurquiza.com';
```

---

## 2. PIN de fábrica, cambio y configuración en compilación

- **PIN de fábrica (taller):** **`246800`**
- **Cómo se almacena:** formato `v1$<sal_hex_16B>$<hash_hex>`, endurecido con **20 000 rondas** de SHA-256 (`SHA256(h || salt || pin)` tras `SHA256(salt || pin)`) y comparado en tiempo constante (`security::constant_time_eq`). El PIN nunca se guarda ni se transmite en texto plano.
- **Cómo cambiarlo desde la aplicación:**
  1. Entra en **Taller DTV → Control Técnico Avanzado → PIN técnico**.
  2. Introduce el PIN actual (solo obligatorio si entraste por PIN) y un nuevo PIN de **6 a 12 dígitos**.
  3. Pulsa **Cambiar PIN**. Solo se guarda el nuevo hash con sal aleatoria en `settings.json` (`tech_pin_hash`), oculto al frontend mediante `public_settings()`.
  4. Para volver al valor de fábrica de la compilación, pulsa **Restaurar PIN de fábrica**.
- **Cómo fijar otro PIN en compilación / CI:** define la variable de entorno (o secreto de GitHub Actions) `DTV_TECH_PIN_HASH` con el hash `v1$<sal_hex_32chars>$<hash_hex_64chars>`. Puedes generarlo así:

```bash
python3 - <<'EOF'
import hashlib, os
salt = os.urandom(16)
pin = b"TU_NUEVO_PIN"
h = hashlib.sha256(salt + pin).digest()
for _ in range(20000):
    h = hashlib.sha256(h + salt + pin).digest()
print(f"v1${salt.hex()}${h.hex()}")
EOF
```

### Protección anti fuerza bruta y anti-olvido

- **5 intentos fallidos consecutivos** → bloqueo temporal de **60 segundos** (incluso frente al PIN correcto).
- **Sesión exclusivamente en memoria:** cerrar DTV Care cierra siempre el Modo Técnico.
- **Auto-bloqueo por inactividad:** se desactiva automáticamente tras **30 minutos** sin interacción.
- **Barra ámbar superior:** indica los minutos restantes y ofrece el botón **«Salir de Modo Técnico»**.
- **Re-bloqueo automático de drivers críticos:** al salir, al expirar por inactividad o al arrancar la app, `technician_unlock_critical_drivers` vuelve a `false`.
- **Autorización real en Rust:** todos los comandos `tech_*`, exclusiones, carpetas manuales del escudo, prueba EICAR, instalación de drivers críticos y exportación del informe completo validan `TechState::require()` en el backend.

---

## 3. Las 4 pestañas de «Taller DTV»

Al activarse el Perfil Técnico aparece en el menú lateral la sección **Taller DTV**:

### 1. Inventario y Presupuesto
- Fabricante y modelo del equipo, número de serie, placa base, fabricante/versión/fecha de BIOS, CPU y RAM total.
- **Mapa exacto de ranuras de RAM:** ranuras totales, módulos instalados (capacidad, velocidad MHz, fabricante y part number) y **ranuras libres disponibles**.
  - En **Windows:** consulta WMI en solo lectura (`Win32_ComputerSystem`, `Win32_BaseBoard`, `Win32_BIOS`, `Win32_PhysicalMemoryArray`, `Win32_PhysicalMemory`).
  - En **Linux:** lee `/sys/class/dmi/id/*` y ofrece lectura opcional de ranuras y número de serie con `dmidecode` vía `pkexec`.
- Botón **«Copiar ficha para presupuesto»** en texto plano listo para pegar en el parte de taller o presupuesto.

### 2. Estabilidad y BSOD
- **Windows (solo lectura):** índice de fiabilidad (`Win32_ReliabilityStabilityMetrics`), últimos fallos (`Win32_ReliabilityRecords`), pantallazos azules (`BugCheck` / `WER-SystemErrorReporting`, ID `1001`) y apagados inesperados (`Kernel-Power`, ID `41`) de los últimos 30 días, además del listado de `.dmp` en `C:\Windows\Minidump` (nombre, fecha y tamaño).
- **Linux:** últimos 40 errores críticos de este arranque (`journalctl -p 3 -xb --no-pager -n 40`), resumen de arranque (`systemd-analyze`) y top 15 servicios más lentos (`systemd-analyze blame`).
- **Impacto en Perfil Cliente:** si hay cierres inesperados en los últimos 14 días, el cliente ve únicamente una tarjeta en lenguaje llano (*«Tu ordenador sufrió cierres inesperados recientemente — Llámanos al 657 914 376 para revisarlo»*). Todo el detalle técnico vive en *Taller DTV*.

### 3. Reparación y Pruebas de Banco
Todas las acciones destructivas o intensivas piden confirmación explícita:
- **Herramientas nativas del SO (Windows, elevación UAC puntual con script `.ps1` constante + `.json`):**
  - `DISM /Online /Cleanup-Image /RestoreHealth` con salida en vivo en la consola técnica.
  - `sfc /scannow` con salida en vivo en la consola técnica.
  - `powercfg /batteryreport` guardado en `app_data_dir/reports/` con botón para abrirlo (confinado a esa carpeta).
  - `mdsched.exe` para programar el Diagnóstico de Memoria de Windows al reiniciar.
- **Herramientas nativas del SO (Linux):**
  - `systemd-analyze blame` (top 15).
  - `systemctl --failed --no-pager`.
  - `nvme smart-log` sobre unidades NVMe (si `nvme-cli` está instalado; `pkexec` solo si faltan permisos).
- **Benchmark seguro de disco (Rust puro):** escribe y lee un archivo temporal de **128 MB** en bloques de 4 MB dentro de `app_data_dir/bench-tmp/` (con `O_DIRECT` / `FILE_FLAG_NO_BUFFERING` cuando el sistema lo permite y `POSIX_FADV_DONTNEED` como respaldo), clasifica la velocidad (HDD moribundo / saturado / SSD SATA / NVMe) y **borra siempre el archivo al terminar**.
- **Auto-test S.M.A.R.T. corto:** valida la ruta del disco contra `security::is_valid_block_device`, lanza `smartctl -t short -- <dev>` y permite consultar el progreso y el último resultado.
- **Test de Estrés Térmico controlado (60 s, Rust puro):** carga todos los hilos de CPU monitorizando sensores térmicos cada segundo. Por seguridad:
  - No se inicia si no hay ningún sensor térmico disponible o si el equipo ya parte en **≥ 85 °C**.
  - **Parada automática obligatoria si cualquier sensor supera 92 °C**, además del botón instantáneo **PARAR AHORA**.
  - Limpieza garantizada de hilos mediante guard RAII (`BurnGuard`).
- **Wi-Fi y red avanzada:** intensidad de señal (%), velocidad de enlace y estándar (`netsh wlan show interfaces` / `nmcli`), tiempos de resolución DNS y listado de puertos TCP locales en escucha (`netstat -ano` / `ss -ltnH`).

### 4. Control Técnico Avanzado
Reúne las opciones retiradas de *Ajustes* del cliente:
- Controles granulares del Escudo en Tiempo Real, firmas ClamAV, mantenimiento semanal, bandeja, USB y notificaciones.
- **Desbloqueo temporal de drivers críticos** (GPU, NVMe/SATA/RAID, BIOS/UEFI) protegido por doble barrera y re-bloqueo automático al salir.
- Nombre del equipo y `Google OAuth Client ID` opcional.
- Carpetas adicionales vigiladas y lista de exclusiones manuales.
- Botón de actualización manual de firmas ClamAV, mantenimiento semanal forzado, **prueba EICAR**, licencia y restablecimiento de ajustes.
- **Cambio y restauración de PIN técnico**.
- **Exportar Informe Técnico Completo (`.txt`)**: incluye además del informe estándar el inventario, la estabilidad/BSOD y la red avanzada.
- **Consola de logs crudos** (oculta completamente en Perfil Cliente).
