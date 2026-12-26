# Compilación y Desarrollo

Esta página explica cómo preparar el entorno local, descargar los binarios portátiles de Windows, compilar instaladores y entender el pipeline de GitHub Actions.

---

## 1. Requisitos previos

- **Node.js 22 LTS** (o 20 LTS) y `npm`.
- **Rust stable** (`rustup` + `cargo`, edición 2021).
- **En Ubuntu / Debian:**
  ```bash
  sudo apt update
  sudo apt install -y \
    libwebkit2gtk-4.1-dev \
    libappindicator3-dev \
    librsvg2-dev \
    patchelf \
    build-essential \
    curl wget file libssl-dev libgtk-3-dev libxdo-dev
  ```
- **En Windows 10 / 11:**
  - Visual Studio Build Tools (carga C++).
  - Edge WebView2 Runtime.
  - 7-Zip (`winget install 7zip.7zip`) para extraer `smartctl.exe` durante la preparación de binarios.

---

## 2. Preparación de binarios portátiles (Windows)

Los binarios externos no se almacenan en Git (están excluidos en `.gitignore`). Para descargar las últimas versiones oficiales de **ClamAV** (`clamscan.exe`, `freshclam.exe` + DLLs) y **`smartctl.exe`** en `src-tauri/resources/bin/`:

- **En Windows (PowerShell):**
  ```powershell
  pwsh -ExecutionPolicy Bypass -File ./scripts/fetch-win-bins.ps1
  ```
  Parámetros opcionales: `-Force`, `-ClamAvVersion "1.5.5"`, `-SmartmontoolsTag "RELEASE_7_5"`.

- **En Linux / macOS (Bash, útil para empaquetado o auditoría):**
  ```bash
  ./scripts/fetch-win-bins.sh
  ```
  (Requiere `curl`, `unzip` y `7z`/`7zz`.)

En `src-tauri/tauri.conf.json`, la clave `bundle.resources` mapea `"resources/bin/": "bin/"`, de modo que Tauri empaqueta automáticamente todo el contenido en `$RESOURCE/bin/`.

---

## 3. Comandos de desarrollo y verificación

```bash
# Instalar dependencias JS
npm ci

# Modo desarrollo con recarga en caliente
npm run tauri dev

# Compilación de producción frontend
npm run build

# Verificación de compilación y pruebas unitarias Rust
cd src-tauri
cargo check --all-targets
cargo test
```

Para generar los paquetes instalables localmente:

```bash
npm run tauri build
```

---

## 4. Integración y Entrega Continua (GitHub Actions)

El repositorio incluye dos workflows en `.github/workflows/`:

1. **`ci.yml`:** se ejecuta en cada `push` o `pull_request` hacia `main` en **Ubuntu 22.04** y **Windows**. Verifica `npm run build`, `cargo check --all-targets` y `cargo test`.
2. **`release.yml`:** se activa al publicar un tag con prefijo `v*` (por ejemplo `v1.0.0`):
   - En **Windows (`windows-latest`)** ejecuta `./scripts/fetch-win-bins.ps1` para incorporar ClamAV y `smartctl.exe` portátiles y compila instaladores `.msi` y `.exe` (NSIS).
   - En **Linux (`ubuntu-22.04`)** compila los paquetes `.deb` y `.AppImage`.
   - Adjunta todos los instaladores automáticamente a la Release de GitHub mediante `tauri-apps/tauri-action@v0`.

---

## Novedades de compilación en v2.0.0

- **Variable `DTV_GOOGLE_CLIENT_ID`:** Client ID de Google OAuth (aplicación de escritorio) que se incrusta en la compilación. En GitHub Actions se lee del secreto `DTV_GOOGLE_CLIENT_ID`.
- **Dependencias de sistema en Ubuntu:** además de las de Tauri v2, `pkg-config` y `libssl-dev`.
- **Pruebas:** `cargo test` cubre `realtime_shield`, `startup_manager`, `network_diag`, `auth` y la puntuación de seguridad.
- **Paquete Fedora local:** `npm run tauri build -- --bundles rpm`.
- **Workflows:** `CI` valida frontend y backend en cada *push*; `Release` publica instaladores al subir un tag `v*`.

---

## Novedades de compilación en v3.0.0

- **Cero secretos ni PIN en el repositorio:** `dtv-care` compila sin ningún PIN por defecto. Para habilitar acceso exclusivo de taller en las builds oficiales, configura en **GitHub → Settings → Secrets and variables → Actions**:
  - `DTV_GOOGLE_CLIENT_ID` — Client ID de Google OAuth (aplicación de escritorio).
  - `DTV_TECH_PIN_HASH` — hash `v1$<sal_hex>$<hash_hex>` de tu PIN personal (si se omite, el acceso por PIN queda deshabilitado).
  - `DTV_TECH_ED25519_PUBKEY` — clave pública Ed25519 en hex (64 caracteres) para validar la Llave USB `dtv-tech.key`.
- **Script generador local:**
  ```bash
  node scripts/generate-dtv-tech-credentials.mjs --pin TU_PIN --owner "DTV Urquiza S.L." --out ./dtv-secretos-locales
  ```
- **Protección Git:** `.gitignore` excluye `*.key`, `dtv-tech-private.pem`, `dtv-tech*.pem`, `.env.local` y `.env.*.local`.
- **Dependencia Rust adicional:** `ed25519-dalek = "2"` (pura Rust, cero C/drivers).
