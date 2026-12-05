# Instalación y Primeros Pasos

Esta guía explica cómo instalar **DTV Care** en Windows o Linux y dejar operativos todos sus motores en menos de dos minutos.

---

## 1. Instalación en Windows 10 / 11 (x64)

1. Descarga el instalador más reciente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases):
   - **`DTV.Care_1.0.1_x64-setup.exe`** (instalador NSIS recomendado para la mayoría de usuarios).
   - **`DTV.Care_1.0.1_x64_en-US.msi`** (instalador MSI para despliegue corporativo o empresarial).
2. Haz doble clic en el instalador y sigue el asistente (no necesitas abrir la terminal ni instalar nada aparte).
3. Los instaladores oficiales para Windows **ya incluyen empaquetados** los binarios portátiles de **ClamAV** (`clamscan.exe`, `freshclam.exe` y sus DLLs) y **`smartctl.exe`**.

> **Nota sobre Windows SmartScreen:** si la firma de código aún no es reconocida por reputación de Microsoft Defender SmartScreen, pulsa *Más información → Ejecutar de todas formas* tras comprobar que el instalador procede del repositorio oficial `DTV-Urquiza/dtv-care`.

---

## 2. Instalación en Linux (sin terminal)

Descarga el paquete correspondiente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases):

- **Paquete `.deb` (Ubuntu, Debian, Linux Mint, Pop!_OS — recomendado):**
  - Archivo: **`DTV.Care_1.0.1_amd64.deb`**
  - Haz **doble clic** sobre el archivo para abrirlo con el gestor gráfico de software de tu sistema e instálalo normalmente.
  - El paquete declara automáticamente `clamav` y `smartmontools` como dependencias, por lo que **Linux instalará todo solo sin tener que abrir la terminal**.
- **Binario portátil `.AppImage` (cualquier distribución compatible):**
  - Archivo: **`DTV.Care_1.0.1_amd64.AppImage`**
  - Activa el permiso de ejecución desde las propiedades del archivo (clic derecho → *Propiedades → Permisos → Permitir ejecutar*) y ábrelo con doble clic.
  - Si el sistema aún no tiene `clamav` o `smartmontools`, en **Inicio → Estado de dependencias del sistema** verás el botón **"Instalar componentes automáticamente"**: al pulsarlo se abrirá la ventana gráfica normal de contraseña (`pkexec`) y DTV Care instalará todo por ti sin abrir la terminal.

---

## 3. Primera apertura automática

Cuando abras **DTV Care** por primera vez (tanto en Windows como en Linux):

1. **Preparación automática de firmas antivirus:** si el motor ClamAV está listo pero aún no existe la base de firmas en `app_data_dir/clamav-db`, DTV Care lanzará `freshclam` automáticamente en segundo plano y verás el aviso **«Preparando protección inicial por primera vez...»** con su barra de progreso en **Inicio** (no necesitas pulsar ningún botón).
2. **Comprueba la tarjeta de herramientas en *Inicio*:** una vez finalizada la descarga inicial, `clamscan`, `freshclam` y `smartctl` figurarán en verde.
3. **(Opcional) Verifica la detección con la prueba EICAR:**
   - Ve a **Ajustes** y pulsa **Prueba segura de antivirus (EICAR)**.
   - DTV Care creará el fichero estándar de prueba inofensivo, lo analizará con `clamscan` y lo enviará a **Cuarentena (`.dtvq`)**.
4. **Escudo USB y minimizado a bandeja:**
   - En **Ajustes**, ambos vienen activados por defecto (`usbShield: true`, `minimizeToTray: true`). Al conectar un pendrive recibirás una notificación nativa y un aviso rápido en la aplicación.
5. **Lectura física S.M.A.R.T. de discos:**
   - Si en **Doctor PC** aparece un aviso indicando que faltan privilegios para leer sensores físicos, pulsa el botón **Relanzar con permisos de administrador** (UAC en Windows o `pkexec` en Linux).
