# Despliegue y distribución

## Resumen

EFBY Request Lab se distribuye como aplicación nativa macOS empaquetada en **DMG**, publicada en **GitHub Releases**.

| Recurso | URL |
|---------|-----|
| Repositorio | https://github.com/efby/TMF_EFBY_REQUEST_LAB |
| Última release | https://github.com/efby/TMF_EFBY_REQUEST_LAB/releases/latest |
| CI | https://github.com/efby/TMF_EFBY_REQUEST_LAB/actions |

## Requisitos de build

- macOS 14+
- Xcode 15+ o Swift 6.3 toolchain
- Command Line Tools instaladas

## Build local (desarrollo)

```bash
cd /ruta/al/repo
swift build
swift test
swift build -c release --product EfbyRequestLabs
.open .build/release/EfbyRequestLabs
```

## Build DMG

Script: [`Tools/build_dmg.sh`](../Tools/build_dmg.sh)

```bash
# DMG sin firma (desarrollo / CI)
./Tools/build_dmg.sh

# DMG firmado
./Tools/build_dmg.sh --sign

# DMG firmado + notarizado (producción)
./Tools/build_dmg.sh --sign --notarize
```

### Artefactos generados

| Archivo | Ubicación |
|---------|-----------|
| App bundle | `Distribution/EFBY Request Lab.app` |
| DMG | `Distribution/EFBYRequestLab.dmg` |
| ZIP | `Distribution/EFBYRequestLab.zip` |

> `Distribution/` está en `.gitignore`; los binarios se publican solo vía GitHub Releases.

## Firma y notarización (producción)

Para que el DMG se abra en cualquier Mac **sin** “App dañada / no se puede verificar”, hace falta:

1. Firma con certificado **Developer ID Application**
2. Notarización con Apple (`notarytool`)
3. Stapling del ticket en la app y en el DMG

### Renovación G2 del 12/12/2026

**Local cerrado. GitHub Actions no actualizado ni verificado con G2.**

| Dato | Valor |
|------|-------|
| Organización / Team | EFBY SERVICIOS INFORMATICOS LIMITADA / `FYU5QTGXLB` |
| Tipo / emisor | Developer ID Application / Developer ID Certification Authority, `OU=G2` |
| Serie | `0ADB41540D8D3D7833B5844632738D57` |
| SHA1 de selección | `8C008E523E37C2E8A8F175FE61A7132BBC239451` |
| Vencimiento | 11/01/2028, 20:49:38 UTC (17:49:38 en Chile) |

El certificado se creó e instaló con la clave privada existente. Pasaron la cadena de confianza y una firma de ejecutable mínimo temporal con hardened runtime y timestamp seguro. Se conservaron los certificados anteriores de enero y febrero de 2027; no revocar ni eliminar certificados, claves o perfiles durante la transición. No se publicó ni distribuyó una nueva versión de Request Lab.

[`Tools/build_dmg.sh`](../Tools/build_dmg.sh) prefiere G2 por SHA1 si está instalado, `DEVELOPER_ID_APP` está vacío y el Team es `FYU5QTGXLB`. Un override no vacío tiene prioridad; cuando G2 no está disponible se conserva el fallback anterior. Este ajuste está en la copia local y no acredita un cambio en el runner remoto.

El workflow [`release.yml`](../.github/workflows/release.yml) de `efby/TMF_EFBY_REQUEST_LAB` importa `MACOS_CERTIFICATE_P12_BASE64`. La huella de su contenido actual no pudo determinarse a partir de los metadatos del secreto. El DMG publicado [v1.0.5](https://github.com/efby/TMF_EFBY_REQUEST_LAB/releases/tag/v1.0.5) usó históricamente el certificado de febrero (`57FA1180B78E72DD20C14B89FDA7AA42521F44AB`); eso no prueba el contenido actual del secreto.

Pendiente para cerrar la firma de CI:

1. Comprobar dentro del runner que la clave disponible corresponde al certificado G2, sin recuperar, exportar ni imprimir secretos. No exportar una clave/P12 para esta renovación; si el runner ya tiene la clave correspondiente, puede asociarse al certificado público.
2. Incorporar el certificado **público** G2 y su cadena y seleccionar su SHA1. Confirmar identidad con clave privada y verificar una firma con timestamp dentro del runner; descargar o importar un `.cer` no basta.
3. Solo si se solicita, realizar una ejecución controlada de CI sin release ni distribución. Cualquier envío nuevo a Apple para notarización requiere autorización específica.

En este cierre no se modificaron secretos ni workflows, ni se ejecutaron builds de la app, CI, notarización, commit o push.

Evidencia local del cierre: [expediente](/Users/raulrodriguez/.codex/.chatgpt-projects/g-p-6ad009082e208191bb6bffb5a1151a5f/audits/efby-developer-id-2026-12-12/evidencia.json) y [verificación de firma](/Users/raulrodriguez/.codex/.chatgpt-projects/g-p-6ad009082e208191bb6bffb5a1151a5f/audits/efby-developer-id-2026-12-12/verification-g2.json). Estos enlaces apuntan al equipo donde se realizó la revisión.

### Local

```bash
# Una vez: guardar credenciales de notarización en el llavero
xcrun notarytool store-credentials efby-requestlabs-notary \
  --apple-id "tu@email.com" \
  --team-id FYU5QTGXLB \
  --password "app-specific-password"

./Tools/build_dmg.sh --sign --notarize
```

### GitHub Actions (Release)

El workflow `.github/workflows/release.yml` firma y notariza automáticamente si existen estos **secrets** del repositorio:

| Secret | Descripción |
|--------|-------------|
| `MACOS_CERTIFICATE_P12_BASE64` | Certificado Developer ID Application exportado como `.p12`, en Base64 |
| `MACOS_CERTIFICATE_PASSWORD` | Contraseña del `.p12` |
| `APPLE_ID` | Apple ID del equipo |
| `APPLE_APP_SPECIFIC_PASSWORD` | Contraseña de app (appleid.apple.com → Seguridad) |
| `APPLE_TEAM_ID` | Team ID (ej. `FYU5QTGXLB`) |

Referencia de aprovisionamiento general: codificar un `.p12` previamente aprovisionado en Base64. Este procedimiento se conserva como referencia y **no se ejecutó ni aplica a la renovación G2 anterior**, que no autoriza exportar claves ni sustituir secretos. Primero debe verificarse si el runner ya dispone de la clave correspondiente al G2.

```bash
base64 -i DeveloperID.p12 | pbcopy
```

Si faltan secrets, el release publica un DMG **sin firma** (solo para pruebas).

## GitHub Releases

### Automático (CI)

Workflow `.github/workflows/release.yml`:

1. Trigger: push de tag `v*` (ej. `v1.0.0`)
2. Build release: `swift build -c release --product EfbyRequestLabs`
3. Ejecutar `Tools/build_dmg.sh`
4. Publicar `EFBYRequestLab.dmg` como asset de la release

### Manual

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Instalación para el usuario final

1. Ir a [Releases](https://github.com/efby/TMF_EFBY_REQUEST_LAB/releases/latest).
2. Descargar `EFBYRequestLab.dmg`.
3. Abrir DMG y arrastrar **EFBY Request Lab** a Applications.
4. Primera ejecución: si macOS muestra advertencia, ir a Ajustes → Privacidad y seguridad → Abrir igualmente (solo builds no notarizados).

## App iPad (opcional)

Ver [`Apps/EfbyPostmanPad/README.md`](../../Apps/EfbyPostmanPad/README.md) y [`scripts/README-IPAD-DEPLOY.md`](../../scripts/README-IPAD-DEPLOY.md).

## Datos de la aplicación

| Dato | Ubicación |
|------|-----------|
| Workspace local | `~/Library/Application Support/EFBYPostman/workspace.json` |
| Colecciones Git | `{repo-clonado}/collections/*.json` |

## Credenciales

La aplicación **no requiere login**. Es herramienta de escritorio offline. Las credenciales Git las gestiona el sistema (SSH keys, credential helper).

## Variables de entorno

No se requieren variables de entorno para ejecutar la app. El build DMG usa rutas relativas al repositorio.

## Monitorización post-despliegue

- Issues en GitHub para reportes de usuarios.
- `swift test` en CI como regresión automática.
