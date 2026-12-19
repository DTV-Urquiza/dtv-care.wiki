# Bienvenido a la Wiki de DTV Care

**DTV Care — Antivirus y Mantenimiento Inteligente** es una suite de escritorio gratuita y de código abierto (**GNU GPLv3**) desarrollada por **DTV Urquiza S.L.** (*Servicio Técnico de Informática y Electrónica*, Sevilla · **Tel. 657 914 376**).

**Novedades v2.1.0:**
- **Piloto Automático 100 % verificado por SHA-256:** autoactualizaciones comprobadas frente a `SHA256SUMS.txt`, firmas ClamAV cada 6 h y mantenimiento semanal seguro.
- **Blindaje AppSec completo:** CSP estricta, permisos mínimos en `capabilities/default.json`, sin `tauri-plugin-shell`, prevención de inyección de comandos/symlinks y verificación RS256 JWKS en PHP.
- **Escudo en Tiempo Real cero configuración:** todas las carpetas personales, particiones secundarias y USB con auto-escaneo en caliente.
- **Drivers Seguros anti-BSOD:** solo fuentes oficiales (WHQL / LVFS), bloqueo automático de GPU/almacenamiento/BIOS y Punto de Restauración obligatorio en Windows.
- **Chequeo Completo de Hardware (7 bloques):** CPU, test rápido de RAM, discos, batería, temperaturas, GPU y periféricos con prueba de altavoces y aviso directo a DTV Urquiza (`657 914 376`).
- **Interfaz comercial renovada:** 5 pilares claros, medidor circular de puntuación, Revisión Inteligente de 4 fases y Ajustes simplificados con opciones avanzadas para técnicos.

---

## Índice de documentación

- **[Instalación y Primeros Pasos](Instalacion-y-Primeros-Pasos)** — Descarga en Windows y Linux, verificación `SHA256SUMS.txt` y permisos.
- **[Guía de Módulos](Guia-de-Modulos)** — *Inicio*, *Protección*, *Mantenimiento y Hardware* (incluye **Chequeo de Hardware** y **Drivers Seguros**), *Actividad y Cuarentena* y *Ajustes*.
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
| **Versión actual** | [`v2.1.0`](https://github.com/DTV-Urquiza/dtv-care/releases/tag/v2.1.0) |
| **Licencia** | GNU GPLv3 (`GPL-3.0-only`) |
| **Privacidad** | 100 % Procesado en local (cero telemetría) |
| **Autor** | José Guerrero — DTV Urquiza S.L. |
| **Teléfono / Soporte** | **657 914 376** · [dtvurquiza.com](https://dtvurquiza.com) · [WhatsApp](https://wa.me/34657914376) |
| **Taller** | Calle Urquiza, 3, Local 1, 41003, Sevilla |
