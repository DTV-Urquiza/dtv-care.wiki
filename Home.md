# Bienvenido a la Wiki de DTV Care

**DTV Care — Antivirus y Mantenimiento Inteligente** es una suite de escritorio gratuita y de código abierto (**GNU GPLv3**) desarrollada por **DTV Urquiza S.L.** (*Servicio Técnico de Informática y Electrónica*, Sevilla · **Tel. 657 914 376**).

**Novedades v3.0.0:**
- **Perfil Técnico 100 % exclusivo del propietario (cero PIN público):** eliminado cualquier PIN de fábrica del repositorio. El acceso a **Taller DTV** se desbloquea únicamente mediante **Llave USB criptográfica Ed25519 (`dtv-tech.key`)**, **PIN privado compilado (`DTV_TECH_PIN_HASH`)** o **cuenta `owner`/`technician` de `dtvurquiza.com`**, con autorización en Rust (`TechState::require()`), bloqueo 5/60 s y auto-bloqueo tras 30 min.
- **Candado de Taller y configuración pre-entrega:** ficha del cliente/orden, notas internas solo visibles en Modo Técnico, intervalo configurable de mantenimiento (`3/7/14/30` días) y `client_lock_protection` para impedir que el cliente desactive el Escudo, Piloto Automático o las actualizaciones automáticas.
- **Banco de Pruebas Completo (7 módulos interactivos):** pantalla fullscreen (10 patrones), teclado ISO-ES con detector de tecla repetida, ratón/touchpad con lienzo y detector de doble clic fantasma (< 60 ms), audio L/R/estéreo/barrido + micrófono con vúmetro y grabación de 3 s en memoria, webcam con resolución y FPS en vivo, monitor USB en caliente y estrés ligero WebGL de GPU (30 s).
- **Diagnóstico profundo + Hoja HTML/PDF imprimible:** estrés de CPU (30/60 s) con gráfica SVG y detección de *Thermal Throttling* (corte de emergencia a 92 °C), RAM profunda (256/512/1024 MB, máx. 40 % libre, 3 pasadas), Disco Pro 4K IOPS + auto-test S.M.A.R.T., batería/cargador eléctrico (W, V, ciclos, salud), auditoría TPM 2.0 / Secure Boot / BitLocker / LUKS / licencia, traductor de 20 códigos BSOD, auditor de tareas programadas y servicios de terceros, Red Pro (jitter, pérdida, velocidad descargada en memoria y reparación de pila de red) e informe HTML auto-contenido anti-XSS listo para imprimir o guardar como PDF.

---

## Índice de documentación

- **[Instalación y Primeros Pasos](Instalacion-y-Primeros-Pasos)** — Descarga en Windows y Linux, verificación `SHA256SUMS.txt` y permisos.
- **[Guía de Módulos](Guia-de-Modulos)** — *Inicio*, *Protección*, *Mantenimiento y Hardware*, *Actividad y Cuarentena* y *Ajustes*.
- **[Modo Técnico y Diagnóstico de Taller](Modo-Tecnico-y-Diagnostico-Taller)** — Acceso exclusivo Ed25519 / `DTV_TECH_PIN_HASH` / `owner`, Candado de Taller, **Banco de Pruebas** y Hoja HTML/PDF.
- **[Protección en Tiempo Real y Exclusiones](Proteccion-en-Tiempo-Real-y-Exclusiones)** — Vigilancia automática cero configuración, exclusiones inteligentes, `inotify` y anti-BSOD.
- **[Cuenta de Google y Vinculación con DTV Web](Cuenta-Google-y-Vinculacion-DTV-Web)** — Inicio de sesión opcional OAuth 2.0 + PKCE `S256` y RS256 JWKS.
- **[Arquitectura Técnica](Arquitectura-Tecnica)** — Diseño Tauri v2 + React 19 + Rust, seguridad Ed25519, `.dtvq` y almacenamiento atómico.
- **[Compilación y Desarrollo](Compilacion-y-Desarrollo)** — Compilación desde fuente, secretos `DTV_TECH_*` y CI/CD.
- **[Preguntas Frecuentes y Soporte](Preguntas-Frecuentes-y-Soporte)** — Convivencia con Windows Defender y contacto con el taller de **DTV Urquiza S.L.**

---

## Datos del proyecto

| Campo | Valor |
| :--- | :--- |
| **Aplicación** | DTV Care (`com.dtvurquiza.dtvcare`) |
| **Versión actual** | [`v3.0.0`](https://github.com/DTV-Urquiza/dtv-care/releases/tag/v3.0.0) |
| **Licencia** | GNU GPLv3 (`GPL-3.0-only`) |
| **Privacidad** | 100 % Procesado en local (cero telemetría) |
| **Autor** | José Guerrero — DTV Urquiza S.L. |
| **Teléfono / Soporte** | **657 914 376** · [dtvurquiza.com](https://dtvurquiza.com) · [WhatsApp](https://wa.me/34657914376) |
| **Taller** | Calle Urquiza, 3, Local 1, 41003, Sevilla |
