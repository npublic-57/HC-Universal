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
   - `.github/workflows/ci.yml` (guardia anti-PHI + `py_compile` + `bash -n` + `test_suite_v8_0.py` 221/221 PASS + sumarios)
   - *(Opcionales para código abierto auditable y CI completo en `main`):* `hc_server_v8_0.py`, `build_hc_universal_v8_0.py`, `test_suite_v8_0.py`
3. **Commit message:** `Release HC Universal v8.0 (Autocaptura Multi-Archivo Dia/Noche · Nota Médica Adicional Multi-Nota · Editor Tri-Target · 221/221 PASS)`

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
## HC Universal v8.0 — Release Mayor Modular Certificado 360° (221/221 Pruebas Forenses PASS)

**HC Universal v8.0** consolida la arquitectura modular (`hc_universal_src/` -> monolito portable), inteligencia clínica longitudinal 100% offline, entrega institucional ISBAR `.xlsx` nativa fiel a formato hospitalario UCI, Tablero Global de Ronda en vivo y verificación criptográfica asimétrica Ed25519 (0% RSA · TLS 1.3 · Argon2id + AES-256-GCM · 0 permisos de administrador ni `sudo`).

### Novedades Principales de v8.0 (Los 5 Horizontes)
- **Horizonte 2 — Arquitectura Modular Reproducible (`hc_universal_src/` → Monolito Portable):** 13 módulos Python limpios (`01_core_security.py` a `12_watcher_and_api.py`) ensamblados bit a bit por `build_hc_universal_v8_0.py` en `hc_server_v8_0.py`, 4 lanzadores autocontenidos y 3 actualizadores In-Place (0% PowerShell Bypass, 0 root/sudo).
- **Horizonte 3 — Inteligencia Clínica Longitudinal 100% Offline (`POST /api/v1/clinical/longitudinal`):** motor determinístico **SOFA y ΔSOFA** en 6 dominios con alerta **Sepsis-3 (`ΔSOFA >= +2`)**, alerta de **Velocidad de Corrección de Sodio (`ΔNa+ > 8` ALTO / `> 10` CRÍTICO riesgo desmielinización osmótica)**, **Contador Exacto de Días de Antibiótico Activo (PROA `>= 7 días` sin inventar fechas)**, comparador **Ayer vs. Hoy** (10 laboratorios + cultivos/imágenes) y **gráficos de tendencia SVG 100% offline** (VIS, Lactato, PaFi, Creatinina, Sodio, Balance) conectados al Panel Verde.
- **Horizonte 4 — Entrega Institucional ISBAR `.xlsx` Nativo + Tablero Global de Ronda (`POST /api/v1/ai/isbar-all`, `POST /api/v1/ai/isbar-xlsx/export`, `GET /api/v1/ronda/tablero-global`):** exportación `.xlsx` fiel al formato hospitalario UCI (`DD mmm`, `C1:F1` `FORMATO DE ENTREGA DE TURNO UCI`, Fila 2 Servicio/Médico local/Fecha, Fila 3 congelada `A4` con 6 columnas `Cama | I – Identificación | S – Situación | B – Información | A – Evaluación | R – Recomendaciones`, comentario en `B3`, anti-Formula Injection y Candado Habeas Data `HTTP 422`), editor inline de 6 columnas, anexado de pestaña diaria a libro `.xlsx` histórico existente, fallback OOXML en Python puro (0 dependencias) y **Tablero Global de Ronda** con semáforo de gravedad por cama en vivo.
- **Horizonte 5 — Verificación Asimétrica Real Ed25519 (0% RSA) + CSP3 Nonce (`GET /api/v1/security/ed25519-verify`, `POST /api/v1/security/verify-signature`):** extracción real de la clave pública Ed25519 de 32 bytes desde el bloque OpenPGP `B34A238E1948A05E`, validación real `Ed25519PublicKey.verify()` e inyección de nonce criptográfico CSP3 único por petición en `GET /`, manteniendo Sello Intrínseco HMAC-SHA384 `1595ed15d3f2ac85c346a454435b6b34681e2df8b09a6b41ddd64f24b338967079e2e18ce32e50d5a33f0769d3666c4f`.
- **Horizonte 1 + Base Endurecida v7.7:** 0 emojis/dingbats en UI, 100% botones/selects con tooltip, extensiones Chromium/Firefox con paridad 7/7 y `new URL()` estricto, bóveda fail-closed con bloqueo `HTTP 423`, `requirements.txt`, `.gitattributes` y CI Forense verde (221/221 PASS).

### Inicio Rápido "Para Dummies" (3 pasos)
1. Descarga **`HC_Universal_v8.0_Publico.zip`** y descomprímelo.
2. Ejecuta tu lanzador: **Windows** (`HC_Universal_Windows.bat`), **Linux** (`Iniciar_HC_Universal_Linux.desktop` o `./HC_Universal_Linux.sh`) o **macOS** (clic derecho → Abrir en `HC_Universal_Mac.command`).
3. En `https://127.0.0.1:8443`, pulsa **Instalar / Verificar Certificado**, elige tu modo de Bóveda y carga `extension_puente_v8.0.zip` (o `extension_puente_firefox_v8.0.zip`).

### Verificación de Integridad (SHA-256) — Artefactos `v8.0`

| Archivo | SHA-256 |
| --- | --- |
| `HC_Universal_Windows.bat` | `ad1b32a345ec64a32ccc24c929627f18183debd07d8efcf65c952df599debc34` |
| `HC_Universal_Linux.sh` | `b2784f24c7f46bd5b172413222f006d2115997c17fe4c0f63b34aaf8a474ed4e` |
| `HC_Universal_Mac.command` | `b2784f24c7f46bd5b172413222f006d2115997c17fe4c0f63b34aaf8a474ed4e` |
| `Iniciar_HC_Universal_Linux.desktop` | `b597ec7968cd94e7dcbbcefbd5c733fdd11343da02b60973a1a5880044392b9a` |
| `Actualizar_HC_Universal_Windows.bat` | `1af5ad9334199d3fe6824afc32982142d218e3fe12b7839ece97e1c0a66fea59` |
| `Actualizar_HC_Universal_Linux.sh` | `91df18185c7afadd6f181c23fa8ed24b87f31fdc20310c2bc5e1eac8fcdad326` |
| `Actualizar_HC_Universal_Mac.command` | `91df18185c7afadd6f181c23fa8ed24b87f31fdc20310c2bc5e1eac8fcdad326` |
| `certificados_tls_v8.0.zip` | `1bb47440d20df29f426d8d02b20c8e8ea58610470993965f10e37bf686e9b41d` |
| `extension_puente_v8.0.zip` | `afefd601bd52d179f402459a0802eb68327f4935b080c39499098bf44e979d23` |
| `extension_puente_firefox_v8.0.zip` | `1adcdfb506e979be118ea043888c86091b4a0bfc0944882470eb65602b7181ae` |
| `PROMPT_ASISTENTE_MEDICO_v8.0.md` | `725bedca7906b1ad9a73600cdbe275b874105ffebdb52faf813d32f23ec78cb0` |
| `META_PROMPT_ACTUALIZAR_SKILL_v8.0.md` | `790c8d5fd7976a922944bee30b8f1a782ec7abf6c7fd29de3ce012eafc54c7d3` |
| `CHANGELOG.md` | `f9f5d9b30f8acdc8c167e7097e810987df37a418efa82a9060d68347e04ee5d1` |
| `.gitignore` | `f6e10fe1f8aa54abd5b1e703eba8996a97d4f6e5f059274797be24fecf52b9a2` |
| `LICENSE` | `d7bf5b21e09b5c0c4d30f49fff586ad4df632f787dc05da1af9ab02ca73ee091` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` |
| `hc_server_v8_0.py` | `08cdc3345a6a44abd50a66b13f60f7f275efcfb363dd721ceaf79f8b472dd008` |
| `build_hc_universal_v8_0.py` | `3feb778c0dde721fb6daf828e0d1e593122d608ff1d26db05c13799b8a19c8a6` |
| `test_suite_v8_0.py` | `51920cdcc28864d2a916218f3b53ab3266164b32ee5d4a221b7461e00182d9e5` |
| `.github/workflows/ci.yml` | `732fa2a46cee8dae1928704f078834f9d7dee15c5f92457d962ff6a5e587c23f` |
| `.gitattributes` | `1b57cb6c8684493c04165bac5ba3f2a3f978c834e9e60b41965a21db76ba9195` |
| `requirements.txt` | `6c79afa4087faa71fc1bd8573fb1a35843dbc3d1ae034a62da60396344a4fe3c` |
| `hc_universal_src/01_core_security.py` | `1aad202e2dd46f9cbd1a275ad166d03f95d5d146ef9a6614fed2e5d22682fc9f` |
| `hc_universal_src/02_privacy_anonymizer.py` | `42a39f161695492f6a12a07c835e5ce2da9b6fc3aebe973342dd8f455e1cbcd8` |
| `hc_universal_src/03_vault_crypto.py` | `dfd329cdf5a4f5944f1cf22aaf3ac57060268d0daafe4712f10b6b8c2c864747` |
| `hc_universal_src/04_forensic_guard.py` | `ded1d028b3d25b3223533c6d95349d3d7529bbd7ec782cfa4d817ca0c838c513` |
| `hc_universal_src/05_clinical_extractors.py` | `c80ecb4eac557ca45f5f1f51b119fe202b4195438f4cb28bc1f14c854663157d` |
| `hc_universal_src/06_ai_extensions.py` | `8cf93b5f2b8dad46b005870339d53d37fe41f44f49ca6ec739147033080b2a84` |
| `hc_universal_src/07_pharma_clinical_audit.py` | `87325bc235aa7db40d9da40dbdf83071c300f3528705d9bee6135900bbadf1d4` |
| `hc_universal_src/08_ed25519_crypto_v8.py` | `a03a5ea457e55973b58d055e1fcd99cdba7054c8a32b65d3d7b25f17d08ff3c3` |
| `hc_universal_src/09_longitudinal_v8.py` | `1a5c1d6ddeb043dda12aac91a9b82a290bf88990310ead7be49f6f41cd3bf4a5` |
| `hc_universal_src/10_isbar_xlsx_v8.py` | `a56cb6d57ca5c60db4748b9d4274f7dbfb6c4b715b203303a00763b429fd2f68` |
| `hc_universal_src/10b_quick_access_v81.py` | `b44e3b07c0558c6294fbe6e8d5354f5b3bd9e9503d6232f82509a2f440a1d2f4` |
| `hc_universal_src/11_ui_html.py` | `13563f50fa6affc4b64227d8f40b0468b73f7f93b23f68c55c9a76045601d480` |
| `hc_universal_src/12_watcher_and_api.py` | `c82cd01e2af2ae310f3781f97be10ae3fbc4e186442c9427c29b89d4318f2612` |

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
