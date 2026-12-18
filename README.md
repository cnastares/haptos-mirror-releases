# Haptos Mirror — Descargas oficiales (Windows)

**Haptos Mirror** te permite **duplicar y controlar tu iPhone o Android desde tu PC con Windows**, sin instalar apps en el teléfono y sin cables (iPhone por AirPlay + Bluetooth; Android por Bluetooth o transmisión de pantalla).

> Este repositorio contiene **solo los instaladores y las notas de versión**. El código fuente de Haptos Mirror no se publica aquí.

## Descarga

Última versión: **v1.1.7** (Windows 10/11 de 64 bits).

| Archivo | Descripción |
|---|---|
| [Haptos-Mirror-Setup-1.1.7.exe](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.7/Haptos-Mirror-Setup-1.1.7.exe) | Instalador recomendado (asistente paso a paso) |
| [Haptos-Mirror-1.1.7-win64.zip](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.7/Haptos-Mirror-1.1.7-win64.zip) | Versión portable (descomprimir y ejecutar) |
| [SHA256SUMS.txt](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.7/SHA256SUMS.txt) | Sumas SHA-256 para verificar la descarga |
| [latest.json](https://github.com/cnastares/haptos-mirror-releases/releases/download/v1.1.7/latest.json) | Manifiesto firmado de actualización automática |

También puedes descargar desde la web oficial: **https://haptos.app/#descargar**.

**Linux:** la beta para Linux (`.deb` / AppImage) queda para una próxima entrega tras pulir los conflictos de Wi-Fi; por ahora las descargas públicas son solo para Windows.

### Verificar la descarga (recomendado)

PowerShell:
```powershell
Get-FileHash .\Haptos-Mirror-Setup-1.1.7.exe -Algorithm SHA256
# Debe coincidir con SHA256SUMS.txt
```

SHA-256 de esta versión:
```
04599d8309f9d274159b83071730d796cc01b139819a29ac89cb906592777088  Haptos-Mirror-Setup-1.1.7.exe
0b8531d54babbef77d4417832460630096a2ba9a6dd525ec00a4f8803decebf1  Haptos-Mirror-1.1.7-win64.zip
```

## Requisitos

- Windows 10 u 11 (64 bits).
- WebView2 Runtime (el instalador lo incluye/comprueba automáticamente).
- Bluetooth en la PC para controlar el teléfono (teclado/ratón HID por BLE).
- iPhone: AirPlay (el iPhone y la PC en la misma red Wi‑Fi para el espejo) y Bluetooth para el control.
- Android: Bluetooth para el control; la transmisión de pantalla (Emitir / Smart View → **Haptos**) funciona por Wi‑Fi.

## Instalación

1. Descarga `Haptos-Mirror-Setup-1.1.7.exe` y ejecútalo.
2. Si Windows SmartScreen muestra un aviso (el instalador aún no está firmado con certificado de pago), pulsa **«Más información» → «Ejecutar de todas formas»**.
3. Sigue el asistente (siguiente → instalar → finalizar). Se instala en `%LOCALAPPDATA%\Programs\HaptosMirror`.
4. Abre **Haptos Mirror** desde el menú Inicio o el acceso directo del escritorio.

## Primeros pasos

### Cuenta

Haptos Mirror requiere **iniciar sesión o crear una cuenta** (ya no existe el modo invitado):

- **Free:** espejo hasta 720p y 30 FPS, 2 teléfonos (1 por plataforma: iPhone + Android), 15 minutos de control al día, con patrocinador y marca de agua al grabar.
- **Lite (US$ 1/mes + impuestos):** 1080p a 60 FPS, 2 teléfonos, control ilimitado, sin anuncios ni marca de agua. **No incluye CLI ni MCP.**
- **Pro (US$ 5/mes + impuestos):** todo lo de Lite y **automatización CLI y MCP** para agentes de IA.

Al registrarte recibirás un correo de verificación; confírmalo para activar tu cuenta. Puedes gestionar tu plan, suscripción, facturas, PCs, descargas y seguridad en **https://haptos.app/cuenta**. En la app, el botón **«Cuenta»** de la cabecera muestra tu plan y lleva a tu perfil web. ¿Olvidaste tu contraseña? Usa **«¿Olvidaste tu contraseña?»** en la pantalla de inicio de sesión.

### Conectar un iPhone

1. En la PC, abre Haptos Mirror e inicia sesión.
2. En el iPhone, abre **Ajustes → Bluetooth** y toca el nombre de esta PC para emparejar. Acepta el código en ambos equipos.
3. Para ver la pantalla, abre **Centro de Control → Duplicar pantalla** en el iPhone y elige **Haptos**.
4. El espejo se abre en una ventana nativa sin bordes, con una barra flotante para mover/minimizar/cerrar. Con Bluetooth puedes mover el puntero, hacer clic, escribir y usar la rueda del ratón.
5. Para clics exactos por ubicación, desactiva **Ajustes → Accesibilidad → AssistiveTouch** (el «punto gris») si lo tienes activado.

### Conectar un Android

1. En la PC, abre Haptos Mirror e inicia sesión.
2. En el Android, ve a **Ajustes → Bluetooth**, elige vincular un dispositivo nuevo y toca el nombre de esta PC; acepta el código en los dos equipos.
3. Para la pantalla, abre **Ajustes rápidos → Emitir / Transmitir pantalla / Smart View** y elige **Haptos**. Solo aparece mientras el Android está enlazado por Bluetooth a la PC.
4. El espejo se abre en ventana nativa sin bordes, igual que en iPhone.

## Automatización: CLI y MCP (solo plan Pro)

El instalador incluye `haptos-mirror-cli.exe` en la carpeta de instalación. **Requiere el plan Pro**: en Free y Lite los comandos `status`, `devices`, `screenshot` y `mcp` responden `plan_required` (código de salida 4). Con Haptos Mirror abierto y una licencia Pro activa:

```powershell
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

Más detalles en **https://haptos.app/cuenta** (sección Automatización · CLI y MCP, visible solo con plan Pro).

## Solución de problemas

- **El iPhone no aparece en «Duplicar pantalla»:** confirma que el iPhone y la PC están en la misma red Wi‑Fi y que Haptos Mirror está abierto.
- **No puedo controlar el teléfono:** vuelve a emparejar por Bluetooth desde el teléfono y comprueba que Haptos aparece como dispositivo emparejado en Windows.
- **El correo de verificación no llega:** revisa spam; desde la app puedes pulsar **Reenviar** en el aviso «Confirma tu correo».
- **Antivirus/SmartScreen muestra aviso:** es normal si el instalador no está firmado; verifica el SHA-256 antes de ejecutar.
- **Soporte:** escríbenos por **WhatsApp al +51 941 614 055** (https://wa.me/51941614055) o a **soporte@haptos.app** indicando versión de Windows, modelo de teléfono y qué paso falla.

## Notas de la versión 1.1.7

- Auto-actualización corregida: el instalador silencioso ya no se cierra a sí mismo (se quitó `/T` de `taskkill` en `Haptos-Mirror.iss`), completa la actualización y reabre Haptos.
- Instancia única: al abrir Haptos por segunda vez se trae al frente la ventana existente.
- Sin consola fugaz al iniciar y menor consumo en segundo plano (caché de detección del dongle BLE).
- Actualización automática con manifiesto firmado y aviso al usuario.
- Planes Free / Lite / Pro con CLI y MCP solo en Pro; modo invitado eliminado.
- Tolerancia configurable de pagos fallidos antes de volver a Free.
- Seguridad: límite de intentos de login por IP y de cambios de PC, llave de licencia de producción, Haptos Drop/Cast con código aleatorio y bloqueo por intentos, emparejamiento endurecido, Hub local protegido contra DNS rebinding/CSRF.

## Aviso legal

Haptos Mirror es software propietario. Este repositorio distribuye únicamente los binarios oficiales y las notas de versión. Incluye componentes de código abierto bajo sus respectivas licencias; para consultas sobre el código fuente correspondiente de dichos componentes escríbenos por WhatsApp (+51 941 614 055) o a **soporte@haptos.app**.

© Haptos. Todos los derechos reservados.
