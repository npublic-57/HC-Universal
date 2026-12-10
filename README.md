# HC Universal v2.0 — Lanzadores Portables HTTPS (Windows / macOS / Linux)

Paquete oficial **v2.0** de **HC Universal**: aplicación web local segura sobre **HTTPS (`https://127.0.0.1:8443`)** para consolidación de historias clínicas de UCI/hospitalización, extracción inteligente PDF, anonimización forense certificada (**Ley 1581 de 2012, Ley 23 de 1981, Res. 1995 de 1999 y HIPAA Safe Harbor**) y **Motor IA Multi-Proveedor opcional** (con candado Habeas Data HTTP 422 pre-envío y salida limpia `.txt`).

## Evolución oficial de versiones
- **v0.0 – v0.15:** Evolución completa desde el concepto inicial hasta el motor multi-cama con validaciones clínica/cama/paciente, OCR local, extractores Office/OpenOffice/Mac, balance hídrico automático y exportaciones parciales.
- **v1.0**: Motor base 100% offline autocontenido + extractor universal + 7 categorías + semáforo Habeas Data + arranque HTTPS blindado.
- **v1.1**: Motor IA Multi-Proveedor (AUTO/MANUAL, Solo RAM o Bóveda Cifrada `ai_keys.enc`, candado HTTP 422), perfiles Evolución Día/Noche y guardado de `historia_final_ia.txt`.
- **v1.2**: Blindaje forense HIS (*Salud Electrónica* y *Grupo Salud Inversiones*), protección clínica (`Penicilina 2.400.000 UI`, `Cl 104`, `TP/INR`, `Estado civil`) y regex Trie.
- **v2.0:** Servidor local **HTTPS (`https://127.0.0.1:8443`)**, limpieza segura de puertos (`8443`/`8000`), verificación integral de `.venv`/dependencias en Windows/macOS/Linux, apertura sincronizada tras `/health 200 OK` (con bypass de proxies) y separación inteligente PDF (`pdftotext -layout` ≤20 págs vs secuencial >20 págs).

## Archivos incluidos
- `HC_Universal_Windows.bat` — Ejecutable doble clic para **Windows** (verifica Python 3.10+ / `.venv` / dependencias + HTTPS, limpia puertos `8443`/`8000` y abre `https://127.0.0.1:8443`).
- `HC_Universal_Mac.command` — Ejecutable doble clic para **macOS** (verifica `.venv`, dependencias, OCR local y HTTPS, limpia puertos y abre `https://127.0.0.1:8443`).
- `HC_Universal_Linux.sh` — Ejecutable para **Linux** (verifica `.venv`, dependencias, OCR local y HTTPS, limpia puertos y abre `https://127.0.0.1:8443`).
- `CHANGELOG_v2.0.md` — Registro completo desde `v0.0` hasta `v2.0`.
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

## Uso del Motor IA (opcional)
- **100% Offline por defecto:** si no configuras ninguna API Key o no hay internet, toda la consolidación, anonimización, auditoría y exportación `.md` funciona sin conexión.
- **PC público / turno UCI:** usa almacenamiento **Solo en RAM** (las llaves se borran al cerrar o pulsar *Bloquear / Limpiar RAM*).
- **PC propio:** usa **Cifrado Local (`ai_keys.enc`)** con contraseña maestra (`PBKDF2-HMAC-SHA256`, 200.000 iteraciones).

## Verificación de integridad (SHA-256)
- `HC_Universal_Windows.bat`: `1e035c285e983f70f8eece9ab4bd9af0e0d1c1829a236199f70ba4dd49b4bc6a`
- `HC_Universal_Mac.command`: `d3b3b28980184565de29e9def46151aca05e29ea3e9e3dd38dc0ddf14a1b8ac7`
- `HC_Universal_Linux.sh`: `d3b3b28980184565de29e9def46151aca05e29ea3e9e3dd38dc0ddf14a1b8ac7`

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
