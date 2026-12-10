# Sistema Médico ISIM

Sistema de gestión médica para el Instituto de Salud Integral de la Mujer (Riobamba, Ecuador).

## Descargar el instalador

**[Descargar la última versión](https://github.com/dyyys0ft/ISIM/releases/latest)**

También está disponible en el sitio: [dyyys0ft.github.io/#isim](https://dyyys0ft.github.io/#isim).

En la página de Releases descargue el paquete de su plataforma:

| Plataforma | Archivo |
| --- | --- |
| Windows 10/11 x64 | `SistemaISIM-Setup-X.Y.Z.exe` |
| macOS Apple Silicon | `SistemaISIM-X.Y.Z-macos-arm64.tar.gz` |
| macOS Intel | `SistemaISIM-X.Y.Z-macos-x64.tar.gz` |
| Linux x64 | `SistemaISIM-X.Y.Z-linux-x64.tar.gz` |
| Linux ARM64 | `SistemaISIM-X.Y.Z-linux-arm64.tar.gz` |

Cada paquete incluye Node.js 24, SQLite y todas las dependencias. No hace falta instalar Node, npm ni nada adicional. Verifique la descarga con el archivo `.sha256.txt` del mismo release.

## Instalar en otra computadora

### Windows

1. Copie el instalador a la PC nueva.
2. Clic derecho > **Ejecutar como administrador**.
3. Elija la carpeta, el puerto de trabajo y si desea usar Ollama.
4. Deje marcada la tarea de Firewall si esa PC será el servidor de la red.
5. Al terminar se abre el asistente de configuración inicial.

### macOS

1. Descomprima el `.tar.gz` (Apple Silicon o Intel según su Mac).
2. Abra `INICIAR_ISIM.command` con doble clic.
3. Si Gatekeeper lo bloquea: clic derecho > **Abrir** > **Abrir**.
4. La primera vez pide el puerto y abre el navegador.

### Linux

1. Descomprima el `.tar.gz` (x64 o ARM64 según su equipo).
2. Ejecute:

```bash
cd SistemaISIM-X.Y.Z-linux-x64
./INICIAR_ISIM.sh
```

3. Si no tiene permiso de ejecución:

```bash
chmod +x INICIAR_ISIM.sh INICIAR_ISIM.command runtime/node scripts/*.sh
```

4. La primera vez pide el puerto y abre el navegador.

## Actualizaciones

- En el equipo **host**: **Ajustes > Actualizaciones > Buscar actualizaciones**.
- Si hay una versión nueva aparece un aviso inferior con **Actualizar ahora** y **Cancelar**.
- La actualización verifica el SHA-256, conserva `data/` y reinicia el sistema.
- Los clientes de la red no actualizan nada: usan la versión del host.

Las versiones nuevas se publican en [Releases](https://github.com/dyyys0ft/ISIM/releases).

## Publicar una versión nueva

Desde la copia de desarrollo:

```powershell
npm version 2.6.1 --no-git-tag-version
npm run publicar:version
```

El script compila el instalador de Windows, genera los paquetes de macOS y Linux, verifica los SHA-256 y crea o actualiza el release en GitHub.

## Requisitos

- Windows 10 u 11 de 64 bits; macOS 11+; Linux de 64 bits con glibc 2.28+.
- 4 GB de RAM (8 GB recomendados).
- 2 GB libres.
- Permisos de administrador en Windows.
- Chrome, Chromium o Microsoft Edge para generar los PDF.
- Internet solo para consultar actualizaciones o instalar Ollama.

## Notas

- El instalador de Windows no está firmado; Windows puede mostrar SmartScreen. Elija **Más información > Ejecutar de todos modos**.
- Los paquetes de macOS no están firmados ni notarizados; macOS puede mostrar una advertencia de Gatekeeper.
- Los datos clínicos se guardan en `data/` y no se borran al actualizar ni al desinstalar.
- Documentación completa incluida en el paquete: `LEEME.txt`, `LEEME_MAC_LINUX.txt`, `ARQUITECTURA.md`, `ACTUALIZACIONES.md`, `INFORME_INSTALADOR.md`.
