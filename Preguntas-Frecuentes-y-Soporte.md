# Preguntas Frecuentes y Soporte Técnico

## Preguntas frecuentes (FAQ)

### ¿DTV Care sustituye a Windows Defender o entra en conflicto con él?
No entra en conflicto. **DTV Care** utiliza ClamAV bajo demanda (`clamscan.exe`), sin instalar controladores de kernel ni desactivar Microsoft Windows Defender. Ambos pueden convivir perfectamente en el mismo equipo como doble capa de verificación.

### ¿Por qué al pulsar "Actualizar firmas" la primera vez tarda un poco?
En la primera sincronización, `freshclam` debe descargar las bases completas `main.cvd`, `daily.cvd` y `bytecode.cvd` desde los servidores oficiales de ClamAV (`database.clamav.net`). Las actualizaciones posteriores solo descargan diferencias incrementales y duran unos segundos.

### ¿Por qué Windows Defender salta cuando ejecuto la "Prueba segura EICAR"?
El archivo EICAR es un estándar internacional inofensivo que todos los antivirus reconocen como prueba de detección. Si Windows Defender está activo en tiempo real, puede interceptar el archivo temporal al mismo tiempo que `clamscan` intenta aislarlo. No supone ningún riesgo para tu ordenador.

### En Doctor PC me aparece "Sensores S.M.A.R.T. requieren administrador". ¿Qué hago?
Windows y Linux restringen el acceso directo al hardware de almacenamiento para usuarios sin privilegios. Pulsa el botón **Relanzar como administrador** dentro del aviso de Doctor PC para aprobar la elevación puntual (UAC en Windows o `pkexec` en Linux) y leer temperatura, horas de uso y desgaste reales.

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
