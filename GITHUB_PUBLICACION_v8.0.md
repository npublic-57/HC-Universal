# Kit Minucioso de Publicación en GitHub — HC Universal v8.0

Guía exacta de copiar y pegar en cada pantalla de GitHub para publicar **HC Universal v8.0** limpio, sin rastros de versiones previas, con puerta de calidad automática (`.github/workflows/ci.yml`), `.gitattributes` y verificación criptográfica 100% consistente.

## 1. Sección "About" (barra derecha del repositorio → ícono de engranaje)
- **Description (copia y pega):**
  `Suite clínica UCI 100% local (HTTPS TLS 1.3 · 0% RSA · Bóveda Argon2id+AES-256-GCM · .hcvault Delta · PGP Ed25519) con autocaptura multi-archivo en carpetas (Dia/Noche), Nota Médica Adicional multi-nota, privacidad híbrida Habeas Data/HIPAA, Pre-Aval/Checklist, SBAR, Swan-Ganz, VIS y MBE.`
- **Topics (etiquetas):**
  `uci icu medical privacy habeas-data hipaa tls13 ecdsa-p384 argon2id aes-gcm ed25519 sbar swan-ganz pharmacovigilance offline-first`

## 2. Archivos a Subir / Reemplazar en la Rama `main` del Repositorio
1. Elimina cualquier archivo con versión antigua (`v4.*` / `v5.*` / `v6.*`) que haya quedado en la raíz del repositorio.
2. Sube desde `HC_Universal_v8.0_carpeta/`:
   - `README.md` (portada principal — ya incluye el Sello Intrínseco y hashes exactos de v8.0)
   - `CHANGELOG.md` (historial completo e ininterrumpido `v0.0 → v8.0`)
   - `LICENSE` (MIT 2026 + aviso clínico-regulatorio y médico-legal v8.0)
   - `.gitignore` y `.gitattributes` (blindaje anti-PHI + preservación exacta CRLF/LF para hashes)
   - `hc_universal_pgp_public.asc`
   - `PROMPT_ASISTENTE_MEDICO_v8.0.md` y `META_PROMPT_ACTUALIZAR_SKILL_v8.0.md`
   - `GITHUB_PUBLICACION_v8.0.md`
   - `.github/workflows/ci.yml` (guardia anti-PHI + `py_compile` + `bash -n` + `test_suite_v8_0.py` 202/202 PASS + sumarios)
   - *(Opcionales para código abierto auditable y CI completo en `main`):* `hc_server_v8_0.py`, `build_hc_universal_v8_0.py`, `test_suite_v8_0.py`
3. **Commit message:** `Release HC Universal v8.0 (Autocaptura Multi-Archivo Dia/Noche · Nota Médica Adicional Multi-Nota · Editor Tri-Target · 202/202 PASS)`

## 3. Mensaje de Bienvenida (GitHub Discussions → Announcements → Pin)
- **Título:** `¡Bienvenido a HC Universal v8.0!`
- **Cuerpo:**
```markdown
# ¡Bienvenido a HC Universal v8.0!

**HC Universal v8.0** consolida historias clínicas extensas de UCI (500+ páginas, laboratorios, cultivos, imágenes, balances, Swan-Ganz y VIS) con **anonimización híbrida 100% local (3 capas)** y **Bóveda Cifrada Total (`Argon2id + AES-256-GCM` + respaldos incrementales `.hcvault` delta, 0% RSA)** para que el médico mantenga control clínico y privacidad absolutos.

- **Instalación para todos (0 permisos de administrador / 0 `sudo`):** descarga `HC_Universal_v8.0_Publico.zip` en **Releases** y sigue la guía paso a paso "Para Dummies" en `README.md`.
- **Entrega de Turno SBAR (individual y multi-paciente):** lista para copiar y pegar en Excel, LibreOffice o LibreWolf sin logo de clínica ni nombre de médico.
- **Autenticidad verificable:** clave pública PGP Ed25519 (`B34A238E1948A05E`) y sello intrínseco HMAC-SHA384 incrustados en el código.

¿Sugerencias clínicas o formatos nuevos de historia? Abre un *Issue* (**siempre sin datos reales de pacientes ni carpetas `hc_datos/` o `casos/`**).
```

## 4. Configuración del Release en GitHub (`Releases` → `Draft a new release`)
- **Tag:** `v8.0` (*Create new tag: v8.0 on publish*)
- **Target:** `main`
- **Release title:** `HC Universal v8.0 — Suite Clínica UCI Cifrada (Privacidad Híbrida · Argon2id + AES-256-GCM · .hcvault Delta · TLS 1.3 · 0% RSA · Win/Linux/macOS)`
- **Marcar:** `Set as the latest release`

### Texto para pegar en "Describe this release"
```markdown
## HC Universal v8.0 — Release Mayor Modular Certificado 360° (202/202 Pruebas Forenses PASS)

**HC Universal v8.0** consolida la arquitectura modular (`hc_universal_src/` -> monolito portable), inteligencia clínica longitudinal 100% offline, entrega institucional ISBAR `.xlsx` nativa fiel a formato hospitalario UCI, Tablero Global de Ronda en vivo y verificación criptográfica asimétrica Ed25519 (0% RSA · TLS 1.3 · Argon2id + AES-256-GCM · 0 permisos de administrador ni `sudo`).

### Novedades Principales de v8.0 (Los 5 Horizontes)
- **Horizonte 2 — Arquitectura Modular Reproducible (`hc_universal_src/` → Monolito Portable):** 12 módulos Python limpios (`01_core_security.py` a `12_watcher_and_api.py`) ensamblados bit a bit por `build_hc_universal_v8_0.py` en `hc_server_v8_0.py`, 4 lanzadores autocontenidos y 3 actualizadores In-Place (0% PowerShell Bypass, 0 root/sudo).
- **Horizonte 3 — Inteligencia Clínica Longitudinal 100% Offline (`POST /api/v1/clinical/longitudinal`):** motor determinístico **SOFA y ΔSOFA** en 6 dominios con alerta **Sepsis-3 (`ΔSOFA >= +2`)**, alerta de **Velocidad de Corrección de Sodio (`ΔNa+ > 8` ALTO / `> 10` CRÍTICO riesgo desmielinización osmótica)**, **Contador Exacto de Días de Antibiótico Activo (PROA `>= 7 días` sin inventar fechas)**, comparador **Ayer vs. Hoy** (10 laboratorios + cultivos/imágenes) y **gráficos de tendencia SVG 100% offline** (VIS, Lactato, PaFi, Creatinina, Sodio, Balance) conectados al Panel Verde.
- **Horizonte 4 — Entrega Institucional ISBAR `.xlsx` Nativo + Tablero Global de Ronda (`POST /api/v1/ai/isbar-all`, `POST /api/v1/ai/isbar-xlsx/export`, `GET /api/v1/ronda/tablero-global`):** exportación `.xlsx` fiel al formato hospitalario UCI (`DD mmm`, `C1:F1` `FORMATO DE ENTREGA DE TURNO UCI`, Fila 2 Servicio/Médico local/Fecha, Fila 3 congelada `A4` con 6 columnas `Cama | I – Identificación | S – Situación | B – Información | A – Evaluación | R – Recomendaciones`, comentario en `B3`, anti-Formula Injection y Candado Habeas Data `HTTP 422`), editor inline de 6 columnas, anexado de pestaña diaria a libro `.xlsx` histórico existente, fallback OOXML en Python puro (0 dependencias) y **Tablero Global de Ronda** con semáforo de gravedad por cama en vivo.
- **Horizonte 5 — Verificación Asimétrica Real Ed25519 (0% RSA) + CSP3 Nonce (`GET /api/v1/security/ed25519-verify`, `POST /api/v1/security/verify-signature`):** extracción real de la clave pública Ed25519 de 32 bytes desde el bloque OpenPGP `B34A238E1948A05E`, validación real `Ed25519PublicKey.verify()` e inyección de nonce criptográfico CSP3 único por petición en `GET /`, manteniendo Sello Intrínseco HMAC-SHA384 `3413c2c6bbd66cae8c919efe53331154cd69e92550f403ee597083904ce371ea427de7dfa871d36171ef65c48f018bdc`.
- **Horizonte 1 + Base Endurecida v7.7:** 0 emojis/dingbats en UI, 100% botones/selects con tooltip, extensiones Chromium/Firefox con paridad 7/7 y `new URL()` estricto, bóveda fail-closed con bloqueo `HTTP 423`, `requirements.txt`, `.gitattributes` y CI Forense verde (202/202 PASS).

### Inicio Rápido "Para Dummies" (3 pasos)
1. Descarga **`HC_Universal_v8.0_Publico.zip`** y descomprímelo.
2. Ejecuta tu lanzador: **Windows** (`HC_Universal_Windows.bat`), **Linux** (`Iniciar_HC_Universal_Linux.desktop` o `./HC_Universal_Linux.sh`) o **macOS** (clic derecho → Abrir en `HC_Universal_Mac.command`).
3. En `https://127.0.0.1:8443`, pulsa **Instalar / Verificar Certificado**, elige tu modo de Bóveda y carga `extension_puente_v8.0.zip` (o `extension_puente_firefox_v8.0.zip`).

### Verificación de Integridad (SHA-256) — Artefactos `v8.0`

| Archivo | SHA-256 |
| --- | --- |
| `HC_Universal_Windows.bat` | `8d00a73a65bca1f25320b26df7bb6076feb5891abf603da38d5527e6e6cb5b98` |
| `HC_Universal_Linux.sh` | `b301a1a6d79c8d473d8f7980356db5b23d2a28e0514ccae8f0aa0f36e16d79e6` |
| `HC_Universal_Mac.command` | `b301a1a6d79c8d473d8f7980356db5b23d2a28e0514ccae8f0aa0f36e16d79e6` |
| `Iniciar_HC_Universal_Linux.desktop` | `b597ec7968cd94e7dcbbcefbd5c733fdd11343da02b60973a1a5880044392b9a` |
| `Actualizar_HC_Universal_Windows.bat` | `c7c5a4d6f0e1063593abca9e2091a12fd05c536df58a52a8cf143d9a742b1a20` |
| `Actualizar_HC_Universal_Linux.sh` | `ed40b49efd7d15e39f1ccd2a438f84522faae4fd82d3f5d77a0a7279a3c8e752` |
| `Actualizar_HC_Universal_Mac.command` | `ed40b49efd7d15e39f1ccd2a438f84522faae4fd82d3f5d77a0a7279a3c8e752` |
| `certificados_tls_v8.0.zip` | `ebbf1793f0be2fe87d10c4da1a27707ce7da4fc8a5f323acd85cd4e617773323` |
| `extension_puente_v8.0.zip` | `9ad0f089144515938ca41cba3944ee14ebac02ad87a6230903dbcf7db82f3dda` |
| `extension_puente_firefox_v8.0.zip` | `ac61ff6da6b69c4ebfca222be3adff95f098953e5cefd61e9ad4f49d1f11f5c7` |
| `PROMPT_ASISTENTE_MEDICO_v8.0.md` | `725bedca7906b1ad9a73600cdbe275b874105ffebdb52faf813d32f23ec78cb0` |
| `META_PROMPT_ACTUALIZAR_SKILL_v8.0.md` | `790c8d5fd7976a922944bee30b8f1a782ec7abf6c7fd29de3ce012eafc54c7d3` |
| `CHANGELOG.md` | `7b55e744a0a9425f4c8681a14ec717987a5083ee36168775534e6030fee7e70c` |
| `.gitignore` | `a08eeaf52b5086691f00ef69fbf08adaa52de8a374cd4b711b4b932a75b21596` |
| `LICENSE` | `d7bf5b21e09b5c0c4d30f49fff586ad4df632f787dc05da1af9ab02ca73ee091` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` |
| `hc_server_v8_0.py` | `682355597204975f819867f3c8976844a8184671dc8912d1d00489f069ccd2fd` |
| `build_hc_universal_v8_0.py` | `c7a9a5f57ea06f43497eb5b677fc7fd73b74e0e0893ec5f0138aad91e1349a55` |
| `test_suite_v8_0.py` | `3cccf6d6968dafcfb85c29ca5c789baae966552f5bd009b1d05e5b86c71e23f2` |
| `.github/workflows/ci.yml` | `8a1897afaba42809b8a247b20466a9a1739756a87d00996d0318863e7823323f` |
| `.gitattributes` | `1b57cb6c8684493c04165bac5ba3f2a3f978c834e9e60b41965a21db76ba9195` |
| `requirements.txt` | `02952f0deaf5b996e898ae3beda0326f0d97ef94d402a96cd56c9cd1aab6db7f` |
| `hc_universal_src/01_core_security.py` | `e60827d06f6e109dcd59104d5236559fd2735f0de6c743b41d53f75d79fcefae` |
| `hc_universal_src/02_privacy_anonymizer.py` | `42a39f161695492f6a12a07c835e5ce2da9b6fc3aebe973342dd8f455e1cbcd8` |
| `hc_universal_src/03_vault_crypto.py` | `c51cd0774e00e5d521736d702a60ed819232be2993741357434a5df84b14a860` |
| `hc_universal_src/04_forensic_guard.py` | `ded1d028b3d25b3223533c6d95349d3d7529bbd7ec782cfa4d817ca0c838c513` |
| `hc_universal_src/05_clinical_extractors.py` | `3abf7433604624cf04c7488e88343e30016898acc85c3c011c43db63e6457f59` |
| `hc_universal_src/06_ai_extensions.py` | `70e25820ecc6480676212f8ef1492de42a921880a60a6f0975317753514ce5a8` |
| `hc_universal_src/07_pharma_clinical_audit.py` | `87325bc235aa7db40d9da40dbdf83071c300f3528705d9bee6135900bbadf1d4` |
| `hc_universal_src/08_ed25519_crypto_v8.py` | `54ebf85df463cb85be396ee27b803702afc08e23d3def7737d50199d892f300d` |
| `hc_universal_src/09_longitudinal_v8.py` | `1a5c1d6ddeb043dda12aac91a9b82a290bf88990310ead7be49f6f41cd3bf4a5` |
| `hc_universal_src/10_isbar_xlsx_v8.py` | `a56cb6d57ca5c60db4748b9d4274f7dbfb6c4b715b203303a00763b429fd2f68` |
| `hc_universal_src/11_ui_html.py` | `9644eb1996fb0e8d4c7fa009131421d9892d7b6a64bd965e011ac872df33d657` |
| `hc_universal_src/12_watcher_and_api.py` | `f604b10f24b9907c42f55f566116619265f76226332fc79966fc7c403f95bc4c` |

> Los hashes de los tres paquetes `.zip` (`Actualizador`, `Publico` y `Completa`) (`HC_Universal_v8.0_Publico.zip` y `HC_Universal_v8.0_Completa.zip`) se entregan en `RELEASE_v8.0_SUMARIOS.txt` (archivo externo a los `.zip` para evitar circularidad criptográfica). Verifica todos los archivos descomprimidos de una sola vez con `SHA256SUMS.txt`, `SHA384SUMS.txt` y sus firmas `.asc`/`.sig` generadas con la llave Ed25519 `7D7AA49BF49E6772640E6805B34A238E1948A05E`.
```

## 5. Compilación y Empaquetado Reproducible en 1 Comando (Futuras Versiones)
Desde `HC_Universal_v8.0_carpeta/`:
```bash
python3 build_hc_universal_v8_0.py --package
```
Regenera y sincroniza al 100% los 4 lanzadores y 3 actualizadores In-Place, `.github/workflows/ci.yml`, `.gitattributes`, `GITHUB_PUBLICACION_v8.0.md`, ambos `README.md`, `SHA256SUMS.txt`, `SHA384SUMS.txt`, `HC_Universal_v8.0_Publico.zip`, `HC_Universal_v8.0_Completa.zip` y `RELEASE_v8.0_SUMARIOS.txt`.

## 6. Firma Criptográfica Final (PGPony en iPhone o `gpg` en PC) Antes de Publicar
1. Descomprime `HC_Universal_v8.0_Publico.zip` y verifica `sha256sum -c SHA256SUMS.txt && sha384sum -c SHA384SUMS.txt`.
2. Firma **fuera** de los `.zip` `SHA256SUMS.txt`, `SHA384SUMS.txt` y `RELEASE_v8.0_SUMARIOS.txt` con tu clave privada Ed25519 `Npublic57 (B34A238E1948A05E)` usando **PGPony** o `gpg --detach-sign --armor`.
3. Adjunta `HC_Universal_v8.0_Publico.zip`, `HC_Universal_v8.0_Completa.zip`, `SHA256SUMS.txt`, `SHA384SUMS.txt`, `RELEASE_v8.0_SUMARIOS.txt`, sus firmas `.sig`/`.asc` y `hc_universal_pgp_public.asc` en **Attach binaries** del Release `v8.0` en GitHub.
