# Haptos Mirror — Descargas oficiales (Windows y Linux)

**Haptos Mirror** te permite **duplicar y controlar tu iPhone o Android desde tu PC con Windows o Linux**, sin instalar apps en el teléfono y sin cables (iPhone por AirPlay + Bluetooth; Android por Bluetooth o transmisión de pantalla).

> Este repositorio contiene **solo los instaladores y las notas de versión**. El código fuente de Haptos Mirror no se publica aquí.

## Descarga

Última versión Linux: **v1.1.2** (x86_64). Última versión Windows publicada: **v1.1.0** (Windows 10/11 de 64 bits).

### Linux (v1.1.2)

| Archivo | Descripción |
|---|---|
| [haptos-mirror_1.1.2_amd64.deb](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.2/haptos-mirror_1.1.2_amd64.deb) | Paquete Debian/Ubuntu (recomendado) |
| [Haptos-Mirror-1.1.2-amd64.AppImage](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.2/Haptos-Mirror-1.1.2-amd64.AppImage) | AppImage portable (chmod +x y ejecutar) |
| [haptos-airplay-1.1.2-source.tar.gz](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.2/haptos-airplay-1.1.2-source.tar.gz) | Código fuente correspondiente del receptor AirPlay (GPL-3.0) |
| [SHA256SUMS-linux-1.1.2.txt](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.2/SHA256SUMS-linux-1.1.2.txt) | Sumas SHA-256 para verificar la descarga |

### Windows (v1.1.0)

| Archivo | Descripción |
|---|---|
| [Haptos-Mirror-Setup-1.1.0.exe](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.0/Haptos-Mirror-Setup-1.1.0.exe) | Instalador recomendado (asistente paso a paso) |
| [Haptos-Mirror-1.1.0-win64.zip](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.0/Haptos-Mirror-1.1.0-win64.zip) | Versión portable (descomprimir y ejecutar) |
| [SHA256SUMS.txt](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.0/SHA256SUMS.txt) | Sumas SHA-256 para verificar la descarga |

También puedes descargar desde la web oficial: **https://haptos.app/descargar/**.

### Verificar la descarga en Linux

```bash
sha256sum -c SHA256SUMS-linux-1.1.2.txt
```

### Verificar la descarga (recomendado)

PowerShell:
```powershell
Get-FileHash .\Haptos-Mirror-Setup-1.1.0.exe -Algorithm SHA256
# Debe coincidir con SHA256SUMS.txt
```

SHA-256 de esta versión:
```
0614183204ba06a65fd8b1e0a02fc677d7133adb1d44eb869feabbc1054cf639  Haptos-Mirror-Setup-1.1.0.exe
28701e940415ad6144b67538780cfbcbd4723b61e92d18b9cde704c0c5866d7e  Haptos-Mirror-1.1.0-win64.zip
```

## Requisitos

- Windows 10 u 11 (64 bits) o Linux x86_64 con BlueZ, NetworkManager y WebKitGTK 4.1 (Ubuntu 24.04 o similar). En Linux el paquete `.deb` declara las dependencias; el AppImage requiere tener instaladas `bluez`, `libwebkit2gtk-4.1-0`, `libplist-2.0-4` y `adb` o `android-tools-adb`.
- WebView2 Runtime (el instalador lo incluye/comprueba automáticamente).
- Bluetooth en la PC para controlar el teléfono (teclado/ratón HID por BLE).
- iPhone: AirPlay (el iPhone y la PC en la misma red Wi‑Fi para el espejo) y Bluetooth para el control.
- Android: Bluetooth para el control; la transmisión de pantalla (Emitir / Smart View → **Haptos**) funciona por Wi‑Fi.

## Instalación en Linux (v1.1.2)

Con el `.deb` (recomendado):
```bash
sudo apt install ./haptos-mirror_1.1.2_amd64.deb
```
Abre **Haptos Mirror** desde el menú de aplicaciones o ejecuta `haptos-desktop` / `haptos-mirror`.

Con el AppImage:
```bash
chmod +x Haptos-Mirror-1.1.2-amd64.AppImage
./Haptos-Mirror-1.1.2-amd64.AppImage
```
El paquete incluye el receptor AirPlay, el sink de Miracast para Linux, `adb` y la interfaz con la API de producción. El control del iPhone/Android es por Bluetooth LE (BlueZ) y el espejo por AirPlay/Miracast según el teléfono.

## Instalación en Windows (v1.1.0)

1. Descarga `Haptos-Mirror-Setup-1.1.0.exe` y ejecútalo.
2. Si Windows SmartScreen muestra un aviso (el instalador aún no está firmado con certificado de pago), pulsa **«Más información» → «Ejecutar de todas formas»**.
3. Sigue el asistente (siguiente → instalar → finalizar). Se instala en `%LOCALAPPDATA%\Programs\HaptosMirror`.
4. Abre **Haptos Mirror** desde el menú Inicio o el acceso directo del escritorio.

## Primeros pasos

### Cuenta

Al abrir la app puedes **crear cuenta**, **iniciar sesión** o **probar sin cuenta (invitado)**:

- **Free (invitado o con cuenta):** espejo hasta 720p y 30 FPS, 2 teléfonos (1 por plataforma: iPhone + Android), 15 minutos de control al día, con patrocinador y marca de agua al grabar.
- **Cuenta registrada:** guarda tu plan, tus PCs y tus teléfonos. Al registrarte recibirás un correo de verificación; confírmalo para activar tu cuenta.
- **Lite (US$ 1/mes + impuestos):** 1080p a 60 FPS, 2 teléfonos, control ilimitado, sin anuncios ni marca de agua. **No incluye CLI ni MCP.**
- **Pro (US$ 5/mes + impuestos):** todo lo de Lite y **automatización CLI y MCP** para agentes de IA.

Puedes gestionar tu plan, suscripción, facturas, PCs y seguridad en **https://haptos.app/cuenta**. En la app, el botón **«Cuenta»** de la cabecera muestra tu plan y lleva a tu perfil web. ¿Olvidaste tu contraseña? Usa el enlace **«¿Olvidaste tu contraseña?»** en la pantalla de inicio de sesión.

### Conectar un iPhone

1. En la PC, abre Haptos Mirror y entra (o modo invitado).
2. En el iPhone, abre **Ajustes → Bluetooth** y toca el nombre de esta PC para emparejar. Acepta el código en ambos equipos.
3. Para ver la pantalla, abre **Centro de Control → Duplicar pantalla** en el iPhone y elige **Haptos**.
4. El espejo se abre en una ventana nativa sin bordes, con una barra flotante para mover/minimizar/cerrar. Con Bluetooth puedes mover el puntero, hacer clic, escribir y usar la rueda del ratón.
5. Para clics exactos por ubicación, desactiva **Ajustes → Accesibilidad → AssistiveTouch** (el «punto gris») si lo tienes activado.

### Conectar un Android

1. En la PC, abre Haptos Mirror.
2. En el Android, ve a **Ajustes → Bluetooth**, elige vincular un dispositivo nuevo y toca el nombre de esta PC; acepta el código en los dos equipos.
3. Para la pantalla, abre **Ajustes rápidos → Emitir / Transmitir pantalla / Smart View** y elige **Haptos**. Solo aparece mientras el Android está enlazado por Bluetooth a la PC.
4. El espejo se abre en ventana nativa sin bordes, igual que en iPhone.

## Automatización: CLI y MCP (solo plan Pro)

El instalador incluye `haptos-mirror-cli.exe` (Windows) o `haptos-mirror-cli` (Linux). **Requiere el plan Pro**: en Free y Lite los comandos `status`, `devices`, `screenshot` y `mcp` responden `plan_required` (código de salida 4). Con Haptos Mirror abierto y una licencia Pro activa:

```bash
haptos-mirror-cli status --json
haptos-mirror-cli devices --json
haptos-mirror-cli screenshot --out captura.png --max 1280 --json
haptos-mirror-cli mcp --allow=screen
```

El último comando inicia un servidor **MCP por stdio** (solo lectura) con las herramientas `haptos_status`, `haptos_devices` y `haptos_screenshot` (esta requiere `--allow=screen`). Configuración de ejemplo para Claude, Cursor o Codex:

```json
{
  "mcpServers": {
    "haptos": {
      "command": "haptos-mirror-cli",
      "args": ["mcp", "--allow=screen"]
    }
  }
}
```

Más detalles en **https://haptos.app/cuenta** (sección Automatización · CLI y MCP).

## Solución de problemas

- **El iPhone no aparece en «Duplicar pantalla»:** confirma que el iPhone y la PC están en la misma red Wi‑Fi y que Haptos Mirror está abierto.
- **No puedo controlar el teléfono:** vuelve a emparejar por Bluetooth desde el teléfono y comprueba que Haptos aparece como dispositivo emparejado en Windows.
- **El correo de verificación no llega:** revisa spam; desde la app puedes pulsar **Reenviar** en el aviso «Confirma tu correo».
- **Antivirus/SmartScreen muestra aviso:** es normal si el instalador no está firmado; verifica el SHA-256 antes de ejecutar.
- **Soporte:** escríbenos por **WhatsApp al +51 941 614 055** (https://wa.me/51941614055) o a **soporte@haptos.app** indicando versión de Windows, modelo de teléfono y qué paso falla.

## Notas de la versión 1.1.2 (Linux)

- App Linux con planes **Free / Lite / Pro**: CLI y MCP habilitados únicamente con licencia Pro.
- Comandos `status`, `devices`, `screenshot` y `mcp` bloqueados en Free/Lite con `plan_required`.
- Licencia firmada con `tier: lite|pro` y `limits.cli_mcp`; el Hub aplica los límites del plan.
- Modal de planes con desplazamiento en ventanas pequeñas; interfaz compilada con la API de producción.
- Incluye receptor AirPlay y sink de Miracast para Linux; `.deb` con dependencias y AppImage portable.
- Endurecimiento del Hub local (Host/Origin/Sec-Fetch-Site/Referer) y cabeceras de seguridad.

## Notas de la versión 1.1.0 (Windows)

- Versión inicial pública para Windows.
- Espejo y control de iPhone (AirPlay + Bluetooth HID) y Android (Bluetooth HID + transmisión de pantalla).
- Ventana de espejo nativa sin bordes, con bordes dinámicos según el dispositivo y barra flotante para mover/minimizar/cerrar (iPhone y Android).
- Etapas 0 del CLI y del servidor MCP de solo lectura incluidos en el instalador.
- Cuenta: registro, inicio de sesión, invitado, verificación de correo, recuperación de contraseña y acceso al perfil web desde la app.
- Correos transaccionales con plantillas HTML (verificación, bienvenida, recuperación, seguridad, Pro, pago fallido, cuenta eliminada).
- Corrección de pantallas con franjas laterales/negras en el espejo.

## Aviso legal

Haptos Mirror es software propietario. Este repositorio distribuye únicamente los binarios oficiales y las notas de versión. Incluye componentes de código abierto bajo sus respectivas licencias; para consultas sobre el código fuente correspondiente de dichos componentes escríbenos por WhatsApp (+51 941 614 055) o a **soporte@haptos.app**.

© Haptos. Todos los derechos reservados.
