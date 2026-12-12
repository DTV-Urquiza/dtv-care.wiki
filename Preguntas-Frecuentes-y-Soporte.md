# Preguntas Frecuentes y Soporte Técnico

## Preguntas frecuentes (FAQ)

### ¿DTV Care recopila datos o envía archivos a internet?
No. Todos los análisis de virus (`clamscan`), diagnósticos S.M.A.R.T., limpiezas y archivos aislados en cuarentena (`.dtvq`) se procesan **100 % en local**. Las únicas conexiones externas son la descarga oficial de firmas en `database.clamav.net`, la comprobación de actualizaciones en GitHub (`DTV-Urquiza/dtv-care`) y los enlaces de soporte que tú abras manualmente. Puedes revisar este compromiso y la licencia **GNU GPLv3** en cualquier momento desde **Ajustes → Ver Licencia y Privacidad**.

### En Fedora me faltaba `freshclam` o fallaba la actualización de firmas. ¿Cómo funciona desde v1.1.0?
En Fedora, `freshclam` pertenece al paquete separado **`clamav-freshclam`**. Desde **DTV Care v1.1.0**, tanto el paquete `.rpm` como el instalador gráfico en Inicio incluyen `clamav-freshclam` junto a `clamav` y `smartmontools`. Además, DTV Care genera su propio `freshclam.conf` en tu carpeta de usuario invocando `--config-file=<ruta> --datadir=<ruta> --stdout` sin requerir permisos sobre `/var/lib/clamav` ni `/var/log`, y en Linux aprovecha `/var/lib/clamav` en solo lectura si ya existen firmas previas del sistema.

### ¿DTV Care sustituye a Windows Defender o entra en conflicto con él?
No entra en conflicto. **DTV Care** utiliza ClamAV bajo demanda (`clamscan.exe`), sin instalar controladores de kernel ni desactivar Microsoft Windows Defender. Ambos pueden convivir perfectamente en el mismo equipo como doble capa de verificación.

### ¿Por qué al pulsar "Actualizar firmas" la primera vez tarda un poco?
En la primera sincronización, `freshclam` debe descargar las bases completas `main.cvd`, `daily.cvd` y `bytecode.cvd` desde los servidores oficiales de ClamAV (`database.clamav.net`). Las actualizaciones posteriores solo descargan diferencias incrementales y duran unos segundos.

### ¿Por qué Windows Defender salta cuando ejecuto la "Prueba segura EICAR"?
El archivo EICAR es un estándar internacional inofensivo que todos los antivirus reconocen como prueba de detección. Si Windows Defender está activo en tiempo real, puede interceptar el archivo temporal al mismo tiempo que `clamscan` intenta aislarlo. No supone ningún riesgo para tu ordenador.

### En Doctor PC me aparece "Sensores S.M.A.R.T. requieren administrador". ¿Qué hago?
Windows y Linux restringen el acceso directo al hardware de almacenamiento. Desde **v2.0.0** DTV Care nunca se relanza como administrador: al pulsar **Analizar salud S.M.A.R.T.** pide permiso una única vez, solo para ejecutar `smartctl`, y guarda el resultado en memoria hasta que pulses **Volver a comprobar discos**.

### ¿Qué pasa si elimino un archivo por error o quiero recuperar uno de Cuarentena?
- **Limpieza Segura (Doctor PC):** solo limpia temporales, miniaturas, cachés de navegadores y papelera; nunca toca Documentos, Escritorio, contraseñas ni cookies.
- **Cuarentena (`.dtvq`):** si `clamscan` aisló un archivo legítimo (falso positivo), ve a la pestaña **Cuarentena**, localiza el elemento y pulsa **Restaurar**. DTV Care comprobará su firma SHA-256 antes de devolverlo a su carpeta original.

### ¿Dónde se guardan mis datos y configuraciones?
Todo se almacena en local en tu equipo (sin telemetría ni envío a servidores externos):
- **Windows:** `%APPDATA%\com.dtvurquiza.dtvcare\`
- **Linux:** `~/.local/share/com.dtvurquiza.dtvcare/`

---

## Soporte técnico profesional — DTV Urquiza S.L.

Si tu disco muestra un semáforo **Ámbar** o **Rojo**, el ordenador sigue lento o sospechas de una infección persistente, nuestro equipo técnico en Sevilla puede ayudarte de forma presencial o remota:

1. Dentro de DTV Care, pulsa **Soporte DTV Urquiza** en la parte inferior de la barra lateral.
2. Pulsa **Exportar Informe para el Técnico (`.txt`)** para guardar un resumen completo de hardware, S.M.A.R.T., firmas, cuarentena e historial.
3. Envíalo por WhatsApp o tráelo a nuestro taller:

| Canal | Datos de contacto |
| :--- | :--- |
| **Empresa** | **DTV Urquiza S.L.** — *Servicio Técnico de Informática y Electrónica* |
| **Dirección** | Calle Urquiza, 3, Local 1, 41003, Sevilla |
| **Web oficial** | [https://dtvurquiza.com](https://dtvurquiza.com) |
| **WhatsApp directo** | [https://wa.me/34657914376](https://wa.me/34657914376) |
| **Incidencias de software** | [Issues en GitHub](https://github.com/DTV-Urquiza/dtv-care/issues) |

---

## Preguntas nuevas de v2.0.0

**¿El Escudo en Tiempo Real envía mis archivos a algún sitio?**
No. Todo el análisis se hace en tu equipo con ClamAV.

**¿Choca con Windows Defender?**
No. DTV Care no lo modifica ni lo desactiva; pueden convivir.

**Un archivo seguro fue a cuarentena, ¿cómo lo recupero?**
En la pestaña *Cuarentena* pulsa *Restaurar*. Para que no vuelva a ocurrir, añádelo a *Exclusiones*.

**¿Tengo que iniciar sesión con Google?**
No, es opcional. Sin sesión, todas las funciones siguen disponibles.

**El botón de Google dice que falta configurar el Client ID.**
Esa compilación no lo incluye. Pega uno propio en *Ajustes → Cuenta y Vinculación* o usa el código de 6 dígitos.

**¿Cómo evito que DTV Care arranque con el PC?**
*Ajustes → General y Apariencia* → desactiva *Inicio automático con el PC*.
