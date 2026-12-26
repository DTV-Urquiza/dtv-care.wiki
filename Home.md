# Bienvenido a la Wiki de DTV Care

**DTV Care — Antivirus y Mantenimiento Inteligente** es una suite de escritorio gratuita y de código abierto (**GNU GPLv3**) desarrollada por **DTV Urquiza S.L.** (*Servicio Técnico de Informática y Electrónica*, Sevilla · **Tel. 657 914 376**).

**Novedades v2.2.0:**
- **Separación real Perfil Cliente vs. Perfil de Técnico (oculto):** el cliente ve una interfaz 100 % limpia y sin jerga; el técnico desbloquea **Taller DTV** con `Ctrl + Shift + T`, 5 clics en la versión o cuenta `role: "technician"` (PIN SHA-256 con sal, bloqueo fuerza bruta 5/60 s, auto-bloqueo 30 min y blindaje en Rust `TechState::require()`).
- **Suite de Diagnóstico Profesional (cero drivers de kernel externos):** estabilidad/BSOD y minidumps (`journalctl`/`systemd-analyze` en Linux), inventario completo con mapa de ranuras de RAM, reparación supervisada del SO (`DISM`, `SFC`, `batteryreport`, `mdsched` / `nvme smart-log`), benchmark seguro de disco (128 MB), auto-test S.M.A.R.T. corto, estrés térmico de 60 s con corte automático a **92 °C** y Wi-Fi/red avanzada.
- **Hereda todo el blindaje de v2.1.0:** Piloto Automático SHA-256, CSP estricta, permisos mínimos, Escudo cero configuración, Drivers Seguros anti-BSOD y Chequeo de Hardware de 7 bloques.

---

## Índice de documentación

- **[Instalación y Primeros Pasos](Instalacion-y-Primeros-Pasos)** — Descarga en Windows y Linux, verificación `SHA256SUMS.txt` y permisos.
- **[Guía de Módulos](Guia-de-Modulos)** — *Inicio*, *Protección*, *Mantenimiento y Hardware*, *Actividad y Cuarentena* y *Ajustes*.
- **[Modo Técnico y Diagnóstico de Taller](Modo-Tecnico-y-Diagnostico-Taller)** — Acceso oculto (`Ctrl + Shift + T`), PIN `246800`, rol `technician` y las 4 pestañas de **Taller DTV**.
- **[Protección en Tiempo Real y Exclusiones](Proteccion-en-Tiempo-Real-y-Exclusiones)** — Vigilancia automática cero configuración, exclusiones inteligentes, `inotify` y anti-BSOD.
- **[Cuenta de Google y Vinculación con DTV Web](Cuenta-Google-y-Vinculacion-DTV-Web)** — Inicio de sesión opcional OAuth 2.0 + PKCE `S256` y RS256 JWKS.
- **[Arquitectura Técnica](Arquitectura-Tecnica)** — Diseño Tauri v2 + React 19 + Rust, seguridad, `.dtvq` y almacenamiento atómico.
- **[Compilación y Desarrollo](Compilacion-y-Desarrollo)** — Compilación desde fuente y CI/CD.
- **[Preguntas Frecuentes y Soporte](Preguntas-Frecuentes-y-Soporte)** — Convivencia con Windows Defender y contacto con el taller de **DTV Urquiza S.L.**

---

## Datos del proyecto

| Campo | Valor |
| :--- | :--- |
| **Aplicación** | DTV Care (`com.dtvurquiza.dtvcare`) |
| **Versión actual** | [`v2.2.0`](https://github.com/DTV-Urquiza/dtv-care/releases/tag/v2.2.0) |
| **Licencia** | GNU GPLv3 (`GPL-3.0-only`) |
| **Privacidad** | 100 % Procesado en local (cero telemetría) |
| **Autor** | José Guerrero — DTV Urquiza S.L. |
| **Teléfono / Soporte** | **657 914 376** · [dtvurquiza.com](https://dtvurquiza.com) · [WhatsApp](https://wa.me/34657914376) |
| **Taller** | Calle Urquiza, 3, Local 1, 41003, Sevilla |
