# Getting started

## Install and test the pack

1. Load BeastArmors on **Paper 26.3** using the Java runtime required by that Paper build. Open **vanilla Minecraft Java Edition 26.3** to view the models.
2. Start the server and open `plugins/BeastArmors/config.yml`. Configure HTTP delivery for any clients connecting from another computer.
3. Accept the offered resource pack, then open `/beastarmors menu` with operator permission.
4. Choose an accessory in the Studio, or run `/beastarmors model give backpack 6` and equip the resulting item. Model grants place the item in storage.

Minecraft's pack prompt controls whether the client loads the models. When you need a fresh offer, run `/beastarmors pack send [player]`.

## HTTP delivery

The prepared ZIP is `plugins/BeastArmors/output/BeastArmors-resourcepack.zip`. The plugin hosts the current validated catalog. A published imported catalog takes precedence over the bundled preview pack.

| Setting | Default | Purpose |
| --- | --- | --- |
| `Pack.Enabled` | `true` | Enables the pack host |
| `Pack.Bind` | `127.0.0.1` | The address that listens for downloads |
| `Pack.Port` | `8191` | HTTP port |
| `Pack.PublicUrl` | `http://127.0.0.1:{port}/beastarmors/{sha256}.zip` | URL offered to the Minecraft client |
| `Pack.OfferOnJoin` | `true` | Offers the current pack when a player joins |

For remote players, use a reachable network address and port in `Pack.PublicUrl`. Bind the host to the intended interface and allow the download port through the server's firewall. Keep the `{sha256}` placeholder to give each catalog version its own URL. Use `/beastarmors pack reload` to apply pack-host configuration, then `pack status` and `pack send` as needed.

## Pack upgrades and compatibility

- After a model import, offer the updated pack to players already online.
- An existing validated catalog stays current until an explicit import or rebuild succeeds. Older items using the legacy equipment IDs need a pack that contains those IDs. Back up the current publication before moving a server to the compact catalog.
- BeastArmors is a standalone renderer. Use BeastRPGArmory as a separate replacement when you want its RPG slots and portrait. Test any other pack touching the same core entity shaders, since the client chooses the highest-priority version of each shader.
