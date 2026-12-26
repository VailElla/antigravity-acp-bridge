<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <strong>Español</strong> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <a href="./README.de.md">Deutsch</a> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

Un adaptador local entre un cliente compatible con OpenAI Responses y una instalación existente de ACP de Google Antigravity. Es un proyecto independiente, no un producto oficial de Google ni de OpenAI. Usted proporciona el ejecutable upstream, su propio inicio de sesión autorizado y un token de puente generado localmente; este repositorio no contiene ningún ejecutable, credenciales de cuenta, suscripción ni configuración privada.

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

El puente soporta solicitudes de Respuestas tanto en streaming como no en streaming, una lista de modelos, llamadas a herramientas del lado del cliente, deduplicación de imágenes y compactación de contexto. Cuando se supera el presupuesto de texto de ACP, prioriza la primera tarea, el mensaje de usuario más reciente y el historial reciente, y marca el contenido omitido. Rechaza un mensaje de usuario más reciente de tamaño excesivo en lugar de descartarlo silenciosamente. También reconoce una interrupción específica de ACP y puede intentar de nuevo una vez dentro del plazo existente. Para solicitudes en streaming lentas emite eventos `response.in_progress` para mantener conectados a los clientes compatibles; estos eventos no garantizan el progreso en la red upstream.

## Límites de seguridad

- El servidor HTTP solo acepta direcciones loopback y requiere un token Bearer para los endpoints del modelo. Otros procesos con ese token pueden usarlo.
- Una pin SHA-512 esperada vincula la ejecutable `agy` configurada. Un hash solo prueba la identidad frente al digest proporcionado; verifique la ejecutable y el digest utilizando una fuente confiable **antes** de la configuración.
- El runtime ACP está aislado; las herramientas ACP nativas están deshabilitadas, las solicitudes de permisos se cancelan y las actualizaciones de llamadas de herramientas nativas abortan la solicitud. Las herramientas del lado del cliente aún pueden ejecutarse bajo los permisos propios del cliente.
- Las cuentas, los límites de tasa, la disponibilidad, el acceso regional y el uso aceptable son determinados por el proveedor upstream. Este proyecto no puede garantizarlos.

Consulte [notas de seguridad](docs/security.md) y la opcional [diseño de SSH y red](docs/ssh-and-network.md) antes de habilitar el acceso remoto.

## Inicio rápido

Requisitos: Python 3.9 o posterior, un ejecutable Antigravity ACP funcional y una inicio de sesión nativo autorizado. Los IDs de modelo solo están disponibles si los ofrece tu cuenta upstream. No se requieren paquetes de Python para el puente.

1. Verifique el binario upstream y obtenga su SHA-512 esperado de una fuente confiable. Luego cree un **nuevo** directorio privado (las rutas existentes nunca se sobrescriben):

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

En Windows, ejecute el comando equivalente en PowerShell utilizando `py -3` y la ruta a `agy.exe`. Para elegir una nueva ubicación, añada `--root /path/to/new-dir`. El script imprime la ruta de configuración, pero nunca imprime el token generado.

2. Validar y iniciar el puente con esa ruta:

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

Rutas de cita que contienen espacios. La URL predeterminada es `http://127.0.0.1:18045`;    `GET /health` no está autenticado, mientras que `/v1/models` y `/v1/responses`    requieren el token de `auth_token.txt`. Mantén el directorio de configuración privado.

3. Conecte un cliente de Responses utilizando `http://127.0.0.1:18045/v1` y el token Bearer. Un ejemplo aislado de Codex se encuentra en [docs/codex.md](docs/codex.md). El ayudante opcional CC Switch puede modificar los datos del proveedor local; revise y haga copia de seguridad de su configuración antes de utilizar sus comandos de activación.

## Pruebas

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

Las pruebas utilizan un ejecutable ACP simulado y un servidor HTTP de loopback; no requieren inicio de sesión upstream. Windows utiliza `py -3 -B -m unittest ...`. El guardián de enrutador opcional tiene un conjunto de pruebas separado e independiente, descrito en su directorio.

## Limitaciones

El adaptador es una implementación de subconjunto, no la API Responses completa. La disponibilidad de modelos y el comportamiento de ACP pueden cambiar. El historial de imágenes se descarta duplicaciones dentro de un presupuesto de 20 MiB, y las imágenes omitidas se marcan en el contexto. El cuerpo de la solicitud está limitado a 64 MiB. El historial de texto largo se reduce antes de enviarse, por lo que un modelo puede necesitar un resumen o referencia de archivo nuevo para detalles más antiguos. La caché `previous_response_id` en memoria es local al proceso y no sobrevive a un reinicio.

El ejecutable ACP upstream y este puente no incluyen garantía de soporte de producción. Revisa los cambios, protege los archivos locales y utiliza un espacio de trabajo separado antes de integrarse con una instalación existente.
