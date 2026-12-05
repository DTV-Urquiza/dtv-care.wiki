# Instalación y Primeros Pasos

Esta guía explica cómo instalar **DTV Care** en Windows o Linux y dejar operativos todos sus motores en menos de dos minutos.

---

## 1. Instalación en Windows 10 / 11 (x64)

1. Descarga el instalador más reciente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases):
   - **`DTV Care_1.0.0_x64-setup.exe`** (instalador NSIS recomendado para la mayoría de usuarios).
   - **`DTV Care_1.0.0_x64_en-US.msi`** (instalador MSI para despliegue corporativo o empresarial).
2. Ejecuta el instalador y sigue el asistente.
3. Los instaladores oficiales para Windows **ya incluyen empaquetados** los binarios portátiles de **ClamAV** (`clamscan.exe`, `freshclam.exe` y sus DLLs) y **`smartctl.exe`**, por lo que no necesitas instalar software adicional.

> **Nota sobre Windows SmartScreen:** si la firma de código aún no es reconocida por reputación de Microsoft Defender SmartScreen, pulsa *Más información → Ejecutar de todas formas* tras comprobar que el instalador procede del repositorio oficial `DTV-Urquiza/dtv-care`.

---

## 2. Instalación en Linux (Ubuntu, Debian, Fedora y genérico)

1. Descarga el paquete correspondiente desde [GitHub Releases](https://github.com/DTV-Urquiza/dtv-care/releases):
   - **`.deb`** para Ubuntu, Debian, Linux Mint o Pop!_OS:
     ```bash
     sudo apt install ./dtv-care_*.deb
     ```
   - **`.AppImage`** para cualquier distribución compatible:
     ```bash
     chmod +x DTV-Care_*.AppImage
     ./DTV-Care_*.AppImage
     ```
2. Instala las herramientas nativas del sistema que utiliza DTV Care:
   - **Ubuntu / Debian:**
     ```bash
     sudo apt update && sudo apt install -y clamav smartmontools
     ```
   - **Fedora / RHEL:**
     ```bash
     sudo dnf install -y clamav clamav-update smartmontools
     ```

---

## 3. Primera configuración recomendada

Una vez abras **DTV Care** por primera vez:

1. **Comprueba la tarjeta de herramientas en *Inicio*:** verás el estado de `clamscan`, `freshclam` y `smartctl`.
2. **Descarga la base de firmas antivirus:**
   - Ve a la pestaña **Antivirus** y pulsa **Actualizar firmas**.
   - `freshclam` descargará automáticamente las bases oficiales (`daily`, `main`, `bytecode`) en la carpeta privada de datos de DTV Care (`app_data_dir/clamav-db`).
3. **(Opcional) Verifica la detección con la prueba EICAR:**
   - Ve a **Ajustes** y pulsa **Prueba segura de antivirus (EICAR)**.
   - DTV Care creará el fichero estándar de prueba inofensivo, lo analizará con `clamscan` y lo enviará a **Cuarentena (`.dtvq`)**.
4. **Activa el Escudo USB y minimizado a bandeja:**
   - En **Ajustes**, ambos vienen activados por defecto (`usbShield: true`, `minimizeToTray: true`). Al conectar un pendrive recibirás una notificación nativa y un aviso rápido en la aplicación.
5. **Lectura física S.M.A.R.T. de discos:**
   - Si en **Doctor PC** aparece un aviso indicando que faltan privilegios para leer sensores físicos, pulsa el botón **Relanzar con permisos de administrador** (UAC en Windows o `pkexec` en Linux).
