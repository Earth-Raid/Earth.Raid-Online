<div align="center">

# 🌐 Earth.Raid Online

**El complemento online de [Earth.Raid](https://github.com/Earth-Raid/Earth.Raid): clasificación mundial, dorsal, reto semanal, fantasma y más rallies.**

[![Versión](https://img.shields.io/github/v/release/Earth-Raid/Earth.Raid-Online?label=versi%C3%B3n&color=8a4fff&style=for-the-badge)](https://github.com/Earth-Raid/Earth.Raid-Online/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/Earth-Raid/Earth.Raid-Online/total?label=descargas&color=2b2d33&style=for-the-badge)](https://github.com/Earth-Raid/Earth.Raid-Online/releases)
[![Licencia MIT](https://img.shields.io/github/license/Earth-Raid/Earth.Raid-Online?label=licencia&color=2b2d33&style=for-the-badge)](LICENSE)

[![Para Earth.Raid](https://img.shields.io/badge/para-Earth.Raid-ff6a00)](https://github.com/Earth-Raid/Earth.Raid)
[![Add-on de BeamNG.Earth](https://img.shields.io/badge/add--on-BeamNG.Earth-1f8f4e)](https://github.com/TecnaGamer/BeamNG.Earth)
[![Sin cuentas](https://img.shields.io/badge/sin-cuentas%20ni%20correo-2b2d33)](PRIVACY.md)

**Español** · [English](#-english)

</div>

> **Es opcional.** Earth.Raid funciona igual sin él. Este complemento solo añade lo que necesita internet.

## ✨ Qué te da

| | |
|---|---|
| 🏅 **Clasificación mundial** | Cada tramo tiene su tabla, con tu bandera y tu dorsal. **Stock** (coches de rally del juego sin tocar) y **Open** (cualquier coche). |
| 🔢 **Tu dorsal** | El número más bajo libre, o el que elijas si nadie lo tiene. Sale en las placas del coche Earth.Raid. |
| 📅 **Reto de la semana** | Un tramo distinto cada lunes, el mismo para todos. |
| 👻 **Fantasma del líder** | Corre contra la mejor pasada del mundo. |
| ⤓ **Más rallies** | Busca y descarga rallies del servidor con un clic. |
| 🐞 **Enviar fallos** | Desde el botón 🐞 Informe del juego, directo a los desarrolladores. |

## 🤔 ¿Por qué es un programa aparte?

El juego no deja que los mods se conecten a internet. Este complemento es un programa pequeño que **BeamNG.Earth abre por ti** junto al juego: el mod habla con él dentro de tu PC y él habla con el servidor de Earth.Raid. No tienes que abrir nada a mano.

## 🚀 Instalar en 3 pasos

1. Ten instalado [Earth.Raid](https://github.com/Earth-Raid/Earth.Raid#-instalar-en-4-pasos) y abre el mapa de BeamNG.Earth.
2. **Esc → BeamNG.Earth → Add-ons → Add from GitHub**, escribe `Earth-Raid/Earth.Raid-Online` → **Install** → **Start**. Marca **Start with BeamNG.Earth** para que se abra siempre.
3. **Esc → Earth.Raid → Ajustes → Online**: actívalo, debe poner **Conectado**. Escribe tu **apodo** (y, si quieres, tu país y tu dorsal).

Listo: tus tiempos se envían solos al terminar cada tramo. **Para actualizar:** Add-ons → Earth.Raid Online → **Update** → **Start**.

## 🔒 Tus datos, en corto

- **Sin cuentas, sin correo y sin contraseña:** solo un apodo que eliges tú. Tu identidad es una clave secreta que se guarda **solo en tu PC**.
- **Con Online apagado no se envía nada.**
- Se envía: tu apodo, país, dorsal, tiempos, coche y la traza de la pasada dentro del tramo (para el fantasma y para comprobar que es limpia). Para «rallies cerca de ti», tu posición **redondeada a unos 10 km**. Los informes de fallo, **solo si pulsas Enviar**.
- **Borrar todo:** en el juego, **Ajustes → Online → Borrar mis datos online**.

Todo el detalle en **[PRIVACY.md](PRIVACY.md)**.

## ❓ Problemas

<details>
<summary><b>El juego dice «Companion no encontrado»</b></summary>

Abre **Esc → BeamNG.Earth → Add-ons** y pulsa **Start** en *Earth.Raid Online*. Si no está, instálalo con los 3 pasos de arriba.
</details>

<details>
<summary><b>Dice «servidor sin respuesta»</b></summary>

Comprueba tu conexión a internet y pulsa **Reintentar** en Ajustes → Online. Si sigue, puede que el servidor esté en mantenimiento: vuelve a probar en unos minutos.
</details>

---

## 🇬🇧 English

**The optional online add-on for [Earth.Raid](https://github.com/Earth-Raid/Earth.Raid):** world leaderboard with flags and race numbers (**Stock** and **Open**), weekly challenge, the leader's ghost, more rallies to download and bug reports from the game. Earth.Raid works without it.

**Why a separate program?** The game does not let mods reach the internet. BeamNG.Earth starts this small program for you; the mod talks to it on your PC and it talks to the Earth.Raid server.

**Install in 3 steps**
1. Install [Earth.Raid](https://github.com/Earth-Raid/Earth.Raid/blob/main/README.en.md#-install-in-4-steps) and open the BeamNG.Earth level.
2. **Esc → BeamNG.Earth → Add-ons → Add from GitHub**, type `Earth-Raid/Earth.Raid-Online` → **Install** → **Start**. Tick **Start with BeamNG.Earth**.
3. **Esc → Earth.Raid → Settings → Online**: switch it on, it should say **Connected**. Type your **nickname** (and, if you like, country and race number).

**Your data:** no accounts, no e-mail, no password; a secret key stored only on your PC. Nothing is sent while Online is off. Position for "near you" is rounded to ~10 km. Bug reports only when you press Send. Delete everything from **Settings → Online → Delete my online data**. Details: **[PRIVACY.md](PRIVACY.md)**.

---

<details>
<summary><b>Para desarrolladores · For developers</b></summary>

- Un solo archivo Python, solo biblioteca estándar. A mano: `python earth_raid_online.py [--port 47830] [--server URL] [--data DIR]`.
- El código fuente vive en el repo de Earth.Raid (`online/companion/`, junto al servidor en `online/worker/`). El companion y el servidor llevan siempre el mismo número de versión.
- Cada release de este repo es completa y lleva un único asset, `earth_raid_online.py` (Add-ons de BeamNG.Earth instala la última release completa).
- Idea del companion basada en [Earth Rally](https://github.com/DeRamp/BeamNG.Earth.Rally) de DeRamp (MIT).
</details>

**Licencia:** MIT, ver [LICENSE](LICENSE).
