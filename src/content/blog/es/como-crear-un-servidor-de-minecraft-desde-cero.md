---
title: "¿Cómo crear un servidor de Minecraft desde cero?"
description: "Guía paso a paso para crear tu propio servidor de Minecraft Java: elegir el software, instalar Java, abrir los puertos y añadir plugins sin complicarte la vida."
date: 2026-11-30
locale: "es"
tags: ["Minecraft", "servidor de Minecraft", "Paper", "guía"]
draft: false
---

Tener tu propio servidor de Minecraft es la forma de jugar con tus reglas: tu mundo, tus amigos, tus normas y, si quieres, tus plugins. No hace falta ser administrador de sistemas ni gastar mucho dinero: con un rato libre y esta guía puedes tener un servidor funcionando hoy mismo.

La clave está en tomar tres decisiones antes de tocar nada: dónde va a vivir el servidor, qué versión de Minecraft van a jugar tus amigos y si quieres plugins, mods o el juego tal cual. Todo lo demás son pasos que se siguen en orden.

## Antes de empezar: tres decisiones que condicionan todo

### Java Edition o Bedrock Edition

Minecraft tiene dos ediciones y no son compatibles entre sí. **Java Edition** es la de PC (Windows, macOS y Linux) y es la que permite plugins y mods. **Bedrock Edition** es la de consolas, móviles y Windows 10/11 desde la Microsoft Store, y usa otro software de servidor.

Esta guía se centra en Java Edition, que es la opción más flexible. Si tus amigos juegan desde consola o móvil, necesitarás un servidor Bedrock o un puente como Geyser, del que hablaremos al final.

### Vanilla, Paper o con mods

El software del servidor decide qué puedes añadirle:

- **Vanilla**: el servidor oficial de Mojang, tal cual. Sin plugins ni mods. Perfecto para 2 o 3 amigos que solo quieren jugar al Minecraft de siempre.
- **Paper**: la opción recomendada para casi todo el mundo. Es compatible con los plugins de Spigot, rinde mejor que Vanilla y corrige errores y exploits. Incluso si quieres jugar «sin nada», Paper es mejor punto de partida que Vanilla.
- **Forge, Fabric o NeoForge**: si quieres mods, es decir, contenido nuevo (bloques, criaturas, sistemas). Cada jugador tiene que instalar los mismos mods que el servidor, así que es más trabajo de coordinación.

Si dudas, elige **Paper**: te deja empezar simple y añadir plugins cuando quieras, sin reinstalar nada.

### En tu PC, alquilado o en Realms

Hay tres formas de alojar el servidor:

- **En tu propio PC**: gratis, pero el ordenador tiene que estar encendido mientras jugáis y tus amigos ven tu IP de casa. Bien para probar o para un grupo pequeño y fijo.
- **Alquilado en un hosting**: pagas una cuota mensual y el servidor está encendido 24 horas, con panel de control y copias de seguridad. Es la opción cómoda si el servidor va a estar abierto a menudo.
- **Realms**: el servicio oficial de Mojang, por suscripción mensual. Muy fácil de usar, pero sin plugins ni mods y con límite de 10 jugadores a la vez en Java Edition.

Para esta guía seguiremos el camino de alojarlo tú mismo, que es el que más enseña y el que cuesta cero euros. Los pasos de configuración son los mismos en un hosting: allí solo cambia que el panel hace parte del trabajo por ti.

## Qué necesitas: Java y memoria RAM

### La versión de Java correcta

Cada versión de Minecraft exige una versión concreta de Java. Instalar la equivocada es el error más común: el servidor simplemente no arranca.

| Versión de Minecraft | Java necesaria |
| --- | --- |
| 1.17 – 1.20.4 | Java 17 |
| 1.20.5 – 1.21.x | Java 21 |
| 26.1 y posteriores | Java 25 |

La versión actual es **Minecraft 26.3** (noviembre de 2026), así que si empiezas hoy necesitarás **Java 25**. Puedes comprobar la versión instalada con `java -version` en la terminal. Si tienes varias, asegúrate de que el servidor use la correcta.

### Cuánta RAM necesita tu servidor

La RAM es el primer límite de un servidor de Minecraft. Como orientación, para un servidor sin modpacks pesados:

| Jugadores | RAM recomendada |
| --- | --- |
| 1–5 | 2–3 GB |
| 5–15 | 4–6 GB |
| 15–40 | 6–10 GB |
| Modpacks | 8 GB o más |

Ten en cuenta que si juegas en el mismo PC que aloja el servidor, el juego también necesita su memoria. No asignes nunca toda la RAM del equipo al servidor: deja al menos 2 GB libres para el sistema.

## Cómo crear el servidor paso a paso

### Paso 1: instala Java

Descarga Java 25 desde la web de un distribuidor fiable (por ejemplo, Adoptium Temurin o Amazon Corretto) e instálalo como cualquier programa. En Linux, el gestor de paquetes de tu distribución también lo ofrece.

### Paso 2: descarga el software del servidor

Crea una carpeta solo para el servidor, por ejemplo `C:\MinecraftServer` en Windows o `~/minecraft-server` en Linux o macOS. Descarga el archivo `.jar` de Paper desde [papermc.io](https://papermc.io) eligiendo la versión de Minecraft que vais a jugar, y guárdalo en esa carpeta con el nombre `server.jar` para no liarte luego.

Si prefieres Vanilla, el archivo oficial se descarga desde minecraft.net. Spigot, por su parte, hay que compilarlo con BuildTools, así que salvo que tengas un motivo concreto, Paper es el camino corto.

### Paso 3: primer arranque y el EULA

Abre una terminal en la carpeta del servidor y ejecuta:

```
java -Xms2G -Xmx2G -jar server.jar --nogui
```

Los parámetros `-Xms` y `-Xmx` fijan la memoria mínima y máxima que usará Java; en el ejemplo, 2 GB. Ajústalos según la tabla anterior.

El servidor se cerrará casi de inmediato con un mensaje sobre el EULA. Es normal: es la primera vez que se ejecuta y tiene que generar sus archivos. En la carpeta habrá aparecido un archivo `eula.txt`: ábrelo y cambia `eula=false` por `eula=true`. Con eso aceptas las condiciones de Mojang, algo obligatorio para poner en marcha cualquier servidor.

### Paso 4: vuelve a arrancarlo

Ejecuta el mismo comando de antes. Esta vez el servidor generará el mundo y empezará a aceptar conexiones. Cuando veas el mensaje `Done`, ya está en marcha. Para pararlo de forma segura, escribe `stop` en la consola, nunca cierres la ventana a lo bruto.

### Paso 5: configura el servidor

Al arrancar se ha creado el archivo `server.properties`, donde se ajustan las reglas básicas del servidor. Los ajustes que más vas a tocar:

- `server-port=25565`: el puerto por defecto. Cámbialo solo si tu router ya lo usa para otra cosa.
- `max-players=20`: cuántos jugadores pueden entrar a la vez.
- `white-list=true`: solo entran los jugadores que tú añadas a la lista blanca. Muy recomendable al principio.
- `online-mode=true`: comprueba que cada jugador tiene una cuenta de Minecraft comprada. Déjalo en `true` salvo que sepas exactamente por qué lo cambias: en `false` cualquiera puede entrar con cualquier nombre, incluido el tuyo.
- `difficulty=easy`: la dificultad del mundo (`peaceful`, `easy`, `normal` o `hard`).
- `motd=`: el mensaje que se ve en la lista de servidores, por ejemplo el nombre de tu servidor.
- `spawn-protection=16`: el radio en bloques alrededor del spawn que solo pueden modificar los operadores.

Cada cambio en este archivo exige reiniciar el servidor.

### Paso 6: abre el puerto para que entren tus amigos

Si solo vais a jugar en la misma casa, este paso sobra: tus amigos se conectan con tu IP local. Para que entre alguien desde fuera, el router tiene que dejar pasar el tráfico del puerto 25565 (TCP) hacia tu PC. Eso se hace en el panel de administración del router, en la sección de redirección de puertos o *port forwarding*.

El proceso varía según el modelo de router, pero siempre es lo mismo: crea una regla que redirija el puerto 25565 TCP a la IP local de tu PC. Después, tus amigos se conectan con tu IP pública, que puedes consultar buscando «cuál es mi IP» en el navegador.

Dos advertencias: tu IP pública puede cambiar de vez en cuando (si es dinámica) y, al abrir un puerto, tu PC queda visible desde internet. Por eso conviene tener la lista blanca activada y no compartir la IP en público.

Si no puedes o no quieres tocar el router, las alternativas son jugar por LAN con una VPN entre amigos (como Hamachi o Tailscale) o alquilar el servidor en un hosting, donde este problema no existe.

### Paso 7: hazte operador y añade a tus amigos

En la consola del servidor, con el servidor en marcha:

```
op <tu_nombre>
whitelist add <nombre_de_tu_amigo>
```

`op` te da permisos de administrador dentro del juego; la lista blanca decide quién puede entrar. A partir de aquí, tus amigos solo tienen que ir a Multijugador en Minecraft, añadir el servidor con tu IP y el puerto 25565, y entrar.

## Tus primeros plugins: lo mínimo para un servidor en condiciones

Un error muy común es instalar veinte plugins el primer día. Empieza con cuatro, que cubren lo esencial:

1. **LuckPerms**: rangos y permisos. Instálalo el primero: montar los rangos después cuesta el triple.
2. **EssentialsX**: comandos básicos como `/home`, `/tpa`, `/warp` y `/spawn`, además de una economía sencilla.
3. **CoreProtect**: registra qué jugador puso o quitó cada bloque. El día que alguien arrase el spawn, lo reviertes en un minuto.
4. **Vault**: no hace nada visible, pero es el puente que usan los demás plugins entre sí. Instala las dependencias antes que los plugins que las necesitan.

Descarga los plugins solo de fuentes seguras: **SpigotMC**, **Hangar**, **Modrinth** o el GitHub del desarrollador. Un `.jar` bajado de cualquier sitio es la forma más rápida de meter malware en tu servidor. Comprueba siempre la versión de Minecraft que soporta cada plugin antes de instalarlo.

Para instalarlos, mete los archivos `.jar` en la carpeta `plugins` y reinicia el servidor. Cada plugin creará su carpeta con su `config.yml` al primer arranque: ahí se ajusta su comportamiento.

## Copias de seguridad: el seguro que nadie hace hasta que pierde el mundo

Un servidor sin copias de seguridad es un mundo esperando a desaparecer: un apagón, un plugin roto o un jugador con malas intenciones pueden borrar semanas de juego. Copia la carpeta del mundo (por defecto `world`, más `world_nether` y `world_the_end`) a otro sitio de forma regular, siempre con el servidor parado o con un plugin de copias que lo haga en caliente. Si el servidor está alquilado, activa las copias automáticas del panel. Es un hábito de cinco minutos que vale más que cualquier plugin.

## Errores comunes al crear un servidor de Minecraft

- **El servidor no arranca y no muestra ningún error claro**: casi siempre es la versión de Java. Revisa la tabla de arriba y comprueba con `java -version` cuál estás usando.
- **«Failed to bind to port»**: otro programa (o un servidor anterior que no se cerró bien) ya está usando el puerto 25565. Cierra el otro proceso o cambia `server-port` en `server.properties`.
- **Tus amigos ven el servidor como «No se puede conectar»**: el puerto no está abierto en el router, el firewall de Windows lo bloquea o les has dado la IP local en lugar de la pública.
- **«Not authenticated with Minecraft.net»**: el servidor tiene `online-mode=true` y el jugador entra con un lanzador no oficial o una cuenta con problemas. No lo «arregles» poniendo `online-mode=false` sin entender el riesgo.
- **El servidor va a tirones con pocos jugadores**: normalmente es falta de RAM o un disco lento. Sube la memoria asignada y, si puedes, usa un disco SSD.

## ¿Y si tus amigos juegan en consola o móvil?

Java Edition y Bedrock Edition no hablan el mismo idioma. Si tu grupo mezcla PC con consola o móvil, tienes dos caminos: montar un servidor Bedrock (el software oficial `bedrock_server`, más simple y sin plugins) o instalar el plugin **Geyser** en tu servidor Paper, que deja entrar a jugadores de Bedrock a un servidor Java. Geyser funciona bien, pero es un añadido: si todo tu grupo juega en PC, no lo necesitas.

## Conclusión

Crear un servidor de Minecraft desde cero es una tarde de trabajo: elige Paper, instala Java 25, descarga el `.jar`, acepta el EULA, ajusta `server.properties`, abre el puerto 25565 y añade a tus amigos a la lista blanca. A partir de ahí, empieza con cuatro plugins y una copia de seguridad del mundo. No necesitas el servidor más potente ni veinte plugins el primer día: necesitas un servidor que esté encendido, protegido y al que tus amigos puedan entrar sin problemas. Todo lo demás se añade con el tiempo.
