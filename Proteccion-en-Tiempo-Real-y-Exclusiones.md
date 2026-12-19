# Protección en Tiempo Real, Exclusiones y Drivers Seguros (v2.1.0)

El **Escudo en Tiempo Real** de **DTV Care v2.1.0** funciona en modo **cero configuración**: protege automáticamente tus carpetas y unidades desde el momento en que aceptas la licencia, **100 % en local**.

## Qué vigila automáticamente

- **Carpetas personales del usuario:** Escritorio, Descargas, Documentos, Imágenes y Vídeos.
- **Particiones y discos secundarios de datos** detectados automáticamente (excluyendo la partición raíz del SO en Linux).
- **Unidades externas y pendrives USB:** se añaden y retiran en caliente, lanzando además un **análisis rápido automático** al conectarlas (en Fedora respeta `/run/media/*`).
- **Carpetas adicionales** opcionales añadidas en *Ajustes → Opciones avanzadas (para técnicos)*.

## Exclusiones inteligentes automáticas

Para garantizar estabilidad y mínimo consumo de CPU/RAM, DTV Care excluye internamente:
- **Windows:** `C:\Windows`, `C:\ProgramData`, `$Recycle.Bin`, `System Volume Information`, `AppData\Local\Temp`, cachés de navegadores, `pagefile.sys`, `hiberfil.sys` y `swapfile.sys`.
- **Linux:** `/proc`, `/sys`, `/dev`, `/run` (excepto `/run/media/*`), `/tmp`, `/var`, `/snap`, `/boot`, `.cache`, `.git` y `node_modules`.
- **Protección ante límite `inotify` (Linux):** si una unidad grande supera el límite de observadores (`ENOSPC` / `MaxFilesWatch`), degrada de forma segura a vigilancia superficial (`NonRecursive`) en esa unidad sin detener el escudo ni producir fallos.

## Qué pasa ante una amenaza

- Cuarentena `.dtvq` automática (reversible desde *Actividad y Cuarentena*) y notificación tranquila:
  *«DTV Care ha bloqueado y aislado un archivo peligroso automáticamente. Tu equipo sigue protegido.»*
- Registro inmediato en **Actividad reciente**.

## Exclusiones personalizadas

Desde *Ajustes → Opciones avanzadas (para técnicos) → Exclusiones personalizadas* puedes añadir extensiones (`.iso`, `*.log`) o rutas completas. No excluyas tu carpeta de Descargas.

## Drivers Seguros y barrera anti-BSOD

- DTV Care nunca instala drivers de terceros: únicamente fuentes oficiales del sistema (**Windows Update WHQL** y **LVFS `fwupdmgr` + repos oficiales** en Linux).
- Los controladores críticos (**GPU**, **NVMe/SATA/RAID** y **BIOS/UEFI/Firmware**) están bloqueados por defecto mediante doble barrera en backend. Solo un técnico puede desbloquearlos expresamente desde *Opciones avanzadas (para técnicos)* tras confirmar cargador conectado y copia de seguridad.
- En Windows, toda instalación segura crea primero un **Punto de Restauración**; si falla, se detiene sin instalar nada.
