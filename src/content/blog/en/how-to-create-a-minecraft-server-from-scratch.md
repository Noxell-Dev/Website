---
title: "How to Create a Minecraft Server from Scratch"
description: "Step-by-step guide to creating your own Minecraft Java server: choosing the software, installing Java, opening the ports and adding plugins the easy way."
date: 2026-11-30
locale: "en"
tags: ["Minecraft", "Minecraft server", "Paper", "guide"]
draft: false
---

Running your own Minecraft server means playing by your own rules: your world, your friends, your settings and, if you want, your plugins. You don't need to be a system administrator or spend a lot of money: with a free afternoon and this guide, you can have a server up and running today.

The trick is to make three decisions before touching anything: where the server will live, which version of Minecraft your friends will play, and whether you want plugins, mods or the game as it is. Everything else is just steps to follow in order.

## Before you start: three decisions that shape everything

### Java Edition or Bedrock Edition

Minecraft comes in two editions that are not compatible with each other. **Java Edition** is the PC version (Windows, macOS and Linux) and the one that supports plugins and mods. **Bedrock Edition** is the version for consoles, mobile devices and Windows 10/11 from the Microsoft Store, and it uses different server software.

This guide focuses on Java Edition, the most flexible option. If your friends play on console or mobile, you will need a Bedrock server or a bridge like Geyser, which we cover at the end.

### Vanilla, Paper or modded

The server software decides what you can add to it:

- **Vanilla**: Mojang's official server, as it is. No plugins, no mods. Perfect for two or three friends who just want to play classic Minecraft.
- **Paper**: the recommended choice for almost everyone. It runs Spigot plugins, performs better than Vanilla and fixes bugs and exploits. Even if you want to play «with nothing added», Paper is a better starting point than Vanilla.
- **Forge, Fabric or NeoForge**: if you want mods, meaning new content (blocks, creatures, systems). Every player has to install the same mods as the server, so it takes more coordination.

If in doubt, pick **Paper**: it lets you start simple and add plugins whenever you like, without reinstalling anything.

### On your own PC, rented or on Realms

There are three ways to host the server:

- **On your own PC**: free, but the computer has to stay on while you play and your friends can see your home IP address. Fine for testing or for a small, fixed group.
- **Rented from a host**: you pay a monthly fee and the server stays online 24/7, with a control panel and backups. The comfortable option if the server will be open often.
- **Realms**: Mojang's official subscription service. Very easy to use, but with no plugins or mods and a limit of 10 players at a time on Java Edition.

For this guide we will follow the self-hosted path, which teaches the most and costs nothing. The configuration steps are the same on a rented host: the panel just does part of the work for you there.

## What you need: Java and RAM

### The right Java version

Every Minecraft version requires a specific Java version. Installing the wrong one is the most common mistake: the server simply will not start.

| Minecraft version | Java required |
| --- | --- |
| 1.17 – 1.20.4 | Java 17 |
| 1.20.5 – 1.21.x | Java 21 |
| 26.1 and newer | Java 25 |

The current version is **Minecraft 26.3** (November 2026), so if you are starting today you need **Java 25**. You can check the installed version with `java -version` in the terminal. If you have several installed, make sure the server uses the right one.

### How much RAM your server needs

RAM is the first limit of a Minecraft server. As a rough guide, for a server without heavy modpacks:

| Players | Recommended RAM |
| --- | --- |
| 1–5 | 2–3 GB |
| 5–15 | 4–6 GB |
| 15–40 | 6–10 GB |
| Modpacks | 8 GB or more |

Keep in mind that if you play on the same PC that hosts the server, the game needs its own memory too. Never give all of the machine's RAM to the server: leave at least 2 GB free for the system.

## How to create the server, step by step

### Step 1: install Java

Download Java 25 from a trusted distributor (for example, Adoptium Temurin or Amazon Corretto) and install it like any other program. On Linux, your distribution's package manager offers it too.

### Step 2: download the server software

Create a folder just for the server, for example `C:\MinecraftServer` on Windows or `~/minecraft-server` on Linux or macOS. Download the Paper `.jar` file from [papermc.io](https://papermc.io), choosing the Minecraft version you are going to play, and save it in that folder as `server.jar` to keep things simple.

If you prefer Vanilla, the official file is available from minecraft.net. Spigot, meanwhile, has to be compiled with BuildTools, so unless you have a specific reason, Paper is the short way.

### Step 3: first run and the EULA

Open a terminal in the server folder and run:

```
java -Xms2G -Xmx2G -jar server.jar --nogui
```

The `-Xms` and `-Xmx` flags set the minimum and maximum memory Java will use; in the example, 2 GB. Adjust them using the table above.

The server will shut down almost immediately with a message about the EULA. That is normal: it is the first run and it needs to generate its files. A file called `eula.txt` will have appeared in the folder: open it and change `eula=false` to `eula=true`. That accepts Mojang's terms, which is required to run any server.

### Step 4: start it again

Run the same command as before. This time the server will generate the world and start accepting connections. When you see the `Done` message, it is up and running. To stop it safely, type `stop` in the console; never just close the window.

### Step 5: configure the server

Starting the server created the `server.properties` file, where the server's basic rules are set. These are the settings you will touch most:

- `server-port=25565`: the default port. Only change it if your router already uses it for something else.
- `max-players=20`: how many players can join at the same time.
- `white-list=true`: only players you add to the whitelist can join. Highly recommended at the start.
- `online-mode=true`: checks that every player owns a purchased Minecraft account. Leave it on `true` unless you know exactly why you are changing it: with `false`, anyone can join with any name, including yours.
- `difficulty=easy`: the world's difficulty (`peaceful`, `easy`, `normal` or `hard`).
- `motd=`: the message shown in the server list, for example your server's name.
- `spawn-protection=16`: the radius in blocks around spawn that only operators can modify.

Every change to this file requires restarting the server.

### Step 6: open the port so your friends can join

If you are only playing on the same home network, you can skip this step: your friends connect with your local IP. For anyone to join from outside, the router has to let traffic on port 25565 (TCP) through to your PC. That is done in the router's admin panel, in the port forwarding section.

The process varies by router model, but it is always the same idea: create a rule that forwards port 25565 TCP to your PC's local IP. Afterwards, your friends connect using your public IP, which you can find by searching «what is my IP» in your browser.

Two warnings: your public IP can change from time to time (if it is dynamic) and, once you open a port, your PC becomes visible from the internet. That is why the whitelist should be on, and you should not share the IP in public.

If you cannot or do not want to touch the router, the alternatives are playing over LAN through a VPN between friends (such as Hamachi or Tailscale) or renting the server from a host, where this problem does not exist.

### Step 7: make yourself an operator and add your friends

In the server console, with the server running:

```
op <your_name>
whitelist add <your_friend_name>
```

`op` gives you administrator permissions in game; the whitelist decides who can join. From here, your friends just go to Multiplayer in Minecraft, add the server with your IP and port 25565, and join.

## Your first plugins: the minimum for a proper server

A very common mistake is installing twenty plugins on day one. Start with four, which cover the essentials:

1. **LuckPerms**: ranks and permissions. Install it first: setting up ranks later costs three times the effort.
2. **EssentialsX**: basic commands like `/home`, `/tpa`, `/warp` and `/spawn`, plus a simple economy.
3. **CoreProtect**: records which player placed or removed every block. The day someone flattens the spawn, you roll it back in a minute.
4. **Vault**: it does nothing visible, but it is the bridge the other plugins use to talk to each other. Install dependencies before the plugins that need them.

Download plugins only from trusted sources: **SpigotMC**, **Hangar**, **Modrinth** or the developer's GitHub. A `.jar` downloaded from a random site is the fastest way to get malware onto your server. Always check which Minecraft version each plugin supports before installing it.

To install them, drop the `.jar` files into the `plugins` folder and restart the server. Each plugin will create its own folder with a `config.yml` on first run: that is where its behaviour is adjusted.

## Backups: the safety net nobody makes until they lose the world

A server without backups is a world waiting to disappear: a power cut, a broken plugin or a player with bad intentions can wipe out weeks of play. Copy the world folder (by default `world`, plus `world_nether` and `world_the_end`) somewhere else regularly, always with the server stopped or using a backup plugin that does it while running. If the server is rented, turn on the panel's automatic backups. It is a five-minute habit worth more than any plugin.

## Common mistakes when creating a Minecraft server

- **The server won't start and shows no clear error**: it is almost always the Java version. Check the table above and confirm with `java -version` which one you are using.
- **«Failed to bind to port»**: another program (or a previous server that did not close properly) is already using port 25565. Close the other process or change `server-port` in `server.properties`.
- **Your friends see «Can't connect to server»**: the port is not open on the router, the Windows firewall is blocking it, or you gave them the local IP instead of the public one.
- **«Not authenticated with Minecraft.net»**: the server has `online-mode=true` and the player is joining with an unofficial launcher or an account with issues. Do not «fix» it by setting `online-mode=false` without understanding the risk.
- **The server stutters with few players**: usually not enough RAM or a slow disk. Raise the memory allocation and, if you can, use an SSD.

## What if your friends play on console or mobile?

Java Edition and Bedrock Edition do not speak the same language. If your group mixes PC with console or mobile, you have two options: run a Bedrock server (the official `bedrock_server` software, simpler and without plugins) or install the **Geyser** plugin on your Paper server, which lets Bedrock players join a Java server. Geyser works well, but it is an extra layer: if everyone in your group plays on PC, you don't need it.

## Conclusion

Creating a Minecraft server from scratch is an afternoon's work: pick Paper, install Java 25, download the `.jar`, accept the EULA, adjust `server.properties`, open port 25565 and add your friends to the whitelist. From there, start with four plugins and a backup of the world. You don't need the most powerful server or twenty plugins on day one: you need a server that is online, protected and easy for your friends to join. Everything else can be added over time.
