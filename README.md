# Earth.Raid Online

El ayudante que conecta [Earth.Raid](https://github.com/Earth-Raid/Earth.Raid) con su servidor online: rallies de
rally-maps, descarga de rutas KMZ y clasificaciones. BeamNG.drive no deja a los mods salir a internet, así que el mod
habla con este programa en tu PC (127.0.0.1:47830) y él habla con el servidor por HTTPS.

*The helper that connects Earth.Raid to its online server (rally-maps rallies, KMZ routes, leaderboards). BeamNG.drive
mods cannot reach the internet, so the mod talks to this program on your PC and it talks to the server over HTTPS.*

**Alpha · un solo archivo Python, solo biblioteca estándar · se ejecuta junto al juego desde Add-ons de BeamNG.Earth**

## Instalar
1. Instala Earth.Raid: en BeamNG.Earth, **Add-ons** > **Add from GitHub**, pega `Earth-Raid/Earth.Raid` e **Install**.
2. Pega `Earth-Raid/Earth.Raid-Online` igual y pulsa **Install**.
3. Pulsa **Start** y marca **Start with BeamNG.Earth** para que arranque siempre.
4. En el juego: **Esc** > **Earth.Raid** > **Ajustes** > **Online**. El estado debe decir «Conectado».

Las actualizaciones llegan por la misma página de **Add-ons**.

## Qué envía
Nada mientras **Online** esté apagado en el juego. Con Online encendido (0.2.x):
- Comprueba cada minuto que el servidor responde.
- Lo que buscas en el menú de rallies online (texto y filtros) y, para «rallies cercanos», tu posición **redondeada a
  unos 10 km**.
- El nombre del rally que descargas.

No envía tu nombre, tu cuenta ni datos del PC. Los rallies descargados se guardan en tu PC (carpeta de datos del
companion) para poder reinstalarlos sin conexión. Cuando lleguen las clasificaciones se detallará aquí qué se envía.

*Nothing while Online is off. With Online on: a health check every minute, your searches and filters, your position
rounded to ~10 km for "nearby rallies", and the id of the rally you download. No name, account or PC data.*

## A mano (pruebas)
```
python earth_raid_online.py [--port 47830] [--server URL] [--data DIR]
```

## Para el mantenimiento
El código fuente vive en el repo de Earth.Raid, `online/companion/earth_raid_online.py`. Cada release de este repo
es completa (no pre-release: Add-ons de BeamNG.Earth solo instala la última release completa) y lleva un único asset,
`earth_raid_online.py`, copiado del repo de Earth.Raid.

Idea del companion basada en [Earth Rally](https://github.com/DeRamp/BeamNG.Earth.Rally) de DeRamp (MIT).

## Licencia
MIT, ver [LICENSE](LICENSE).
