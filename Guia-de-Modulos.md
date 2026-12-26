# Guía de Módulos de DTV Care (v3.0.0)

La interfaz de **DTV Care v3.0.0** para clientes finales se organiza en **5 pilares claros** desde la barra lateral, con Modo Claro por defecto y Modo Oscuro opcional. Al activar el Perfil de Técnico exclusivo se añade el sexto pilar **[Taller DTV](Modo-Tecnico-y-Diagnostico-Taller)**.

---

## 1. Inicio (Panel principal)
- **Medidor circular animado de Puntuación de Protección (0–100)** con estado claro (*Tu equipo está protegido* / *Hay X detalle(s) por revisar*).
- **Pastilla en vivo de Piloto Automático:** indica que firmas, aplicación (SHA-256) y escudo están al día.
- **Revisión Inteligente en 1 Clic (4 fases):**
  1. *Virus y amenazas* (`clamscan`).
  2. *Basura y velocidad* (cálculo de temporales seguros).
  3. *Hardware y drivers* (chequeo de 7 componentes + consulta oficial).
  4. *Red y seguridad* (latencia, DNS, cortafuegos y puntuación).
- **Cuadrícula Bento (2×3):** accesos rápidos a *Escudo en Tiempo Real*, *Análisis Antivirus*, *Chequeo de Hardware*, *Drivers Seguros*, *Limpieza y Programas* y *Soporte Taller DTV (`657 914 376`)*.
- Si el técnico activó el **Candado de Taller**, el interruptor del Escudo en Tiempo Real aparece protegido con un icono de candado (*«Protegido por configuración de taller DTV Urquiza»*).

---

## 2. Protección (Antivirus + Escudo Cero Configuración)
- Cabecera de **Escudo Activo** con interruptor grande (protegido si el Candado de Taller está activo) y resumen del número de ubicaciones vigiladas automáticamente.
- **Modos de análisis:** *Rápido*, *Completo* y *Personalizado* con zona *drag & drop*.
- Actualización manual opcional de firmas `freshclam` (además de la sincronización automática cada 6 h).

---

## 3. Mantenimiento y Hardware (6 sub-pestañas)

### 3.1 Chequeo de Hardware (7 bloques)
1. **Procesador (CPU):** modelo, núcleos, frecuencia, uso y errores críticos (WHEA en Windows).
2. **Memoria RAM:** capacidad, uso y **test rápido seguro de integridad** (bloques temporales de 64 MB liberados al instante).
3. **Discos Duros / SSD:** salud S.M.A.R.T. y aviso por espacio crítico (< 10 %).
4. **Batería:** salud real (capacidad actual frente a diseño en portátiles; aviso neutral en PC de sobremesa). < 65 % → Ámbar; < 45 % → Rojo.
5. **Temperaturas y refrigeración:** > 80 °C → Ámbar; > 90 °C → Rojo.
6. **Tarjeta gráfica (GPU):** modelo y estado del controlador.
7. **Red, Wi-Fi, Audio, Bluetooth, Webcam y USB:** incluye botón **«Probar altavoces»** (tono suave vía Web Audio API).

Si cualquier componente marca **Ámbar** o **Rojo**, aparece una tarjeta destacada con los fallos en lenguaje claro y botones para **Llamar al 657 914 376**, **Enviar diagnóstico por WhatsApp**, **Guardar Informe (`.txt`)** y la dirección del taller (**Calle Urquiza, 3, Local 1, 41003, Sevilla**).

### 3.2 Discos (Salud S.M.A.R.T.)
Lectura física detallada NVMe / SATA / HDD con `smartctl -a -j` bajo demanda (sin elevar toda la aplicación).

### 3.3 Drivers Seguros (Anti-BSOD)
- **Solo fuentes oficiales:** Windows Update WHQL (en Windows) y LVFS `fwupdmgr` + repositorios oficiales (en Linux). Nunca controladores de terceros.
- **Doble barrera anti-pantallazos azules:**
  - **Drivers Seguros (Verde):** audio, impresoras, Bluetooth, Wi-Fi, lectores, cámara, teclado/ratón y periféricos (instalables en 1 clic).
  - **Drivers Críticos (Ámbar — bloqueados):** tarjeta gráfica (GPU), almacenamiento (NVMe/SATA/RAID) y BIOS/UEFI/Firmware. Etiquetados como *«Actualización delicada — Recomendamos revisarlo con DTV Urquiza»* con acceso directo a teléfono/WhatsApp.
- **Punto de Restauración obligatorio (Windows):** antes de instalar drivers seguros se crea `Checkpoint-Computer`; si falla, se aborta la instalación. Incluye botón **«Deshacer cambios / Restaurar sistema»** (`rstrui.exe`).

### 3.4 Limpieza y Programas
Limpieza segura en 2 pasos (sin tocar cookies, contraseñas ni documentos), contador histórico acumulado, estado del mantenimiento automático configurable (`3/7/14/30` días desde Modo Técnico) y actualizador de aplicaciones (`winget` / `flatpak` / `apt` / `dnf`).

### 3.5 Inicio del PC
Activa o desactiva entradas del usuario manteniendo protegidas las críticas del sistema.

### 3.6 Red y Seguridad
Diagnóstico de salida a Internet, DNS, IP local, puerta de enlace y auditoría de seguridad en solo lectura (0–100).

---

## 4. Actividad y Cuarentena
Píldora combinada con:
- **Actividad reciente:** filtros para análisis, escudo en tiempo real, **hardware y drivers**, **mantenimiento automático** y actualizaciones.
- **Cuarentena (`.dtvq`):** restauración verificada por SHA-256 (bloqueando rutas del sistema) o eliminación definitiva.

---

## 5. Ajustes (100 % Perfil Cliente)
Solo incluye controles cotidianos y comprensibles:
1. *Modo Piloto Automático* (con indicador de candado si el taller activó `client_lock_protection`).
2. *Actualizaciones automáticas (SHA-256)* con estado de verificación y botón *Actualizar ahora* (con indicador de candado si procede).
3. *Tema visual (Claro / Oscuro / Sistema)*.
4. *Cuenta Google / dtvurquiza.com* (opcional; si la cuenta tiene `role: "owner"` o `role: "technician"`, desbloquea automáticamente *Taller DTV*).
5. *Inicio automático con el ordenador* y botón *Licencia y Privacidad*.

Todas las opciones técnicas (Llave USB Ed25519, ficha del cliente, Candado de Taller, carpetas manuales, exclusiones, comportamiento en bandeja, prueba EICAR, desbloqueo temporal de drivers críticos, logs crudos, **Banco de Pruebas** interactivo, diagnóstico profundo y Hoja HTML/PDF) residen exclusivamente en **[Taller DTV](Modo-Tecnico-y-Diagnostico-Taller)**, protegido en Rust.
