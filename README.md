# HC Universal v7.0 — Suite Clínica UCI 100% Local, Cifrada y Auditada

- **Versión Oficial:** `v7.0` (Release Mayor Certificado 360° · **95/95 pruebas forenses PASS**)
- **Paquete:** ``HC_Universal_v7.0_Publico.zip` (`HC_Universal_v7.0_release/`)`
- **Dirección Local Cifrada:** `https://127.0.0.1:8443`
- **Criptografía (0% RSA):** TLS 1.3 exclusivo · ECDSA P-384 / SHA-384 (180 días) · Bóveda Total `vault/` con Argon2id (64 MiB) + AES-256-GCM (AEAD/AAD) · Respaldos Incrementales `.hcvault` Delta · Autoría PGP Ed25519 + Sello Intrínseco HMAC-SHA384
- **Arranque Dual Sin Permisos Especiales:** 100% funcional en Windows, Linux y macOS sin administrador, sin `sudo`, sin `root` y sin PowerShell Bypass (auto-detección **Modo Corporativo / Hospitalario** vs. **Modo PC Personal**)
- **Cumplimiento Legal:** Ley 1581 de 2012 (Habeas Data), Ley 23 de 1981 (Ética Médica), Resolución 1995 de 1999 y HIPAA Safe Harbor

---

## ¿Qué es HC Universal v7.0?

**HC Universal v7.0** es una suite clínica 100% local para médicos de cuidado intensivo (UCI) y hospitalización diseñada para trabajar con **cero exposición de datos de pacientes**:

1. **Privacidad Híbrida 100% Local (3 Capas):** consolida historias clínicas extensas (500+ páginas, laboratorios, imágenes, cultivos, balances, monitoría Swan-Ganz de 30 variables e Índice Vasopresor-Inotrópico VIS) ocultando automáticamente datos del paciente, acompañantes en prosa libre, clínica y personal antes de usar cualquier IA (lista blanca de epónimos médicos + Candado Habeas Data `HTTP 422`).
2. **Separación Blindada `casos/` vs. `vault/` + Respaldos `.hcvault` Delta:** mantiene tus archivos crudos offline intactos en `hc_datos/casos/` (jamás salen a internet ni entran a Git) y cifra todo el estado clínico en `vault/` con nombres anónimos en disco, 3 modos de bóveda y sincronización incremental cifrada (`.hcvault` delta AEAD con rechazo inmediato ante alteración).
3. **Motores Clínicos y Farmacovigilancia en Tiempo Real:** verificación fuente-vs-borrador para Swan-Ganz (`<= 24 h` y detección dinámica de ECMO VA), cálculo VIS (Gaies) estricto por cláusula, aislamiento total por cama (`targetCama` / `alertsSeq`) en los Boxes Rojo (Farmacovigilancia) y Verde (Hallazgos Críticos), Bitácora Cronológica del Turno, Pre-Aval / Editor Pantalla Completa / Checklist Interactivo del Plan y **Entrega de Turno SBAR** individual o multi-paciente lista para Excel, LibreOffice o LibreWolf.

> **Aviso Médico-Legal:** HC Universal v7.0 es una herramienta de apoyo documental y vigilancia clínica. No diagnostica, no prescribe y no sustituye el criterio ni el examen en cabecera del médico tratante.

---

## Guía Paso a Paso "Para Dummies" (Sin Conocimientos Técnicos)

No necesitas saber programar ni pedir claves de administrador al área de sistemas.

### Paso 1 — Descargar y Descomprimir
1. Crea una carpeta limpia en tu Escritorio o en Documentos llamada `HC_Universal_v7`.
2. Descarga **`HC_Universal_v7.0_Publico.zip`** desde la sección **Releases** y guárdalo dentro de esa carpeta.
3. Descomprímelo:
   - **Windows:** clic derecho sobre el `.zip` → **Extraer todo...** → **Extraer**.
   - **Linux:** clic derecho sobre el `.zip` → **Extraer aquí**.
   - **macOS:** haz doble clic sobre el `.zip`.
4. Abre la carpeta extraída (`HC_Universal_v7.0_release`).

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

### Paso 5 — Instalar la Extensión Puente v7.0 (para tu IA web en 1 clic)
- **Brave / Chrome / Edge / Opera / Vivaldi:** descomprime `extension_puente_v7.0.zip` en una carpeta fija → abre `brave://extensions` (o `chrome://extensions`) → activa **Modo de desarrollador** → quita versiones anteriores → pulsa **Cargar descomprimida** y elige `extension_puente`.
- **Firefox / Zen / LibreWolf:** descomprime `extension_puente_firefox_v7.0.zip` → abre `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → elige `extension_puente_firefox/manifest.json`.
- Regresa a `https://127.0.0.1:8443` y presiona `Ctrl + F5`.

### Paso 6 — Uso en Ronda UCI (4 pasos)
1. Selecciona clínica e intervalo de camas (ej. `UCI 1-24`) → **Crear camas e ir al Paso 2**.
2. Selecciona una cama, arrastra PDFs / ODT / Excel / imágenes / texto → **Consolidar y Anonimizar** (verifica 0 fugas).
3. Genera **Historia Clínica**, **Evolución Día** o **Evolución Noche**, revisa en el **Editor Pantalla Completa / Checklist Plan** y pulsa **Aprobar y Dar Aval Final**.
4. Al cerrar turno, abre **Entrega de Turno (Cuadro SBAR)** → **Generar tabla SBAR de todos los pacientes** → **Copiar tabla (Excel / LibreOffice)** o descarga `.tsv` / `.html` / `.docx`.

---

## Reconstrucción, Empaquetado y Auditoría Forense (Carpeta Completa)

`HC_Universal_v7.0_Completa.zip` incluye el código fuente íntegro (`hc_server_v7_0.py`), el compilador reproducible (`build_hc_universal_v7_0.py`), la suite forense de **95 escenarios** (`test_suite_v7_0.py`), `.gitattributes` y el workflow de CI (`.github/workflows/ci.yml`):

```bash
sha256sum -c SHA256SUMS.txt
sha384sum -c SHA384SUMS.txt
python3 -m py_compile hc_server_v7_0.py build_hc_universal_v7_0.py test_suite_v7_0.py
PYTHONPATH=. python3 test_suite_v7_0.py
python3 build_hc_universal_v7_0.py --package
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

### Sello Intrínseco de Autoría PGP (`v7.0`)
- **PGP Key ID:** `B34A238E1948A05E` · **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **Sello Intrínseco HMAC-SHA384 (`OFFICIAL_AUTHOR_INTRINSIC_SEAL_SHA384`):** `360ad52aa86c78e5ccec3a329c8dab017e43aae30f85505a37551e160fb7ff2f57d5029e697bb39ad3af22de495727ce`

### Tabla de Integridad — SHA-256 y SHA-384 por Archivo

| Archivo | SHA-256 | SHA-384 (prefijo) |
| --- | --- | --- |
| `HC_Universal_Windows.bat` | `3e5e4fde0fa036f23655a75025650e9e80780fbc9f3d187db4a2de694c9ac955` | `825a7e4b723e2fcf366dc69381403e30...` |
| `HC_Universal_Linux.sh` | `29bc88f6e58da16d801a0c6bbbc8c7d638e8245cc839f800edf63f0483172fdb` | `bca6347a3012e96838159e4d3c611e9f...` |
| `HC_Universal_Mac.command` | `29bc88f6e58da16d801a0c6bbbc8c7d638e8245cc839f800edf63f0483172fdb` | `bca6347a3012e96838159e4d3c611e9f...` |
| `Iniciar_HC_Universal_Linux.desktop` | `8b65b4d5a64e78cd32a608e66407fc5d2ce7761a64dab0e73aaf99c8d44d5b68` | `9fd8d15e5317691c8a239562b0a8900f...` |
| `certificados_tls_v7.0.zip` | `dbde81aeaa8f48f5b5910ea0728d1e55919bd5cc8003daab1d9efdbea23ba773` | `6495ae13881fdaec3e5f6c7061aa04ec...` |
| `extension_puente_v7.0.zip` | `449244eba4cb2da25158448bb47e932e60150d6e410d01a3bd834b57a348e8ce` | `c2f44d1f2adf77ad1e3b4a81219bd961...` |
| `extension_puente_firefox_v7.0.zip` | `888f1905b180e8f7c5c1b317bb35aa459d48c4728117a73abe88b50423f9e5f4` | `eeb9216cb6a2f92378c9d12c083284e8...` |
| `PROMPT_ASISTENTE_MEDICO_v7.0.md` | `eef53704e0aa6855a922de4f2bc1313e30729a61548ac4793cd5a60c8c7152d1` | `fa3bdbb3201cc843e8274338f8b69e5a...` |
| `META_PROMPT_ACTUALIZAR_SKILL_v7.0.md` | `1a0c8664a403e6e3171be716df7f8da364ef62c5d9162482d76bde2d11b2e865` | `d82c03dfa338e8a68f987bf7973b5484...` |
| `CHANGELOG.md` | `14cee6e01d77f2683d853631df063cd79bfeaf233ce2196b512c963d59cb65b4` | `b5606707e14405cd8f1f2ef6be70825a...` |
| `.gitignore` | `d5eec0ab947751c23a8e13695ec6bb145797f3f69f6a05a29a0eeacbcd789222` | `4c10cb1b1807b8d4ca105630ca96e15f...` |
| `LICENSE` | `a4da6a83e2876e53991d3bda5a79561641031d046d513ede217e98ae2a023d3c` | `ce62ecbd69dc7204d8984ab9682b9453...` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` | `34dd1411575c4e960fe89c69531da200...` |
| `GITHUB_PUBLICACION_v7.0.md` | `07dcf77aaa93d84557c89061f161d7ac4c578ca280854bc46cae6c6ab2ece598` | `a6843d9481e5b80fb1ca480f390bd2a5...` |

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
