# HC Universal v3.0

**Consolidador Clínico UCI HTTPS · Anonimización Forense Cero-Fugas · Auditoría Clínica y Farmacológica en 3 Columnas · Multiplataforma (Windows, Linux y macOS)**

> **Versión:** `v3.0` *(Release Oficial)* · **Dirección local cifrada:** `https://127.0.0.1:8443` · **Cumplimiento:** Ley 1581/2012, Ley 23/1981, Resolución 1995/1999 y HIPAA Safe Harbor.

---

## Arquitectura Clínica en 3 Columnas

HC Universal `v3.0` procesa de forma **100% local** historias clínicas, laboratorios, cultivos, balances de líquidos, órdenes de medicamentos e imágenes diagnósticas (PDF nativo/escaneado con OCR local, `.docx`, `.odt`, `.ods`, `.xlsx`, `.xls`, `.pptx`, `.pages`, `.numbers`, `.rtf`, `.eml` e imágenes), aplica anonimización forense cero-fugas con bloqueo automático de paciente cruzado (`HTTP 409`) y presenta un tablero panorámico de **3 columnas** con barrera hermética:

| Panel Izquierdo Rojo *(Nunca va a la HC)* | Columna Central *(Historia Clínica Limpia)* | Panel Derecho Verde *(Nunca va a la HC)* |
|---|---|---|
| **Auditoría Farmacológica UCI:** 36 reglas de interacciones críticas (QTc, sangrado/anticoagulación, nefrotoxicidad, miopatía UCI, síndrome serotoninérgico y duplicación de betabloqueadores). | **Consolidación y Evoluciones:** Historia Clínica completa (19 secciones), Evolución Diurna (18 secciones) y Evolución Nocturna diferencial. | **Alertas Graves y Vigilancia UCI:** situaciones graves/banderas rojas, qué corregir de inmediato y qué órgano/parámetro vigilar. |
| **Efectos Adversos Graves (RAM):** correlacionados en tiempo real con la creatinina, electrolitos, hemograma, coagulación y perfil hepático actuales. | **Jerarquía Blindada de 4 Niveles:** preservación automática de `-`, `»`, `+`, `*` ante colisiones Markdown web, con Vista Clínica fiel. | **Laboratorios y Estudios Críticos:** electrolitos, KDIGO, gases/acidemias, transaminasas, coagulación, lactato, PaFi, glucosa, CPK, Eco, ECG, TAC/AngioTAC, Rx y cultivos. |
| **Auditoría Medicamento a Medicamento:** alertas de ajuste renal, margen terapéutico estrecho y deprescripción segura. | **Exportación Nativa:** portapapeles enriquecido, `.docx`, `.rtf`, `.html`/PDF y `.txt` limpio para pegar en el HIS, con cero meta-lenguaje IA. | **Monitoría Hemodinámica Swan-Ganz (Condicional):** cálculo dinámico paciente a paciente (IMC, SC DuBois, PAM, PmAP, PCP, IC, VS, iVS, RVS/iRVS, RVP/iRVP, GTP, GDP, PAPi, CW/iCW/CPO, iTSVI, iTSVD). Si no existe PAC, se omite por completo. |

---

## Instalación y Puesta en Marcha Paso a Paso por Sistema Operativo

### 1. Windows 10 / 11

1. **Descomprimir el paquete:**
   - Extrae `HC_Universal_v3.0_Publico.zip` en una carpeta corta y sin restricciones (ejemplo: `C:\HC_Universal\`).
2. **Arrancar el servidor HTTPS local:**
   - Haz doble clic en **`HC_Universal_Windows.bat`**.
   - El lanzador verifica Python 3.10+ (si no está instalado, lo instala vía `winget`), crea `hc_universal\.venv`, instala `fastapi`, `uvicorn`, `pypdf`, `python-multipart`, `xlrd`, `pillow`, `cryptography` y `rapidocr-onnxruntime`, compila `hc_server.py`, genera la Autoridad Certificadora Raíz local (`hc_root_ca.crt`), sincroniza el certificado público a `certificados_tls\` e inicia `https://127.0.0.1:8443` abriendo el navegador automáticamente.
   - *(Node.js es opcional: solo se usa si deseas Gemini/Claude CLI por consola; sin Node.js funcionan al 100% la Extensión Puente del navegador, API Key, Ventana Web y pegado manual).*
3. **Instalar el certificado HTTPS confiable en tus navegadores:**
   - Haz doble clic en **`certificados_tls\Windows\Instalar_Certificado_Windows.bat`** (sin requerir contraseña de administrador).
   - **Chrome, Edge, Brave, Opera y Vivaldi:** reinicia el navegador y abre `https://127.0.0.1:8443` — candado seguro verificado sin pantallas de advertencia.
   - **Firefox / Zen / LibreWolf:** abre `about:preferences#privacy` → *Certificados* → *Ver certificados* → *Autoridades* → *Importar* → selecciona `certificados_tls\Windows\hc_root_ca.crt` → marca *"Confiar en esta CA para identificar sitios web"*.
4. **Cargar la Extensión Puente Multi-IA `v3.0`:**
   - **Chrome / Edge / Brave / Opera / Vivaldi:** abre `chrome://extensions` → activa **Modo de desarrollador** → **Cargar descomprimida** → selecciona **`extension_puente`**.
   - **Firefox / Zen / LibreWolf:** abre `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → selecciona **`extension_puente_firefox\manifest.json`**.

---

### 2. Linux (Ubuntu, Debian, Linux Mint, Fedora, Arch, openSUSE)

1. **Descomprimir el paquete:**
   - Extrae `HC_Universal_v3.0_Publico.zip` en tu carpeta personal (ejemplo: `~/HC_Universal/`).
2. **Dar permisos y arrancar el servidor HTTPS local:**
   ```bash
   cd ~/HC_Universal/HC_Universal_v3.0_release
   chmod +x HC_Universal_Linux.sh Iniciar_HC_Universal_Linux.desktop certificados_tls/Linux/instalar_certificado_linux.sh
   ./HC_Universal_Linux.sh
   ```
   - En adelante puedes abrirlo con doble clic desde **`Iniciar_HC_Universal_Linux.desktop`** o buscándolo como **HC Universal v3.0** en tu menú de aplicaciones.
   - El script verifica Python 3.10+, crea `.venv` (con respaldo aislado sin `sudo` ante PEP 668), instala dependencias, compila `hc_server.py`, genera la CA raíz local y abre `https://127.0.0.1:8443` al confirmar `/health` `200 OK`.
3. **Instalar el certificado HTTPS confiable en todos tus navegadores:**
   ```bash
   ./certificados_tls/Linux/instalar_certificado_linux.sh
   ```
   - Registra `hc_root_ca.crt` en `~/.pki/nssdb` (Chrome, Chromium, Brave, Edge), en todos tus perfiles de **Firefox / Zen / LibreWolf** y en el almacén raíz del sistema (`update-ca-certificates` / `update-ca-trust`).
4. **Cargar la Extensión Puente Multi-IA `v3.0`:**
   - **Chrome / Chromium / Brave / Edge:** `chrome://extensions` → **Modo de desarrollador** → **Cargar descomprimida** → **`extension_puente`**.
   - **Firefox / Zen / LibreWolf:** `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → **`extension_puente_firefox/manifest.json`**.

---

### 3. macOS (Apple Silicon M1/M2/M3/M4 e Intel)

1. **Descomprimir el paquete:**
   - Haz doble clic sobre `HC_Universal_v3.0_Publico.zip` en Finder (ejemplo: `~/Applications/` o `~/Downloads/`).
2. **Primer arranque (autorización Gatekeeper):**
   - Haz **clic derecho** (o `Control + clic`) sobre **`HC_Universal_Mac.command`** → **Abrir** → confirma **Abrir**.
   - *(Desde Terminal: `chmod +x HC_Universal_Mac.command && ./HC_Universal_Mac.command`).*
   - El lanzador verifica Python 3.10+ (o lo instala vía Homebrew), crea `.venv`, instala dependencias, aprovecha **Apple Vision OCR** nativo para imágenes/HEIC, compila `hc_server.py` e inicia `https://127.0.0.1:8443`.
3. **Instalar el certificado HTTPS confiable en Safari y navegadores:**
   - Haz **clic derecho → Abrir** sobre **`certificados_tls/macOS/Instalar_Certificado_macOS.command`** e ingresa tu Touch ID o contraseña para aprobar `HC Universal Local Root CA` en tu Llavero de inicio de sesión (confiable en **Safari, Chrome, Edge y Brave**).
   - **Firefox / Zen en macOS:** importa `certificados_tls/macOS/hc_root_ca.crt` desde *Ajustes → Privacidad y seguridad → Certificados → Ver certificados → Autoridades → Importar*.
4. **Cargar la Extensión Puente Multi-IA `v3.0`:**
   - **Chrome / Brave / Edge:** `chrome://extensions` → **Modo de desarrollador** → **Cargar descomprimida** → **`extension_puente`**.
   - **Firefox / Zen:** `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → **`extension_puente_firefox/manifest.json`**.

---

## Certificados TLS por Navegador (`certificados_tls/`)

Por seguridad criptográfica, este repositorio **nunca** incluye claves privadas (`*.key`). Cada equipo genera automáticamente su propia Autoridad Certificadora Raíz local única (`hc_root_ca.crt`, `.cer`, `.pem`) y la expone también en el botón **`Certificado HTTPS`** de la barra superior (`https://127.0.0.1:8443/api/v1/tls/root-ca.crt`).

| Navegador | Guía dedicada incluida | Instalación |
|---|---|---|
| **Chrome, Edge, Brave, Opera, Vivaldi** | `certificados_tls/Navegadores/Chrome_Edge_Brave_Opera.md` | Script del SO o importar `hc_root_ca.crt` en *Autoridades*. |
| **Firefox, Zen, LibreWolf, Floorp** | `certificados_tls/Navegadores/Firefox_Zen_LibreWolf.md` | `about:preferences#privacy` → *Ver certificados* → *Autoridades* → *Importar* `hc_root_ca.crt`. |
| **Safari (macOS)** | `certificados_tls/Navegadores/Safari_macOS.md` | `Instalar_Certificado_macOS.command` o **Acceso a Llaveros** → *Confiar siempre*. |

---

## Resiliencia, Privacidad y Diagnóstico
- **Auto-recuperación del servidor (`HC_AUTO_RESTART=1`):** ante cualquier fallo inesperado, el lanzador reinicia automáticamente el servicio tras 2 segundos sin abrir pestañas duplicadas (`Ctrl+C` detiene limpiamente).
- **Reconexión silenciosa en navegador:** tus datos en pantalla permanecen intactos mientras el servidor reinicia.
- **Control Habeas Data (`HTTP 422`) y Paciente Cruzado (`HTTP 409`):** bloquea automáticamente mezclas de pacientes distintos en la misma cama y cualquier fuga de nombres, cédulas, fechas de nacimiento, correos, registros profesionales o instituciones.
- **Log técnico local:** las excepciones inesperadas se registran en `hc_universal/hc_errors.log` sin almacenar datos clínicos.

---

## Verificación de Integridad (`SHA-256`) y Firma Criptográfica PGP

| Archivo Principal | SHA-256 |
|---|---|
| `Iniciar_HC_Universal_Linux.desktop` | `c81cfa3cee0ab79a8bb739f3b7197eb96a3a5dc0aad2625d6e9b925d4b3e5c3b` |
| `HC_Universal_Linux.sh` | `3bd64551d533234a529aad8fff4cf32eddef8503c6d0d32460c18d27d8e34fa7` |
| `HC_Universal_Mac.command` | `3bd64551d533234a529aad8fff4cf32eddef8503c6d0d32460c18d27d8e34fa7` |
| `HC_Universal_Windows.bat` | `34be337c94e7b3fd8919891aa2c2d13cc2ca71cf74e2c55758a53ee55419f09f` |

> El listado íntegro de sumas de todos los archivos del release se encuentra en **`SHA256SUMS.txt`**.

### Verificar Integridad y Firmas PGP

```bash
# 1. Verificar sumas SHA-256 de todos los archivos del paquete
sha256sum -c SHA256SUMS.txt

# 2. Importar la clave pública oficial del autor
gpg --import hc_universal_pgp_public.asc

# 3. Verificar la firma criptográfica del release (cuando se publique SHA256SUMS.txt.asc)
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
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
