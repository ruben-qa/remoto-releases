# Remoto — descargas

Versiones compiladas de Remoto, una app personal para controlar una PC con Windows desde un móvil Android. La conexión
va directa entre los dos equipos, sin servidores intermedios ni telemetría.

**Todavía no hay ninguna versión publicada.** Aparecerán en [Releases](../../releases) con estos archivos:

| Archivo | Para qué sirve |
| --- | --- |
| `remoto-X.Y.Z.apk` | App para Android 11 o superior (arm64) |
| `remoto-host-X.Y.Z.exe` | Programa para Windows 10 y 11 (64 bits) |
| `SHA256SUMS.txt` | Sumas de comprobación de los dos anteriores |

## Comprobar la descarga

En PowerShell, dentro de la carpeta de la descarga:

```powershell
Get-FileHash .\remoto-*.apk, .\remoto-host-*.exe | Format-List Path, Hash
Get-Content .\SHA256SUMS.txt
```

Los valores deben coincidir (no importan mayúsculas y minúsculas). Si no coinciden, no instales el archivo.

## Actualizar

Instala el APK nuevo encima del anterior, sin desinstalar: así se conserva la vinculación con la PC. Si Android dice que
la firma no coincide, el archivo no viene de aquí.
