# Instalación y Primeros Pasos

Esta guía explica cómo instalar **DTV Care** en Windows o Linux y dejar operativos todos sus motores en menos de dos minutos.

---

## 1. Instalación en Windows 10 / 11 (x64)

1. Descarga el instalador más reciente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases):
   - **`DTV.Care_2.0.0_x64-setup.exe`** (instalador NSIS recomendado para la mayoría de usuarios).
   - **`DTV.Care_2.0.0_x64_en-US.msi`** (instalador MSI para despliegue corporativo o empresarial).
2. Haz doble clic en el instalador y sigue el asistente (no necesitas abrir la terminal ni instalar nada aparte).
3. Los instaladores oficiales para Windows **ya incluyen empaquetados** los binarios portátiles de **ClamAV** (`clamscan.exe`, `freshclam.exe` + DLLs + `certs/`) y **`smartctl.exe`**.

> **Nota sobre Windows SmartScreen:** si la firma de código aún no es reconocida por reputación de Microsoft Defender SmartScreen, pulsa *Más información → Ejecutar de todas formas* tras comprobar que el instalador procede del repositorio oficial `DTV-Urquiza/dtv-care`.

---

## 2. Instalación en Linux (sin terminal)

Descarga el paquete correspondiente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases) (o compila `.rpm` localmente para Fedora):

- **Paquete `.rpm` (Fedora / RHEL / Rocky):**
  - Archivo: **`DTV.Care-2.0.0-1.x86_64.rpm`**
  - Declara automáticamente `clamav`, `clamav-freshclam` y `smartmontools` como dependencias. Instálalo con doble clic desde GNOME Software / Discover o con `sudo dnf install ./DTV.Care-2.0.0-1.x86_64.rpm`.
- **Paquete `.deb` (Ubuntu, Debian, Linux Mint, Pop!_OS — recomendado):**
  - Archivo: **`DTV.Care_2.0.0_amd64.deb`**
  - Haz **doble clic** sobre el archivo para abrirlo con el gestor gráfico de software de tu sistema e instálalo normalmente.
  - El paquete declara automáticamente `clamav`, `clamav-freshclam` y `smartmontools` como dependencias, por lo que **Linux instalará todo solo sin tener que abrir la terminal**.
- **Binario portátil `.AppImage` (cualquier distribución compatible):**
  - Archivo: **`DTV.Care_2.0.0_amd64.AppImage`**
  - Activa el permiso de ejecución desde las propiedades del archivo (clic derecho → *Propiedades → Permisos → Permitir ejecutar*) y ábrelo con doble clic.
  - Si el sistema aún no tiene `clamav`, `clamav-freshclam` o `smartmontools`, en **Inicio → Estado de dependencias y firmas ClamAV** verás el botón **"Instalar componentes automáticamente"**: al pulsarlo se abrirá la ventana gráfica normal de contraseña (`pkexec`) y DTV Care instalará todo por ti sin abrir la terminal.

---

## 3. Primera apertura: Licencia GPLv3, Privacidad Local y firmas ClamAV

Cuando abras **DTV Care** por primera vez (tanto en Windows como en Linux):

1. **Pantalla de Acuerdo de Licencia (GNU GPLv3) y Privacidad 100 % Local:** antes de iniciar cualquier análisis o conexión, DTV Care muestra de forma transparente su compromiso de cero telemetría (todo se analiza en local; únicamente descarga firmas de `database.clamav.net` y consulta opcionalmente nuevas versiones en GitHub). Marca la casilla y pulsa **Aceptar y continuar** (podrás volver a consultarla cuando quieras desde **Ajustes → Licencia y Privacidad**).
2. **Preparación automática de firmas antivirus:** una vez aceptado el acuerdo, DTV Care genera `freshclam.conf` en tu carpeta de usuario (`app_data_dir`) sin necesidad de permisos `root` ni rutas a `/var/log`, y descarga las firmas iniciales en `app_data_dir/clamav-db` mostrando el progreso en **Inicio**. En Linux, si ya existen firmas válidas en `/var/lib/clamav`, las usa temporalmente en modo lectura para que puedas escanear desde el minuto 1.
3. **Comprueba la tarjeta de herramientas en *Inicio*:** una vez finalizada la descarga inicial, `clamscan`, `freshclam` y `smartctl` figurarán en verde.
4. **(Opcional) Verifica la detección con la prueba EICAR:**
   - Ve a **Ajustes** y pulsa **Prueba segura de antivirus (EICAR)**.
   - DTV Care creará el fichero estándar de prueba inofensivo, lo analizará con `clamscan` y lo enviará a **Cuarentena (`.dtvq`)**.
5. **Escudo USB y minimizado a bandeja:**
   - En **Ajustes**, ambos vienen activados por defecto (`usbShield: true`, `minimizeToTray: true`). Al conectar un pendrive recibirás una notificación nativa y un aviso rápido en la aplicación.
6. **Lectura física S.M.A.R.T. de discos:**
   - Pulsa **Analizar salud S.M.A.R.T.** en **Doctor PC**. DTV Care siempre se ejecuta como usuario normal; si `smartctl` necesita permisos, se pide la contraseña **una sola vez** (`pkexec` en Linux o UAC en Windows) y **solo para leer los discos**. El resultado se guarda en memoria durante la sesión (con la hora de la última lectura) y puedes repetirlo con **Volver a comprobar discos**.

---

## Primer arranque en v2.0.0

1. Acepta la Licencia y la Política de Privacidad (v2.0.0): la protección es 100 % local y iniciar sesión con Google es opcional.
2. DTV Care queda configurado para **iniciar con el equipo, minimizado en la bandeja** y con el **Escudo en Tiempo Real** activo. Puedes cambiarlo en *Ajustes → General y Apariencia*.
3. El tema inicial es **Claro**; elige Oscuro o Seguir al sistema en *Ajustes*.
4. Si quieres, vincula tu cuenta en *Ajustes → Cuenta y Vinculación*.
