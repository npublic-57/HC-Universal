# HC Universal v4.0

**Suite Clínica UCI 100% Local y Cifrada (HTTPS) · Anonimización Habeas Data / HIPAA Cero Fugas · Puente Multi-IA Sin Desconexiones (Aislamiento Estricto 2 Pestañas `App ↔ IA`) · Motor Hemodinámico Swan-Ganz Completo (44/44) · Auditoría Farmacológica Unificada por Gravedad · Windows, Linux y macOS**

> **Versión oficial:** `v4.0` · **Dirección local cifrada:** `https://127.0.0.1:8443` · **Privacidad:** 100% local en tu equipo · **Cumplimiento:** Ley 1581/2012, Ley 23/1981, Resolución 1995/1999 y HIPAA Safe Harbor.

---

## ¿Qué es HC Universal v4.0?

**HC Universal v4.0** automatiza la consolidación de historias clínicas extensas de UCI (incluso expedientes de 500+ páginas, PDFs protegidos, laboratorios, cultivos, imágenes, balances `.odt`/`.xlsx` y sábanas de monitoreo) protegiendo primero la identidad del paciente en tu propio computador antes de que cualquier dato pueda salir hacia una IA:

1. **Anonimización Local Irreversible y Candado Habeas Data (HTTP 422):** elimina nombres, cédulas, historias, fechas de nacimiento, teléfonos, direcciones, correos, familiares, personal asistencial e instituciones antes de habilitar el envío a IA. Si detecta un solo residuo identificable, bloquea la salida automáticamente.
2. **Puente Multi-IA Definitivo Sin Desconexiones (`v4.0`):** transfiere el archivo `.md` anonimizado en bloques seguros de 160 KB directamente entre **solo 2 pestañas** (`HC Universal ↔ tu IA`: Gemini, ChatGPT, Claude, DeepSeek, Perplexity, Grok, Copilot, Qwen, Mistral o Poe), dejando el resto de tus pestañas del navegador completamente restringidas e intactas.
3. **Motor Hemodinámico Swan-Ganz (`SWANG GANZ.xlsx` 44/44):** extrae y sincroniza por hora las mediciones desde sábana horizontal, bloques verticales HIS o notas clínicas, calcula automáticamente las 30 variables hemodinámicas debajo de `¤Signos vitales:` (con blindaje post-IA anti-truncamiento) y envía la interpretación fisiopatológica + auditoría técnica al **Panel Verde**.
4. **Auditoría Farmacológica Unificada por Gravedad (Panel Rojo):** un único box por medicamento, combinación o RAM ordenado por severidad (`CRÍTICO` → `ALTO` → `MAYOR` → `MODERADA`), combinando enfoque *Katzung PK/PD* (79 principios UCI + 36 reglas), *CIMA AEMPS* (sección 4.5), *Vademecum.es* y tu biblioteca local `referencias_farmaco/`.
5. **Vigilancia Crítica UCI con Evolución Temporal (Panel Verde):** alerta sobre electrolitos, KDIGO, acidemia, lactato, transaminasas, coagulación, estudios críticos y cultivos, suprimiendo falsas alertas de laboratorios viejos que ya corrigieron.

---

## Guía de Instalación "Para Dummies" (Paso a Paso — 3 Minutos)

No necesitas saber programar. Sigue únicamente los pasos de tu sistema operativo:

### Paso 1 — Descargar los archivos desde GitHub Releases (`v4.0`)

Crea una carpeta vacía en tu computador (por ejemplo en el Escritorio o Documentos llamada `HC_Universal_v4.0`) y descarga dentro de ella:
* Tu lanzador según tu sistema operativo:
  * **Windows:** `HC_Universal_Windows.bat`
  * **Linux:** `HC_Universal_Linux.sh` y `Iniciar_HC_Universal_Linux.desktop`
  * **macOS:** `HC_Universal_Mac.command`
* La extensión de tu navegador:
  * **Brave / Chrome / Edge / Opera / Vivaldi:** `extension_puente_v4.0.zip`
  * **Firefox / Zen / LibreWolf:** `extension_puente_firefox_v4.0.zip`
* *(Opcional, para quitar el aviso amarillo de HTTPS local)* `certificados_tls_v4.0.zip`

---

### Paso 2 — Iniciar HC Universal v4.0 por primera vez

#### En Windows 10 / 11
1. Haz **doble clic** en `HC_Universal_Windows.bat`.
2. Si aparece la pantalla azul de *Windows Defender SmartScreen*, haz clic en **"Más información"** → **"Ejecutar de todas formas"**.
3. El instalador verificará/instalará automáticamente Python 3.10+, creará su entorno aislado `.venv`, generará el certificado HTTPS local `RSA-4096 / SHA-512`, verificará el puerto `8443` (si está ocupado, reconstruye y reasigna otro puerto libre automáticamente) y **abrirá tu navegador** en `https://127.0.0.1:8443`.
4. **No cierres la ventana negra** mientras estés usando la aplicación (al cerrar la ventana negra se apaga el servidor local).

#### En Linux (Ubuntu, Fedora, Mint, Debian, Arch, Pop!_OS)
1. Haz clic derecho sobre `HC_Universal_Linux.sh` → **Propiedades** → **Permisos** → activa **"Permitir ejecutar el archivo como un programa"** (o en terminal: `chmod +x HC_Universal_Linux.sh Iniciar_HC_Universal_Linux.desktop`).
2. Haz **doble clic** en `Iniciar_HC_Universal_Linux.desktop` (si tu escritorio pregunta, elige **"Confiar y lanzar"**) o ejecuta `./HC_Universal_Linux.sh` en una terminal.
3. El script instala las librerías en su entorno local (compatible con PEP 668, sin dañar tu Python del sistema), registra un acceso directo en tu menú de aplicaciones y abre `https://127.0.0.1:8443`.

#### En macOS (Apple Silicon M1–M4 e Intel)
1. Haz clic derecho sobre `HC_Universal_Mac.command` → **Abrir** → confirma **Abrir** (la primera vez macOS pide confirmación por ser descargado de internet).
2. Si macOS indica falta de permisos, abre **Terminal**, escribe `chmod +x ` (con espacio al final), arrastra `HC_Universal_Mac.command` dentro de la ventana y pulsa **Enter**. Luego haz doble clic.
3. Se configurará todo automáticamente y abrirá `https://127.0.0.1:8443`.

---

### Paso 3 — Quitar el aviso "Conexión no privada" (HTTPS Local — 1 sola vez)

Al ser un servidor **100% local** (`127.0.0.1`), tu navegador no conoce todavía tu certificado raíz personal:
* **Opción rápida (10 segundos):** en la pantalla de advertencia pulsa **Configuración avanzada** → **Continuar a 127.0.0.1 (sitio local)**.
* **Opción definitiva (candado seguro permanente):**
  1. Descomprime `certificados_tls_v4.0.zip`.
  2. Dentro de HC Universal (en la barra inferior de la página) haz clic en **"Instalar / Verificar Certificado"** o ejecuta el script de tu sistema dentro de `certificados_tls/`:
     * Windows: `Windows/Instalar_Certificado_Windows.bat`
     * Linux: `Linux/instalar_certificado_linux.sh`
     * macOS: `macOS/Instalar_Certificado_macOS.command`
  3. Reinicia tu navegador. ¡Listo! Tendrás HTTPS local verificado con `RSA-4096 / SHA-512`.

---

### Paso 4 — Instalar la Extensión Puente `v4.0` (Aislamiento Estricto `App ↔ IA`)

> **Importante si vienes de v3.x:** primero **elimina** la versión anterior de la extensión antes de cargar la `v4.0`.

#### En Brave / Chrome / Edge / Opera / Vivaldi
1. Descomprime `extension_puente_v4.0.zip` en una carpeta fija (por ejemplo junto a tu lanzador).
2. Abre en tu navegador `brave://extensions` (o `chrome://extensions` / `edge://extensions`).
3. Activa el interruptor **"Modo de desarrollador"** (esquina superior derecha).
4. Si tenías una versión vieja (`v3.x`), pulsa **Quitar / Eliminar**.
5. Pulsa **"Cargar descomprimida"** y selecciona la carpeta `extension_puente` que acabas de descomprimir.
6. Vuelve a la pestaña de **HC Universal (`https://127.0.0.1:8443`)** y pulsa **F5**.
7. En el panel de IA pulsa **"Verificar / Conceder permisos (solo App ↔ IA)"**. Verás la barra verde:
   > `Aislamiento 2-Pestañas OK (solo https://127.0.0.1/* <-> https://gemini.google.com/* · otras pestañas restringidas) · Portapapeles listo · Canal v4.0 sin desconexiones.`

#### En Firefox / Zen / LibreWolf (con Contenedores)
1. Descomprime `extension_puente_firefox_v4.0.zip`.
2. Abre `about:debugging#/runtime/this-firefox` → **"Cargar complemento temporal..."** → elige el archivo `manifest.json` dentro de `extension_puente_firefox/`.
3. Abre **HC Universal** y tu **IA** (ej. Gemini o ChatGPT) dentro del **mismo Contenedor**.
4. Pulsa **"Verificar / Conceder permisos (solo App ↔ IA)"** y acepta acceso únicamente para esas 2 pestañas.

---

### Paso 5 — Uso diario (Flujo clínico en 4 clics)
1. **Paso 1:** Elige tu clínica y rango de camas (ej. `UCI 1-24`), o reanuda tu ronda guardada.
2. **Paso 2:** Arrastra la Historia Clínica (`.pdf`) y anexos (laboratorios, cultivos, imágenes, medicamentos `.odt`/`.pdf`, balance de líquidos y sábana Swan-Ganz). Pulsa **Consolidar y Anonimizar**.
3. **Paso 3:** Verifica el sello verde **AUDITORÍA HABEAS DATA APROBADA** y pulsa **Consolidar con IA** (o **Evolución Diurna** / **Evolución Nocturna**).
4. **Paso 4:** Copia tu Historia Clínica limpia (`.txt`) o expórtala en `.docx` / `.rtf` / `.html` / `.txt`, y revisa las alertas exclusivas para el médico en el **Panel Rojo** (farmacovigilancia) y **Panel Verde** (vigilancia crítica y Swan-Ganz).

---

## Verificación de Integridad (`SHA-256`) y Firma Criptográfica PGP

Todos los archivos oficiales del release `v4.0` incluyen su huella criptográfica en `SHA256SUMS.txt`:

| Archivo Oficial (`HC_Universal_v4.0_release/`) | SHA-256 |
|---|---|
| `HC_Universal_Windows.bat` | `02a874b1f9abfdbc0ccd7c358768a320aea275d1eb3129fe1d5a6f8bc46a0043` |
| `HC_Universal_Linux.sh` | `3c3412bbfb93663d3c1e2060b6d4448cff610ab3d5fecf982d214b43a58f6190` |
| `HC_Universal_Mac.command` | `3c3412bbfb93663d3c1e2060b6d4448cff610ab3d5fecf982d214b43a58f6190` |
| `Iniciar_HC_Universal_Linux.desktop` | `02d5dfd4bcc17fee0bd94ddecbf8319bef610884566af11afed981ff386d4a7c` |
| `certificados_tls_v4.0.zip` | `8a515c6a0c9c1960039cb5f6d58a81be344418abd413b89be856734adc396e5a` |
| `extension_puente_v4.0.zip` | `31914bacd7e01d0ca15b89a3f09bdba5cb1a750fd1a7d70de40828169a282411` |
| `extension_puente_firefox_v4.0.zip` | `5b8ef41757a0d5a0a79cd3924af6042c028a310e7d0b23bd1a8ef8a328459010` |
| `PROMPT_ASISTENTE_MEDICO_v4.0.md` | `2a3038eda4d0ca16bcdd5c2cdc6757013d9eaac501078e40d34637c6fbbfefbc` |
| `META_PROMPT_ACTUALIZAR_SKILL_v4.0.md` | `f76d7e448219257b2c5edd9a82e8fd43dac396089b684b9c0569ea0db91a51a5` |
| `CHANGELOG_v4.0.md` | `34a8cc3e76ae32ad2d221ff767ec9af85a7644a815c0bfa78beee90b22fd4984` |
| `LICENSE` | `6dfbe281ef339cf29c5f0bea6b966460bec464135909a93b7f16c86f1acf5de6` |
| `.gitignore` | `763af79a7884b8738d106d9944f145384d696ec134107efd0df78d4eb8130d40` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` |

### Cómo verificar descargas (Linux / macOS / Windows PowerShell)

```bash
# Linux / macOS
sha256sum -c SHA256SUMS.txt

# Importar clave pública PGP y verificar firma (cuando SHA256SUMS.txt.asc esté publicado en el release)
gpg --import hc_universal_pgp_public.asc
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
```

```powershell
# Windows (PowerShell)
Get-FileHash .\HC_Universal_Windows.bat -Algorithm SHA256
```

### Clave Pública PGP Oficial

```pgp
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: PGPony - PGPony.app

xjMEaxc+JRYJKwYBBAHaRw8BAQdA2AmbUCqbqVljQW+42JpLFaMBAc/QUWhX8HqquIkD
ZSHNIk5wdWJsaWM1NyA8aC5wb3V0MDAzQHBhc3NtYWlsLmNvbT7CfAQTFggAJAUCaxc+
JQIbAwIZAQQLCQgHBBUKCQgEFgIDAQIeAQUJA8MPwAAKCRCzSiOOGUigXqtwAQC52rr8
lQbRzmJDVZH1fGGomIwoKzbBYjhg/4BX0Kz2oQD/db2xHmxA2/hRyNy5l7AEu1NWvuSg
sUhLm97YOPJlgALOOARrFz4lEgorBgEEAZdVAQUBAQdAgnuA26K+tceO8UXzm8Sr7eZn
zI5mFCPF3gb0TaM7ZF8DAQgHwmEEGBYIAAkFAmsXPiUCGwwACgkQs0ojjhlIoF7QtwD/
cFSkmxQUxM2l64m5zkKJDx75pd7Hn9+OpTFWdeFh5XsBAOUjIIp90sSzwwCUv19LEg6C5
ghBZ/wAe0kGMe0kmWoD
=wsGE
-----END PGP PUBLIC KEY BLOCK-----
```

---

## Licencia

Distribuido bajo licencia **MIT** — consulta el archivo [`LICENSE`](./LICENSE) para los términos completos y el aviso clínico-regulatorio.
