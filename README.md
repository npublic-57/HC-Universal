# HC Universal v8.0 — Suite Clínica UCI 100% Local, Cifrada y Auditada

- **Versión Oficial:** `v8.0` (Release Mayor Certificado 360° · **202/202 pruebas forenses PASS**)
- **Paquete:** `HC_Universal_v8.0_Publico.zip` (`HC_Universal_v8.0_release/`)
- **Dirección Local Cifrada:** `https://127.0.0.1:8443`
- **Criptografía (0% RSA):** TLS 1.3 exclusivo · ECDSA P-384 / SHA-384 (180 días) · Bóveda Total `vault/` con Argon2id (64 MiB) + AES-256-GCM (AEAD/AAD) · Respaldos Incrementales `.hcvault` Delta · Autoría PGP Ed25519 + Sello Intrínseco HMAC-SHA384
- **Arranque Dual Sin Permisos Especiales:** 100% funcional en Windows, Linux y macOS sin administrador, sin `sudo`, sin `root` y sin PowerShell Bypass (auto-detección **Modo Corporativo / Hospitalario** vs. **Modo PC Personal**)
- **Cumplimiento Legal:** Ley 1581 de 2012 (Habeas Data), Ley 23 de 1981 (Ética Médica), Resolución 1995 de 1999 y HIPAA Safe Harbor

---

## ¿Qué es HC Universal v8.0?

**HC Universal v8.0** es una suite clínica 100% local para médicos de cuidado intensivo (UCI) y hospitalización diseñada para trabajar con **cero exposición de datos de pacientes**:

1. **Privacidad Híbrida 100% Local (3 Capas):** consolida historias clínicas extensas (500+ páginas, laboratorios, imágenes, cultivos, balances, monitoría Swan-Ganz de 30 variables e Índice Vasopresor-Inotrópico VIS) ocultando automáticamente datos del paciente, acompañantes en prosa libre, clínica y personal antes de usar cualquier IA (lista blanca de epónimos médicos + Candado Habeas Data `HTTP 422`).
2. **Separación Blindada `casos/` vs. `vault/` + Respaldos `.hcvault` Delta:** mantiene tus archivos crudos offline intactos en `hc_datos/casos/` (jamás salen a internet ni entran a Git) y cifra todo el estado clínico en `vault/` con nombres anónimos en disco, 3 modos de bóveda y sincronización incremental cifrada (`.hcvault` delta AEAD con rechazo inmediato ante alteración).
3. **Motores Clínicos y Farmacovigilancia en Tiempo Real:** verificación fuente-vs-borrador para Swan-Ganz (`<= 24 h` y detección dinámica de ECMO VA), cálculo VIS (Gaies) estricto por cláusula, aislamiento total por cama (`targetCama` / `alertsSeq`) en los Boxes Rojo (Farmacovigilancia) y Verde (Hallazgos Críticos), Bitácora Cronológica del Turno, Pre-Aval / Editor Pantalla Completa / Checklist Interactivo del Plan y **Entrega de Turno SBAR** individual o multi-paciente lista para Excel, LibreOffice o LibreWolf.

> **Aviso Médico-Legal:** HC Universal v8.0 es una herramienta de apoyo documental y vigilancia clínica. No diagnostica, no prescribe y no sustituye el criterio ni el examen en cabecera del médico tratante.

---

## Guía Paso a Paso "Para Dummies" (Sin Conocimientos Técnicos)

No necesitas saber programar ni pedir claves de administrador al área de sistemas.

### Paso 1 — Descargar y Descomprimir
1. Crea una carpeta limpia en tu Escritorio o en Documentos llamada `HC_Universal_v8`.
2. Descarga **`HC_Universal_v8.0_Publico.zip`** desde la sección **Releases** y guárdalo dentro de esa carpeta.
3. Descomprímelo:
   - **Windows:** clic derecho sobre el `.zip` → **Extraer todo...** → **Extraer**.
   - **Linux:** clic derecho sobre el `.zip` → **Extraer aquí**.
   - **macOS:** haz doble clic sobre el `.zip`.
4. Abre la carpeta extraída (`HC_Universal_v8.0_release`).

### Paso 2 — Abrir el Programa (elige tu computador)

#### Windows (Windows 10 / 11 — sin permisos de administrador ni PowerShell Bypass)
1. Haz doble clic en **`HC_Universal_Windows.bat`**.
2. Si aparece una pantalla azul (*"Windows protegió su PC"*): haz clic en **Más información** → **Ejecutar de todas formas**.
3. Verás el progreso en la ventana negra (1 a 3 minutos la primera vez). En equipos hospitalarios con EDR entra automáticamente en **Modo Corporativo** limpio; en tu PC personal instala el entorno completo.
4. Cuando termine, se abrirá sola tu página en `https://127.0.0.1:8443`. **No cierres la ventana negra** mientras trabajas (ciérrala al terminar tu turno).

#### Linux (Ubuntu, Debian, Mint, Fedora, Arch — sin `sudo` / sin `root`)
- **Forma fácil (doble clic):** haz doble clic en **`Iniciar_HC_Universal_Linux.desktop`** (si pregunta *"¿Permitir lanzar?"*, elige **Permitir y lanzar**).
- **Forma por terminal (2 líneas):** clic derecho dentro de la carpeta → **Abrir en una terminal**, pega esto y presiona Enter:
  ```bash
  chmod +x HC_Universal_Linux.sh
  ./HC_Universal_Linux.sh
  ```

#### macOS (MacBook / iMac M1–M4 o Intel — sin `sudo`)
1. Haz **clic derecho** (o `Control + clic`) sobre **`HC_Universal_Mac.command`** → **Abrir** → confirma **Abrir**.
2. Si macOS lo bloquea por cuarentena de descarga, abre **Terminal** en esa carpeta y ejecuta una sola vez:
   ```bash
   xattr -d com.apple.quarantine HC_Universal_Mac.command && chmod +x HC_Universal_Mac.command && ./HC_Universal_Mac.command
   ```

### Paso 3 — Quitar el Aviso de Certificado HTTPS (solo la primera vez)
1. Al abrir `https://127.0.0.1:8443`, si el navegador muestra *"Tu conexión no es privada"*, pulsa **Configuración avanzada** → **Continuar a 127.0.0.1 (no seguro)** solo esta primera vez.
2. Baja al pie de la página y pulsa el botón verde **"Instalar / Verificar Certificado"**.
3. Cierra y vuelve a abrir el navegador (en Brave escribe `brave://restart` y presiona Enter). Verás el candado seguro **TLS 1.3**.

### Paso 4 — Activar tu Bóveda Cifrada
La primera vez que entres, elige tu modo en 1 clic:
- **PC Propio (Recomendado — Sin aprender claves):** desbloqueo automático ligado al llavero del equipo, cifrado AES-256-GCM en disco y nombres anónimos. **Escanea el código QR de Recuperación** con tu teléfono por si algún día cambias de equipo.
- **Clave Maestra (ideal para USB):** clave de 6+ caracteres derivada con Argon2id (64 MiB) + QR de Recuperación + respaldos incrementales **`.hcvault` delta**.
- **Turno Efímero (PC público de UCI):** llave solo en RAM + **QR de Continuidad anti-apagón**. Al finalizar tu turno pulsa **Finalizar turno y destruir datos**.
- **Bloqueo instantáneo al levantarte:** pulsa **Bloquear** o presiona **`Ctrl + Shift + L`**.

### Paso 5 — Instalar la Extensión Puente v8.0 (para tu IA web en 1 clic)
- **Brave / Chrome / Edge / Opera / Vivaldi:** descomprime `extension_puente_v8.0.zip` en una carpeta fija → abre `brave://extensions` (o `chrome://extensions`) → activa **Modo de desarrollador** → quita versiones anteriores → pulsa **Cargar descomprimida** y elige `extension_puente`.
- **Firefox / Zen / LibreWolf:** descomprime `extension_puente_firefox_v8.0.zip` → abre `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → elige `extension_puente_firefox/manifest.json`.
- Regresa a `https://127.0.0.1:8443` y presiona `Ctrl + F5`.

### Paso 6 — Uso en Ronda UCI (4 pasos)
1. Selecciona clínica e intervalo de camas (ej. `UCI 1-24`) → **Crear camas e ir al Paso 2**.
2. Selecciona una cama, arrastra PDFs / ODT / Excel / imágenes / texto → **Consolidar y Anonimizar** (verifica 0 fugas).
3. Genera **Historia Clínica**, **Evolución Día** o **Evolución Noche**, revisa en el **Editor Pantalla Completa / Checklist Plan** y pulsa **Aprobar y Dar Aval Final**.
4. Al cerrar turno, abre **Entrega de Turno (Cuadro SBAR)** → **Generar tabla SBAR de todos los pacientes** → **Copiar tabla (Excel / LibreOffice)** o descarga `.tsv` / `.html` / `.docx`.

---

## Reconstrucción, Empaquetado y Auditoría Forense (Carpeta Completa)

`HC_Universal_v8.0_Completa.zip` incluye el código fuente íntegro (`hc_server_v8_0.py`), el compilador reproducible (`build_hc_universal_v8_0.py`), la suite forense de **168 escenarios** (`test_suite_v8_0.py`), `.gitattributes` y el workflow de CI (`.github/workflows/ci.yml`):

```bash
sha256sum -c SHA256SUMS.txt
sha384sum -c SHA384SUMS.txt
python3 -m py_compile hc_server_v8_0.py build_hc_universal_v8_0.py test_suite_v8_0.py
PYTHONPATH=. python3 test_suite_v8_0.py
python3 build_hc_universal_v8_0.py --package
```

---

## Certificación de Autenticidad e Integridad Criptográfica

1. **Verificar sumarios SHA-256 y SHA-384 (todos los archivos a la vez):**
   - **Linux:** `sha256sum -c SHA256SUMS.txt && sha384sum -c SHA384SUMS.txt`
   - **macOS:** `shasum -a 256 -c SHA256SUMS.txt && shasum -a 384 -c SHA384SUMS.txt`
   - **Windows (PowerShell):** `Get-FileHash .\HC_Universal_Windows.bat -Algorithm SHA256`
2. **Verificar firma PGP Ed25519 del autor (0% RSA):**
   ```bash
   gpg --import hc_universal_pgp_public.asc
   gpg --fingerprint B34A238E1948A05E
   gpg --verify SHA384SUMS.txt.asc SHA384SUMS.txt
   gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
   ```
   *(En iPhone con **PGPony**: importa `hc_universal_pgp_public.asc`, selecciona `SHA384SUMS.txt` y su firma `.sig`/`.asc` → Compartir → PGPony → confirma **Valid** con huella `7D7AA49BF49E6772640E6805B34A238E1948A05E`.)*
3. **Verificación en vivo:** abre **Auditoría Cripto** en `https://127.0.0.1:8443` (`/api/v1/security/integrity`) y confirma `ok: true`, `crypto_rsa_free: true`, `pgp_intrinsic_seal_verified: true` y Key ID `B34A238E1948A05E`.

### Sello Intrínseco de Autoría PGP (`v8.0`)
- **PGP Key ID:** `B34A238E1948A05E` · **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **Sello Intrínseco HMAC-SHA384 (`OFFICIAL_AUTHOR_INTRINSIC_SEAL_SHA384`):** `3413c2c6bbd66cae8c919efe53331154cd69e92550f403ee597083904ce371ea427de7dfa871d36171ef65c48f018bdc`

### Tabla de Integridad — SHA-256 y SHA-384 por Archivo

| Archivo | SHA-256 | SHA-384 (prefijo) |
| --- | --- | --- |
| `HC_Universal_Windows.bat` | `8d00a73a65bca1f25320b26df7bb6076feb5891abf603da38d5527e6e6cb5b98` | `1020edf35254015f7b2ebcad0c3ff5a3...` |
| `HC_Universal_Linux.sh` | `b301a1a6d79c8d473d8f7980356db5b23d2a28e0514ccae8f0aa0f36e16d79e6` | `b9f9b18fadf2a2c695ba01119a9486c3...` |
| `HC_Universal_Mac.command` | `b301a1a6d79c8d473d8f7980356db5b23d2a28e0514ccae8f0aa0f36e16d79e6` | `b9f9b18fadf2a2c695ba01119a9486c3...` |
| `Iniciar_HC_Universal_Linux.desktop` | `b597ec7968cd94e7dcbbcefbd5c733fdd11343da02b60973a1a5880044392b9a` | `95f4796afd00764a838b5c5e324e09da...` |
| `Actualizar_HC_Universal_Windows.bat` | `c7c5a4d6f0e1063593abca9e2091a12fd05c536df58a52a8cf143d9a742b1a20` | `d9fa94e4e6608b6a39cfdd13e03d99db...` |
| `Actualizar_HC_Universal_Linux.sh` | `ed40b49efd7d15e39f1ccd2a438f84522faae4fd82d3f5d77a0a7279a3c8e752` | `e47166b4dbcc388cf4728e466e60fbfb...` |
| `Actualizar_HC_Universal_Mac.command` | `ed40b49efd7d15e39f1ccd2a438f84522faae4fd82d3f5d77a0a7279a3c8e752` | `e47166b4dbcc388cf4728e466e60fbfb...` |
| `certificados_tls_v8.0.zip` | `ebbf1793f0be2fe87d10c4da1a27707ce7da4fc8a5f323acd85cd4e617773323` | `10ebd3938012ca47c609d74f2774b64b...` |
| `extension_puente_v8.0.zip` | `9ad0f089144515938ca41cba3944ee14ebac02ad87a6230903dbcf7db82f3dda` | `a7743f315448a8c158464f6526e1fe42...` |
| `extension_puente_firefox_v8.0.zip` | `ac61ff6da6b69c4ebfca222be3adff95f098953e5cefd61e9ad4f49d1f11f5c7` | `8ca6d094384adbb98619b9786b3aa902...` |
| `PROMPT_ASISTENTE_MEDICO_v8.0.md` | `725bedca7906b1ad9a73600cdbe275b874105ffebdb52faf813d32f23ec78cb0` | `775e520ff5bd628c7f77048cd0b5ef32...` |
| `META_PROMPT_ACTUALIZAR_SKILL_v8.0.md` | `790c8d5fd7976a922944bee30b8f1a782ec7abf6c7fd29de3ce012eafc54c7d3` | `194b9534259fc3b1f997535461c57d4e...` |
| `CHANGELOG.md` | `7b55e744a0a9425f4c8681a14ec717987a5083ee36168775534e6030fee7e70c` | `454d0e956e228bd8e755197e1fa11f6e...` |
| `.gitignore` | `a08eeaf52b5086691f00ef69fbf08adaa52de8a374cd4b711b4b932a75b21596` | `c6f3cb1f0fa5545c1c19a9c0c95ab144...` |
| `LICENSE` | `d7bf5b21e09b5c0c4d30f49fff586ad4df632f787dc05da1af9ab02ca73ee091` | `926d5408c0282ebcc3d1ee8342bdc192...` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` | `34dd1411575c4e960fe89c69531da200...` |
| `GITHUB_PUBLICACION_v8.0.md` | `f6ab2c764f9923549dd9559e36cf7ae44f53d3e76e90df9d89d5787225e318d5` | `84ca3b33ca5b8b40d0911314fdedb341...` |

### Clave Pública PGP Oficial (Ed25519 / Cv25519 — 0% RSA)
- **Identidad:** `Npublic57 <h.pout003@passmail.com>`
- **Key ID:** `B34A238E1948A05E` · **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **SHA-256 de `hc_universal_pgp_public.asc`:** `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4`

```text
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
