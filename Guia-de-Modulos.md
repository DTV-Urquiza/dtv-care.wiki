# Guía de Módulos de DTV Care

La interfaz de **DTV Care** está organizada en seis secciones claras en la barra lateral, pensadas para que cualquier usuario entienda qué está ocurriendo en su equipo.

---

## 1. Inicio (Panel principal y Revisión en 1 Clic)

- **Semáforo doble:**
  - **Seguridad:** resume si ClamAV y sus firmas están activos, la fecha del último análisis y cuántas amenazas están aisladas.
  - **Salud del equipo:** combina el uso en vivo de CPU, memoria RAM, ocupación de almacenamiento y el peor estado S.M.A.R.T. detectado en tus discos.
- **Revisión Completa en 1 Clic:** encadena automáticamente tres pasos sin intervención manual:
  1. Análisis rápido antivirus (`clamscan`) sobre Descargas, Escritorio, Documentos y carpetas temporales.
  2. Lectura física S.M.A.R.T. de las unidades de almacenamiento (`smartctl`).
  3. Cálculo de archivos temporales recuperables sin borrar nada todavía.
- **Estado de herramientas nativas:** muestra si `clamscan`, `freshclam` y `smartctl` están listos y su versión detectada.

---

## 2. Antivirus

Ofrece tres modos de análisis ejecutados con **ClamAV** en segundo plano y progreso en vivo:

- **Análisis Rápido:** inspecciona las ubicaciones con mayor exposición a malware (*Descargas*, *Escritorio*, *Documentos* y carpetas temporales). Excluye automáticamente el almacén de cuarentena `.dtvq`.
- **Análisis Completo:** recorre toda la unidad principal del sistema (`C:\` en Windows; `/` en Linux excluyendo `/proc`, `/sys`, `/dev` y `/run`).
- **Análisis Personalizado:** permite seleccionar archivos o carpetas concretas con el diálogo nativo del sistema o arrastrando y soltando directamente (*drag & drop*) sobre la zona habilitada.
- **Actualizar firmas (`freshclam`):** descarga las últimas definiciones oficiales de ClamAV mostrando el progreso por fases y el número de versión actualizado.
- **Escudo USB:** cuando detecta un nuevo pendrive o disco externo, muestra una notificación nativa del sistema operativo y un aviso dentro de DTV Care para escanear esa unidad con un clic.
- **Acordeón técnico:** despliega la salida real de `clamscan` y `freshclam` para diagnóstico avanzado.

---

## 3. Doctor PC

Reúne tres bloques de mantenimiento y diagnóstico preventivo:

### A. Salud física de discos (S.M.A.R.T.)
- Consulta los sensores de unidades **NVMe**, **SATA SSD** y **HDD** mediante `smartctl -a -j`.
- Clasifica cada unidad con un semáforo comprensible:
  - **Verde (Óptimo):** temperatura normal, sin errores de medio ni sectores críticos.
  - **Ámbar (Precaución):** desgaste elevado (ej. `>= 70 %` en NVMe/SSD), temperatura alta (`>= 60 °C`) o primeros sectores reasignados. Conviene revisar copias de seguridad.
  - **Rojo (Crítico):** fallo S.M.A.R.T., errores de integridad, desgaste crítico (`>= 90 %`) o acumulación grave de sectores pendientes/incorregibles. Recomendamos hacer copia de seguridad urgente y contactar con el SAT de **DTV Urquiza S.L.**
- Si el usuario actual no tiene permisos para leer hardware de bajo nivel, muestra un respaldo básico mediante `sysinfo` y un botón directo para **relanzar con permisos elevados** (UAC en Windows o `pkexec` en Linux).

### B. Limpieza Segura en 2 Pasos
1. **Paso 1 — Analizar espacio:** mide el tamaño recuperable en *Temporales de usuario*, *Caché de miniaturas*, *Caché de navegadores* (Chrome, Edge, Firefox, Brave) y *Papelera* sin borrar ningún archivo.
2. **Paso 2 — Limpiar selección:** elimina únicamente las categorías marcadas por el usuario, omitiendo archivos en uso y sin seguir enlaces simbólicos ni tocar documentos, contraseñas o cookies.

### C. Actualizador de Programas
- Detecta actualizaciones disponibles usando el gestor nativo del sistema:
  - **Windows:** `winget` (`winget upgrade`).
  - **Linux:** `apt`, `dnf` y `flatpak`.
- Permite actualizar aplicaciones individuales, seleccionadas o todas a la vez (en Linux ofrece el comando asistido listo para copiar cuando la actualización requiere `sudo`).

---

## 4. Cuarentena (`.dtvq`)

- Muestra todos los archivos aislados automáticamente durante los análisis (o enviados manualmente).
- Cada elemento incluye: nombre original, archivo `.dtvq` generado, nombre de la amenaza, ruta original, fecha de aislamiento, tamaño y **hash SHA-256** copiable con un clic.
- Acciones disponibles:
  - **Restaurar** (con confirmación y verificación SHA-256 estricta antes de devolver el fichero a su carpeta original).
  - **Eliminar definitivamente** (borra el `.dtvq` del disco y su entrada en `quarantine.json`).

---

## 5. Historial

- Conserva los últimos **200 eventos** (análisis antivirus, revisiones en 1 clic, verificaciones EICAR, limpiezas y actualizaciones de firmas).
- Incluye filtros rápidos (*Todos*, *Escaneos*, *Limpiezas*, *Actualizaciones*) y barra de búsqueda por texto o fecha.

---

## 6. Ajustes y Soporte Técnico

- **Apariencia:** cambio instantáneo entre **Modo oscuro** (por defecto) y **Modo claro**.
- **Protección y segundo plano:** interruptores para activar o pausar el **Escudo USB** y **Minimizar a la bandeja del sistema** al cerrar la ventana.
- **Versión y actualizaciones:** consulta la API de GitHub Releases (`DTV-Urquiza/dtv-care`) para avisar si existe una versión más reciente.
- **Verificación del motor antivirus (EICAR):** crea un archivo de prueba estándar inofensivo, verifica que `clamscan` lo detecta y lo envía a Cuarentena.
- **Soporte DTV Urquiza S.L. (botón lateral):** abre el modal con dirección del taller en Sevilla, enlace web, botón de WhatsApp con contexto del estado del equipo y exportación del **Informe para el Técnico (`.txt`)**.

---

## Novedades de v2.0.0 por módulo

- **Inicio:** *Puntuación de Protección (0–100)* con acciones rápidas, interruptor del Escudo en Tiempo Real y *Revisión Completa en 1 Clic*.
- **Antivirus:** tarjeta destacada del **Escudo en Tiempo Real** sobre los análisis Rápido, Completo y Personalizado. Detalles en [Protección en Tiempo Real y Exclusiones](Proteccion-en-Tiempo-Real-y-Exclusiones).
- **Doctor PC (5 pestañas):**
  1. **Discos S.M.A.R.T.**
  2. **Limpieza Segura:** incluye cachés de instaladores/paquetes y el espacio liberado acumulado.
  3. **Actualizador** de programas.
  4. **Inicio del PC:** activa o desactiva programas de usuario que arrancan con el equipo (las entradas protegidas del sistema no se tocan).
  5. **Red y Seguridad:** semáforo *Óptima / Lenta / Sin conexión* (Internet, latencia, DNS, IP, puerta de enlace) y auditoría de seguridad con puntuación.
- **Ajustes (4 pestañas):** *Cuenta y Vinculación*, *Protección en Tiempo Real*, *General y Apariencia* (Claro por defecto, Oscuro o Seguir al sistema) y *Motor y Mantenimiento*.
