# Sistema Médico ISIM

Sistema de gestión médica para el Instituto de Salud Integral de la Mujer (Riobamba, Ecuador).

## Descargar el instalador

**[Descargar la última versión](https://github.com/dyyys0ft/ISIM/releases/latest)**

En la página de Releases descargue:

- `SistemaISIM-Setup-X.Y.Z.exe`
- `SistemaISIM-Setup-X.Y.Z.sha256.txt` (verificación)

## Instalar en otra computadora

1. Copie el instalador a la PC nueva.
2. Clic derecho > **Ejecutar como administrador**.
3. Elija la carpeta, el puerto de trabajo y si desea usar Ollama.
4. Deje marcada la tarea de Firewall si esa PC será el servidor de la red.
5. Al terminar se abre el asistente de configuración inicial.

El instalador es autocontenido: incluye Node.js 24, SQLite y todas las
dependencias. La PC no necesita Node, npm ni conexión a Internet (salvo que
elija Ollama).

## Actualizaciones

- En el equipo **host**: **Ajustes > Actualizaciones > Buscar actualizaciones**.
- Si hay una versión nueva aparece un aviso inferior con **Actualizar ahora**
  y **Cancelar**.
- La actualización verifica el SHA-256, conserva `data\` y reinicia el sistema.
- Los clientes de la red no actualizan nada: usan la versión del host.

Las versiones nuevas se publican en
[Releases](https://github.com/dyyys0ft/ISIM/releases).

## Publicar una versión nueva

Desde la copia de desarrollo:

```powershell
npm version 2.6.0 --no-git-tag-version
npm run publicar:version
```

El script compila el instalador, verifica el SHA-256 y crea o actualiza el
release en GitHub.

## Requisitos

- Windows 10 u 11 de 64 bits.
- 4 GB de RAM (8 GB recomendados).
- 2 GB libres.
- Permisos de administrador.
- Internet solo para consultar actualizaciones o instalar Ollama.

## Notas

- El instalador no está firmado; Windows puede mostrar SmartScreen. Elija
  **Más información > Ejecutar de todos modos**.
- Los datos clínicos se guardan en `data\` y no se borran al actualizar ni al
  desinstalar.
- Documentación completa incluida en la carpeta de instalación:
  `LEEME.txt`, `ARQUITECTURA.md`, `ACTUALIZACIONES.md`,
  `INFORME_INSTALADOR.md`.
