# HC Universal v5.0 — Suite Clínica UCI 100% Local y Cifrada

> **Versión Oficial:** `v5.0` · **Paquete:** HC_Universal_v5.0_Publico.zip (carpeta `HC_Universal_v5.0_release/`) · **Dirección Local Cifrada:** `https://127.0.0.1:8443` · **Seguridad:** **0% RSA · TLS 1.3 Exclusivo · ECDSA P-384 / SHA-384 (180 días) · Bóveda AES-256-GCM / PBKDF2-SHA384 · Autoría PGP Ed25519 Incrustada · Instalación 100% Sin Root/Sudo/Admin** · **Cumplimiento Legal:** Ley 1581 de 2012 (Habeas Data), Ley 23 de 1981, Resolución 1995 de 1999 y HIPAA Safe Harbor.

---

## ¿Qué es HC Universal v5.0?

**HC Universal v5.0** es una aplicación local para médicos intensivistas y de hospitalización que consolida historias clínicas extensas (500+ páginas, laboratorios, cultivos, imágenes, balances de líquidos, Índice Vasopresor-Inotrópico VIS y monitoría Swan-Ganz de 30 variables) **sin enviar jamás datos identificables de pacientes a internet** (Candado Habeas Data HTTP 422). Todo corre dentro de tu propio computador y funciona en **Windows, Linux y macOS**, incluso en computadores hospitalarios **sin permisos de administrador, sin `sudo` y sin contraseña `root`**.

---

## Guía Paso a Paso "Para Dummies" (Sin Conocimientos de Computador)

Sigue estos pasos en orden exacto. No necesitas saber programar ni abrir configuraciones complicadas.

### Paso 1: Descargar y descomprimir
1. Crea una carpeta limpia en tu Escritorio o en Documentos llamada **`HC_Universal_v5`**.
2. Descarga **`HC_Universal_v5.0_Publico.zip`** desde la sección **Releases** de GitHub y guárdalo dentro de esa carpeta.
3. Haz **clic derecho** sobre el archivo `.zip` → **Extraer todo...** (en Windows) o **Extraer aquí** (en Linux / macOS).
4. Entra a la carpeta extraída (`HC_Universal_v5.0_release`). Verás los archivos listos para tu sistema operativo.

### Paso 2: Iniciar HC Universal v5.0 (elige SOLO tu sistema operativo)

#### Si usas WINDOWS (Windows 10 / 11 — sin contraseña de administrador)
1. Haz **doble clic** en **`HC_Universal_Windows.bat`**.
2. Si Windows muestra una pantalla azul (*Windows protegió su PC / SmartScreen*), haz clic en **"Más información"** y luego en **"Ejecutar de todas formas"**.
3. Verás una ventana negra trabajando del paso `[1/8]` al `[8/8]`. La primera vez tardará 1–3 minutos mientras instala automáticamente Python, dependencias, OCR local y Node.js portable **sin pedir permisos de administrador**.
4. Cuando termine, se abrirá automáticamente tu navegador en **`https://127.0.0.1:8443`**. *(No cierres la ventana negra mientras trabajas; ciérrala solo cuando termines tu turno.)*

#### Si usas LINUX (Ubuntu, Debian, Mint, Fedora, Arch — sin `sudo` / sin `root`)
* **Opción A (doble clic gráfico):** haz doble clic en **`Iniciar_HC_Universal_Linux.desktop`** (si tu escritorio pregunta *"¿Permitir lanzar?"*, haz clic en **Permitir y lanzar**).
* **Opción B (terminal en 2 comandos):** haz clic derecho dentro de la carpeta → **Abrir en una terminal**, y copia y pega esto:
  ```bash
  chmod +x HC_Universal_Linux.sh
  ./HC_Universal_Linux.sh
  ```
* La primera vez instalará todo en espacio de usuario (`hc_universal/.venv`, `.node_runtime`, `.tools/nss` sin pedir `sudo`) y abrirá automáticamente **`https://127.0.0.1:8443`**.

#### Si usas macOS (MacBook / iMac Apple Silicon M1–M4 o Intel — sin `sudo`)
1. Haz **clic derecho** (o `Control + clic`) sobre **`HC_Universal_Mac.command`** → selecciona **Abrir** → confirma **Abrir**.
   *(Si macOS bloquea el archivo por ser descargado de internet, abre Terminal en la carpeta y ejecuta una sola vez: `xattr -d com.apple.quarantine HC_Universal_Mac.command && chmod +x HC_Universal_Mac.command && ./HC_Universal_Mac.command`.)*
2. Espera a que complete los pasos `[1/8]` a `[8/8]`; tu navegador se abrirá automáticamente en **`https://127.0.0.1:8443`**.

### Paso 3: Activar el candado seguro verde HTTPS (solo se hace UNA vez)
1. La primera vez que el navegador abra `https://127.0.0.1:8443`, puede mostrar *"Tu conexión no es privada"*. Haz clic en **Configuración avanzada** → **Continuar a 127.0.0.1 (no seguro)** solo esta primera vez para entrar.
2. Ya dentro de HC Universal v5.0, baja hasta la barra inferior y haz clic en el botón verde **"Instalar / Verificar Certificado"**.
3. Reinicia tu navegador (en Brave escribe `brave://restart` en la barra de direcciones y pulsa Enter). Al volver a entrar verás el **candado seguro** (TLS 1.3 + ECDSA P-384 / SHA-384).
4. *(Si prefieres hacerlo con instalador aparte, descomprime **`certificados_tls_v5.0.zip`** y sigue su guía **`certificados_tls/README.md`**.)*

### Paso 4: Instalar la Extensión Puente v5.0 (para usar tu IA web abierta en 1 clic sin API Key)
1. **Para Brave, Chrome, Edge, Opera o Vivaldi:**
   - Descomprime **`extension_puente_v5.0.zip`** en una carpeta permanente (no la borres después).
   - Escribe `brave://extensions` (o `chrome://extensions` / `edge://extensions`) en la barra de direcciones y pulsa Enter.
   - Activa **Modo de desarrollador** (arriba a la derecha).
   - Si tenías una versión anterior de Puente HC Universal, pulsa **Quitar**.
   - Haz clic en **Cargar descomprimida** y elige la carpeta **`extension_puente`**.
2. **Para Firefox, Zen Browser o LibreWolf (con Contenedores):**
   - Descomprime **`extension_puente_firefox_v5.0.zip`**.
   - Escribe `about:debugging#/runtime/this-firefox` → **Cargar complemento temporal** → selecciona `extension_puente_firefox/manifest.json`.
3. Vuelve a `https://127.0.0.1:8443` y presiona **F5**. Abre tu IA (Gemini, ChatGPT, Claude, etc.) en otra pestaña del mismo navegador. ¡Todo listo!

### Paso 5: Usar HC Universal en tu turno UCI (resumen de 30 segundos)
1. **Paso 1 en pantalla:** elige tu clínica y el rango de camas (ej. `UCI 1-24`) → pulsa **Iniciar Ronda**.
2. **Paso 2 en pantalla:** selecciona una cama, arrastra la historia clínica / laboratorios / imágenes / balance (PDF, Word, Excel, fotos escaneadas o texto) y pulsa **Consolidar y Anonimizar**.
3. Revisa que el semáforo indique **0 fugas de privacidad** y pulsa **Generar Historia Clínica** (o Evolución Día / Evolución Noche). Obtendrás el documento médico limpio + los dos paneles laterales de seguridad clínica (Farmacovigilancia en rojo y Hallazgos Críticos / Swan-Ganz / VIS en verde) sin contaminar la nota.

---

## Solución Rápida de Problemas Comunes

| Problema | Solución inmediata |
| --- | --- |
| *"La conexión no es privada"* al abrir por primera vez | Pulsa *Avanzado → Continuar*, luego haz clic en **Instalar / Verificar Certificado** en la barra inferior y reinicia el navegador (`brave://restart`). |
| La extensión dice que hay una versión vieja | Ve a `brave://extensions` / `chrome://extensions`, pulsa **Quitar** en la versión anterior y carga la nueva carpeta `extension_puente` de `v5.0`. |
| Windows bloquea el archivo `.bat` | Clic derecho sobre `HC_Universal_Windows.bat` → *Propiedades* → marca **Desbloquear** → *Aceptar* (o en SmartScreen: *Más información → Ejecutar de todas formas*). |
| El equipo del hospital no tiene permisos de administrador / `sudo` | No hagas nada especial: `v5.0` descarga e instala Python, Node.js, `pypdfium2` y `certutil` automáticamente en tu carpeta de usuario sin pedir contraseñas. |
| Quiero verificar que el programa realmente es auténtico | Haz clic en **"Auditoría Cripto"** en el pie de `https://127.0.0.1:8443` (`/api/v1/security/integrity`) y confirma el Key ID PGP **`B34A238E1948A05E`** y **0% RSA**. |

---

## Paso a Paso para Verificar tus Descargas (Integridad SHA-256 / SHA-384 y Firma PGP)

Verificar las descargas garantiza matemáticamente que nadie modificó el programa en el camino y que fue publicado únicamente por su autor oficial.

### 1. Verificar los hashes SHA-256 y SHA-384 (integridad de cada archivo)

* **En Windows (PowerShell):** abre PowerShell dentro de la carpeta descomprimida y ejecuta:
  ```powershell
  # Verificar un archivo específico (ejemplo el lanzador de Windows):
  Get-FileHash .\HC_Universal_Windows.bat -Algorithm SHA256
  Get-FileHash .\HC_Universal_Windows.bat -Algorithm SHA384

  # Verificar TODOS los archivos de SHA256SUMS.txt automáticamente:
  Get-Content .\SHA256SUMS.txt | ForEach-Object {
    $parts = $_ -split '  ', 2
    $actual = (Get-FileHash -Path $parts[1] -Algorithm SHA256).Hash.ToLower()
    if ($actual -eq $parts[0].ToLower()) { Write-Host "[OK] $($parts[1])" } else { Write-Host "[ERROR] $($parts[1])" }
  }
  ```
* **En Linux (Terminal):** dentro de la carpeta descomprimida ejecuta:
  ```bash
  sha256sum -c SHA256SUMS.txt
  sha384sum -c SHA384SUMS.txt
  ```
* **En macOS (Terminal):** dentro de la carpeta descomprimida ejecuta:
  ```bash
  shasum -a 256 -c SHA256SUMS.txt
  shasum -a 384 -c SHA384SUMS.txt
  ```
Todos los archivos deben imprimir **`OK`**. Para verificar el archivo `.zip` completo antes de descomprimir, ejecuta `sha256sum HC_Universal_v5.0_Publico.zip` (o `Get-FileHash`) y compáralo con el hash publicado en GitHub Releases `v5.0`.

### 2. Verificar la firma criptográfica PGP oficial del autor (Ed25519 — 0% RSA)

* **En computador (Windows / Linux / macOS con GnuPG):**
  ```bash
  # 1. Importar la clave pública oficial del autor
  gpg --import hc_universal_pgp_public.asc

  # 2. Confirmar que la huella (fingerprint) coincide exactamente con:
  #    7D7AA49B F49E6772 640E6805 B34A238E 1948A05E
  gpg --fingerprint B34A238E1948A05E

  # 3. Verificar la firma del manifiesto (usa .sig o .asc según el archivo descargado del Release)
  gpg --verify SHA384SUMS.txt.sig SHA384SUMS.txt
  gpg --verify SHA256SUMS.txt.sig SHA256SUMS.txt
  ```
  El resultado debe decir **`Good signature from "Npublic57 <h.pout003@passmail.com>"`** con la huella exacta `7D7AA49BF49E6772640E6805B34A238E1948A05E`.
* **En iPhone / iPad (PGPony):** importa `hc_universal_pgp_public.asc` en PGPony; luego selecciona en Archivos tanto `SHA384SUMS.txt` como su firma `.sig`/`.asc` → **Compartir → PGPony** y confirma estado **Valid** con Key ID `B34A238E1948A05E`.

---

## Verificación de Integridad — SHA-256 y SHA-384 por Archivo

| Archivo | SHA-256 | SHA-384 (prefijo) |
| --- | --- | --- |
| `HC_Universal_Windows.bat` | `b104ac441985604d9ada6d6d36a4d19c6c0bbfa373a73deb80e4491bfa197987` | `3c9d3c1f4dd2869040aea8101d6db2dc...` |
| `HC_Universal_Linux.sh` | `078eef6cf54dfdb587bef0e6f395a6a7131a73574d60222e4c72e68fd308786a` | `3066b92dbc47b8ce9d08aff1a8ca257f...` |
| `HC_Universal_Mac.command` | `078eef6cf54dfdb587bef0e6f395a6a7131a73574d60222e4c72e68fd308786a` | `3066b92dbc47b8ce9d08aff1a8ca257f...` |
| `Iniciar_HC_Universal_Linux.desktop` | `c96c9e52e166b83eb42ca2dc25b04bbf2e1231f305d0eb3a5f6544145475c7c7` | `12155f957185a33775be77a842543710...` |
| `certificados_tls_v5.0.zip` | `c464613d4ae74072ca21d2440dc4632b826362562983a53b18850023a0ceee56` | `d763b306732b4a30a1bcb1fb0547f5ef...` |
| `extension_puente_v5.0.zip` | `e9afd7f938b47d33c74686ea08ce06203a86e78a20d1f347ecec5d4f0653e7b1` | `86e49518cece5d3e9376c417c5657ad7...` |
| `extension_puente_firefox_v5.0.zip` | `d7c76c1cf14a37bcabb70f759c825e116a9dff273dfd842cc72cea708d4efd2d` | `24eb3335b312bfe53801aa35330c9c89...` |
| `PROMPT_ASISTENTE_MEDICO_v5.0.md` | `0041c9a897baa076e8079d931a55369043916867843e517cfe816a9f310a2af8` | `71a13eff92ee49e9b9b1f35e9ffe21e3...` |
| `META_PROMPT_ACTUALIZAR_SKILL_v5.0.md` | `0d6ff6a1b4518b6675002bf26f6264054be73907395cfc3d117617e22c03475d` | `a4adeb8a173c6bedb70bc794c3aa29ce...` |
| `CHANGELOG.md` | `1bd1476b0b81aee0830ad74cf7ea2839bedd52c373ecbfd0b679fba54bbed3f0` | `f2a60bc7c0cb83bac1c4a48640a79a7f...` |
| `firmar_release_pgp.sh` | `9ca69626d4f4a4b37c262291bc58265569263c758d49ff109473030d372f3755` | `b4ec7725997dd7952fa9ac184e128a2c...` |
| `.gitignore` | `ba60412fb22e32b716cbb0d0608428cf5756fcde41ab49602461969a30048539` | `aec0ed2120dc2e72f3f480ef59047c60...` |
| `LICENSE` | `5c37cc1f930e1d4e26fff3398f8e01ec2e611f535ea68f0017205d647aa7e285` | `83add0e5b3294ba5c907f9f8a185b094...` |
| `hc_universal_pgp_public.asc` | `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4` | `34dd1411575c4e960fe89c69531da200...` |

> Los hashes de `README.md`, `GITHUB_PUBLICACION_v5.0.md`, `SHA256SUMS.txt`, `SHA384SUMS.txt` y de las carpetas comprimidas completas (`HC_Universal_v5.0_Publico.zip` y `HC_Universal_v5.0_Completa.zip`) se encuentran verificados en `SHA256SUMS.txt`, `SHA384SUMS.txt` y en las Release Notes oficiales de GitHub `v5.0`.

---

## Clave Pública PGP Oficial (Ed25519 / Cv25519 — 0% RSA)

- **Identidad:** `Npublic57 <h.pout003@passmail.com>`
- **Algoritmo:** `Ed25519 (EdDSA) / Cv25519 (0% RSA)`
- **Key ID:** `B34A238E1948A05E`
- **Fingerprint:** `7D7AA49BF49E6772640E6805B34A238E1948A05E`
- **SHA-256 de `hc_universal_pgp_public.asc`:** `8fe573e9318209edbbc735c411efafdd0bed9e64ad4af14aa16182b6fe3493f4`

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

## Licencia y Privacidad Clínica

Distribuido bajo licencia **MIT (2026)** — consulta `LICENSE`. **Nunca subas historias clínicas reales, PDFs de pacientes ni carpetas `hc_datos/` o `casos/` a GitHub** (protegido adicionalmente por `.gitignore`).
