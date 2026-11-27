# RAO AutoUpdater RPG

Canal de actualización de **Rhember AO RPG**. Conserva los manifests, las
noticias y los scripts de publicación que usan el cliente RPG
(`Sazked/RAO-Godot-Client-RPG`) y el launcher RPG (`Sazked/RAO-Launcher-RPG`).

Es independiente del canal PvP (`Sazked/RAO-AutoUpdater`): un parche publicado
acá nunca les llega a los jugadores PvP, y un parche PvP nunca les llega a los
jugadores RPG.

## Estado actual

Este repositorio es público y es el canal activo del RPG. El cliente, el
launcher y el servidor RPG leen:

~~~text
https://raw.githubusercontent.com/Sazked/RAO-AutoUpdater-RPG/main/manifest.json
https://raw.githubusercontent.com/Sazked/RAO-AutoUpdater-RPG/main/launcher-manifest.json
https://raw.githubusercontent.com/Sazked/RAO-AutoUpdater-RPG/main/patch-notes.json
~~~

- El cliente compara `rao/public_version` de `project.godot` con la versión
  del manifest antes de conectar; si no coinciden, pide abrir el launcher.
- El launcher compara la versión del manifest con `launcher-state.json`,
  descarga el ZIP del release, verifica su SHA-256 y reemplaza `game/`.
- El servidor RPG rechaza clientes más viejos que la versión del manifest.

El repositorio debe seguir siendo público: si pasa a privado, ningún jugador
podrá conectarse (el cliente no podrá verificar su versión). No se debe
incorporar un token personal al launcher.

### Antes del primer release

Mientras no se publique el primer release, `manifest.json` apunta a la versión
`0.1.0-rpg.0`, que **no existe** (su SHA-256 es todo ceros). Es a propósito:

- el cliente RPG (que dice `0.1.0-rpg.1` o más nueva) ve otra versión y no
  conecta: pide abrir el launcher;
- el launcher RPG intenta bajar el ZIP, recibe 404 y muestra el error sin
  tocar nada de lo instalado;
- el servidor RPG admite cualquier cliente `0.1.0-rpg.N` con N ≥ 0.

`launcher-manifest.json` todavía no existe: el launcher RPG trata un 404 de
ese archivo como «no hay launcher nuevo» y sigue de largo. Lo crea el primer
`Publish-RAOLauncherRelease.ps1 -Publish`.

**Hay que publicar el primer release del cliente antes de repartir el
launcher RPG**; si no, el launcher no tiene qué instalar.

## Esquema de versiones

- Cliente: `0.1.0-rpg.N` (`rao/public_version` del cliente RPG). El primero
  es `0.1.0-rpg.1`. Nunca se usa `prealpha`, que es el esquema del PvP.
- Launcher: `MAYOR.MENOR.PARCHE-rpg.N` (`launcher.Version` del launcher RPG); el
  primero es `1.0.0-rpg.1`. Los tags son `launcher-v<versión>` en este
  repositorio.

Los scripts de publicación lo hacen cumplir:

- solo aceptan versiones con `-rpg.N`, así que no publican acá un cliente o un
  launcher PvP;
- el ZIP del cliente se tiene que llamar `RAO-Client-<versión>-windows-x86_64.zip`;
- el launcher tiene que informar esa misma versión con `--version`;
- `-Repository` solo puede ser `Sazked/RAO-AutoUpdater-RPG`.

## Contenido

- `manifest.schema.json`: contrato del manifest.
- `manifest.example.json`: ejemplo sin datos operativos.
- `manifest.json`: publicación vigente del cliente.
- `launcher-manifest.json`: publicación vigente del launcher (se crea con el
  primer release del launcher).
- `patch-notes.json`: noticias del launcher y del login.
- `scripts/Publish-RAOClientRelease.ps1`: validador y publicador del cliente.
- `scripts/Publish-RAOLauncherRelease.ps1`: validador y publicador del launcher.

## Formato del manifest

~~~json
{
  "version": "0.1.0-rpg.1",
  "download_url": "https://github.com/Sazked/RAO-AutoUpdater-RPG/releases/download/v0.1.0-rpg.1/RAO-Client-0.1.0-rpg.1-windows-x86_64.zip",
  "sha256": "64 caracteres hexadecimales en minúscula",
  "executable": "rao-client.exe"
}
~~~

El ZIP debe contener `rao-client.exe` en su raíz. El launcher compara el
SHA-256 antes de extraer e instalar.

## Requisitos para administrar publicaciones

- PowerShell.
- Git.
- GitHub CLI autenticado con permisos sobre este repositorio.
- Un ZIP de Windows exportado desde `main` del cliente RPG.

## Previsualizar una publicación del cliente

La previsualización valida el archivo y genera el manifest sin modificar
GitHub:

~~~powershell
.\scripts\Publish-RAOClientRelease.ps1 -ArchivePath C:\ruta\RAO-Client-0.1.0-rpg.1-windows-x86_64.zip -Version 0.1.0-rpg.1
~~~

## Publicar el cliente

La versión debe ser exactamente la misma que `rao/public_version` del
`project.godot` con el que se exportó el cliente; si no, el cliente publicado
nunca podrá conectar.

~~~powershell
.\scripts\Publish-RAOClientRelease.ps1 -ArchivePath C:\ruta\RAO-Client-0.1.0-rpg.1-windows-x86_64.zip -Version 0.1.0-rpg.1 -Publish
~~~

El script:

1. verifica que `rao-client.exe` esté en la raíz del ZIP;
2. calcula SHA-256;
3. crea el GitHub Release `v<versión>` en este repositorio;
4. sube el ZIP;
5. actualiza `manifest.json`;
6. crea un commit y lo publica en `main`.

Desde ese momento los clientes RPG con otra versión verán «Actualización
requerida» al conectar y el launcher RPG instalará la nueva.

## Publicar el launcher

El launcher se actualiza solo con `launcher-manifest.json`, que tiene el mismo
formato que `manifest.json` pero apunta al `.exe` del launcher. Publicar un
parche del juego nunca lo toca, ni al revés.

```powershell
.\scripts\Publish-RAOLauncherRelease.ps1 -LauncherPath ..\RAO-Launcher-RPG\build\RAO-Launcher-RPG.exe -Version 1.0.0-rpg.1
.\scripts\Publish-RAOLauncherRelease.ps1 -LauncherPath ..\RAO-Launcher-RPG\build\RAO-Launcher-RPG.exe -Version 1.0.0-rpg.1 -Publish
```

El script verifica que el `.exe` informe esa misma versión (`--version`), crea
el release `launcher-v<versión>` con `RAO-Launcher-RPG.exe` sin marcarlo como
último release, y actualiza `launcher-manifest.json` en `main`.

## Noticias (patch-notes.json)

El launcher RPG y la pantalla de login del cliente RPG descargan
`patch-notes.json` (junto a `manifest.json`) y lo muestran en Noticias. Con
cada publicación se agrega una entrada **al principio** de `patches`:

```json
{
  "title": "Parche 0.1.0-rpg.1",
  "date": "2026-11-27",
  "notes": ["Primera novedad.", "Segunda novedad."]
}
```

La fecha va en formato `AAAA-MM-DD` y se muestra como `27/11/2026`. Mientras
`patches` esté vacío, Noticias se ve vacía.

## Probar el contrato sin publicar

~~~powershell
Get-Content manifest.json | ConvertFrom-Json | Out-Null
Get-Content manifest.example.json | ConvertFrom-Json | Out-Null
Get-Content manifest.schema.json | ConvertFrom-Json | Out-Null
Get-Content patch-notes.json | ConvertFrom-Json | Out-Null
~~~

La validación completa del publicador puede hacerse con un ZIP temporal que
contenga `rao-client.exe` y sin utilizar `-Publish`.

## Repositorios relacionados

- AutoUpdater RPG: https://github.com/Sazked/RAO-AutoUpdater-RPG
- Launcher RPG: https://github.com/Sazked/RAO-Launcher-RPG (privado)
- Cliente RPG: https://github.com/Sazked/RAO-Godot-Client-RPG (privado)
- Servidor RPG: https://github.com/Sazked/RAO-Go-Server-RPG (privado)

## Seguridad

- No almacenar tokens, credenciales o claves en manifests o scripts.
- No publicar IPs reales de servidores.
- Verificar siempre el SHA-256 antes de instalar.
- No reutilizar un ZIP si las fuentes cambiaron después de exportarlo.
