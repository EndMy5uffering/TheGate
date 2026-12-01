# The Gate

The Gate is a Stargate-inspired plugin for Minecraft Java Edition servers. Build teleportation gates, dial a destination from a lectern-based Dialing Home Device (DHD), and step through the event horizon to travel. The original plugin also supports BungeeCord. See the [original SpigotMC listing](https://www.spigotmc.org/resources/the-gate.70247/) for screenshots and release details.

## Project status

EndMySuffering, the original creator, no longer maintains this repository. The community is welcome to use, modify, extend, and fork the project, including for projects of their own.

A maintained community fork is available as [The Gate on Modrinth](https://modrinth.com/plugin/thegate).

## Installation

1. Download the original plugin JAR that matches your Minecraft server version. The original SpigotMC listing identifies Minecraft 1.21 as the tested major version. For earlier Minecraft releases, look for the matching `mc1.x` suffix in the [SpigotMC version history](https://www.spigotmc.org/resources/the-gate.70247/history).
2. Place the JAR in your server's `plugins/` directory and restart the server.
3. Run `/gatetools` (or `/gt`) in game with the appropriate permission to open the tools menu. Use `/thegate help` for command help.

## Creating and dialing gates

1. Right-click a block with the **Gate Creator** feather to place a gate. Choose its address manually or generate an unused one.
2. Use the resulting gate crystal on a lectern to link it as the gate's DHD. Repeat these steps to create a destination gate on a compatible network.
3. Open the DHD, select the seven symbols for the destination address, then select the redstone block to connect. Step through the open gate to travel. Select the redstone block again to cancel dialing or close the connection.

To move a DHD, use the Gate Creator in the air near its gate to get another crystal, then use that crystal on the new lectern. Players with the quick-dial permission can select a destination from a list and skip the dialing animation.

## Managing gates

- **Gate Editor (blaze rod)** — Use it on a DHD to customize, lock, repair, or remove that gate. Use it in the air to open network-wide controls for saving, loading, and managing connections.
- **Abydos Cartouche (book)** — Browse available gates and open their individual editors.
- **IDC Transmitter (fire charge)** — Use it near an active outgoing gate to enter the destination's code and open its iris remotely. Gate owners and co-owners can control their own iris from the DHD.
- **Gate networks** — Choose from Global, Milky Way, Pegasus, Universe, and Ida. Gates can dial one another when they share a primary or secondary network. A Global gate can also have a secondary network.

## Credits and license

The Gate was created by **EndMySuffering**, with contributions from **donner2** and **lukas123313**.

This project is free and open source under the [MIT License](LICENSE). Keep the copyright and license notices when distributing copies or substantial portions of the project, including modified versions.
