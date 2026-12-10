# HC Universal v1.0 — Lanzadores Portables HTTPS (Windows / macOS / Linux)

Paquete oficial **v1.0** *(anteriormente v16.0)* de **HC Universal**: versión **100% offline** y local sobre **HTTPS (`https://127.0.0.1:8443`)** para consolidación de historias clínicas de UCI/hospitalización, extracción universal de documentos/imágenes y anonimización estricta bajo **Habeas Data (Ley 1581 de 2012, Ley 23 de 1981, Resolución 1995 de 1999 y HIPAA Safe Harbor)** lista para copiar o exportar a Markdown.

## Evolución oficial de versiones
- **v0.0 – v0.15:** Evolución completa desde el concepto inicial hasta el motor multi-cama con validaciones clínica/cama/paciente, OCR local, extractores Office/OpenOffice/Mac, balance hídrico automático y exportaciones parciales.
- **v1.0 (actual — antes v16.0):** Motor base **100% offline** autocontenido + extractor universal (PDF/OCR, Office, OpenOffice, Apple iWork `.iwa`/RTF/WebArchive, Imágenes HEIC/PNG/JPG/TIFF) + 7 categorías clínicas + balance hídrico automático + semáforo Habeas Data + **servidor local HTTPS (`https://127.0.0.1:8443`)** con verificación total de dependencias y limpieza segura de puertos (`8443`/`8000`) en Windows, macOS y Linux.

## Archivos incluidos
- `HC_Universal_Windows.bat` — Ejecutable doble clic para **Windows** (verifica Python 3.10+ / `.venv` / dependencias + HTTPS, limpia puertos `8443`/`8000` y abre `https://127.0.0.1:8443`).
- `HC_Universal_Mac.command` — Ejecutable doble clic para **macOS** (verifica `.venv`, dependencias, OCR local y HTTPS, limpia puertos y abre `https://127.0.0.1:8443`).
- `HC_Universal_Linux.sh` — Ejecutable para **Linux** (verifica `.venv`, dependencias, OCR local y HTTPS, limpia puertos y abre `https://127.0.0.1:8443`).
- `CHANGELOG_v1.0.md` — Registro completo desde `v0.0` hasta `v1.0`.
- `hc_universal_pgp_public.asc` — Clave pública PGP en archivo independiente.
- `SHA256SUMS.txt` — Hashes criptográficos SHA-256 de todos los archivos del paquete.
- `LICENSE` — Licencia MIT.

## Cómo iniciar en cada sistema operativo
1. Descomprime el archivo `.zip` en una carpeta local (evita carpetas sincronizadas en la nube para datos locales de pacientes).
2. Ejecuta **únicamente** el lanzador de tu sistema operativo:
   - **Windows:** doble clic en `HC_Universal_Windows.bat`.
   - **macOS:** clic derecho → *Abrir* sobre `HC_Universal_Mac.command` (o `chmod +x HC_Universal_Mac.command && ./HC_Universal_Mac.command`).
   - **Linux:** `chmod +x HC_Universal_Linux.sh && ./HC_Universal_Linux.sh`.
3. El lanzador verificará Python 3.10+, `.venv`, `pip` y todas las dependencias, limpiará los puertos `8443` y `8000` (sin cerrar tu navegador), generará tu certificado TLS local en `hc_universal/certs/` y abrirá automáticamente **`https://127.0.0.1:8443`** al confirmar `/health` `200 OK`.
   - **Primera visita HTTPS local:** al ser un certificado autofirmado generado localmente en tu propio equipo, tu navegador mostrará el aviso estándar de certificado local; haz clic una vez en **Avanzado → Continuar a 127.0.0.1** (o *Aceptar el riesgo y continuar*).
   - Puedes verificar estado, HTTPS y motor OCR en **`https://127.0.0.1:8443/health`**.

## Filosofía 100% Offline (v1.0)
- Esta edición **v1.0** no integra llamadas a APIs externas: todo ocurre exclusivamente en tu equipo local y exporta archivos Markdown 100% anónimos (`HC_ANON_<TAG>.md`) con prompts listos para pegar donde prefieras.

## Verificación de integridad (SHA-256)
- `HC_Universal_Windows.bat`: `14e01d9361e6437d443c138274934c390aed01e5cd49e16d41c997bcdde1adf8`
- `HC_Universal_Mac.command`: `f468d8441ee3a04f8f66236ce4b6f9c4e8a5149c283aa36e242c1f05b0801b69`
- `HC_Universal_Linux.sh`: `f468d8441ee3a04f8f66236ce4b6f9c4e8a5149c283aa36e242c1f05b0801b69`

## Clave Pública PGP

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
