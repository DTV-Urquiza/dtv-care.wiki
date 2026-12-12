# Protección en Tiempo Real y Exclusiones

El **Escudo en Tiempo Real** de DTV Care v2.0.0 analiza automáticamente los archivos nuevos en las zonas por donde suelen entrar las amenazas. Todo se procesa **100 % en local** con ClamAV.

## Qué vigila

- **Descargas** y **Escritorio** del usuario.
- **Carpetas adicionales** que añadas en *Ajustes → Protección en Tiempo Real*.
- **Unidades USB** recién conectadas (se añaden y quitan solas).

## Cómo funciona

1. El sistema operativo avisa de cambios en los archivos (sin consultar disco continuamente, gracias al crate `notify`).
2. Se descartan descargas incompletas (`.crdownload`, `.part`, `.tmp`, `.download`), archivos de más de **50 MB** y todo lo incluido en **Exclusiones**.
3. Se espera **1,5 segundos** (*debounce*) a que termine la escritura.
4. Los archivos pasan a una **cola única**: nunca hay varios análisis a la vez.
5. Si el demonio `clamd` responde a `clamdscan --ping 1`, se usa `clamdscan --fdpass` (casi instantáneo); si no, `clamscan` con baja prioridad (`nice -n 10` en Linux; prioridad inferior a la normal y sin ventana en Windows).

## Qué pasa si se detecta una amenaza

- Notificación nativa inmediata y aviso en la aplicación.
- Anotación en el **Historial**.
- Acción configurable: **Cuarentena automática `.dtvq`** (por defecto, reversible desde la pestaña *Cuarentena*) o **Solo avisar**.

## Estadísticas en vivo

En *Antivirus* e *Inicio* verás: estado (Activo / Pausado), archivos protegidos hoy, amenazas bloqueadas, último archivo analizado y carpetas vigiladas. También puedes pausar o reanudar el Escudo desde el icono de la bandeja del sistema.

## Exclusiones

En *Ajustes → Protección en Tiempo Real → Exclusiones* puedes indicar:

| Tipo | Ejemplo | Efecto |
| :--- | :--- | :--- |
| Extensión | `.iso` | Se ignoran todos los archivos con esa extensión. |
| Ruta | `/home/ana/Proyectos` o `D:\Maquinas` | Se ignora esa carpeta y su contenido. |

> **Recomendación:** excluye solo lo que conozcas bien (imágenes de máquinas virtuales, proyectos de desarrollo). No excluyas la carpeta de Descargas completa.

## Convivencia con Windows Defender

DTV Care **no desactiva ni modifica** Windows Defender ni el Centro de seguridad de Windows. Ambos pueden funcionar a la vez; la auditoría de seguridad solo lee el estado de Defender.

## Inicio automático y bandeja

Tras aceptar la licencia, DTV Care se configura para arrancar con el equipo (`--minimized`) y quedarse en la bandeja con el Escudo y el Monitor USB activos. Puedes cambiarlo en *Ajustes → General y Apariencia*.
