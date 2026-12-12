# Cuenta de Google y Vinculación con DTV Web

Iniciar sesión es **100 % opcional**: todas las funciones de protección funcionan sin cuenta.

## Ventajas de vincular tu cuenta

- Avatar y estado *«Vinculado con dtvurquiza.com»* en el lateral.
- Botón **Enviar informe técnico a mi cuenta DTV Urquiza** (en Ajustes y en la ventana de Soporte).
- Sincronización del nombre del equipo y las preferencias.

## Cómo vincular

### Opción A — Continuar con Google
1. *Ajustes → Cuenta y Vinculación → Continuar con Google*.
2. Se abre tu navegador con el inicio de sesión de Google (OAuth 2.0 + PKCE).
3. Google redirige a una página local `http://127.0.0.1:<puerto>/auth/callback` con el logo de DTV Care; se cierra sola.

### Opción B — Código de 6 dígitos
1. Entra en [Mi cuenta → Vincular DTV Care](https://dtvurquiza.com/mi-cuenta/vincular-dtv-care) y genera un código.
2. Escríbelo en *Ajustes → Cuenta y Vinculación → Vincular*.

## Seguridad

- Los tokens se guardan en el **llavero del sistema** (`keyring`); si no existe, en una bóveda local cifrada con AES-256-GCM.
- Nunca aparecen en `settings.json`, registros ni informes técnicos.
- **Cerrar sesión** borra los tokens locales; **Desvincular equipo** además elimina la vinculación en `dtvurquiza.com`.

## Para administradores de la web

El kit está en la carpeta [`web-integration/`](https://github.com/DTV-Urquiza/dtv-care/tree/main/web-integration): `schema.sql`, `api/dtv-care-auth.php`, `api/dtv-care-reports.php` y la guía `SETUP_GOOGLE_DTV_WEB.md` (Google Cloud Console → credenciales OAuth de escritorio → subida a cPanel → pruebas con `curl`).

Para compilar con tu Client ID: `DTV_GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com npm run tauri build`. Si no está configurado, la aplicación lo indica con un aviso y ofrece la vinculación por código.
