# Commands

Use `/beastarmors`. Administration commands require `beastarmors.admin`, granted to operators by default. Recipients can wear or use granted models with the client pack loaded.

| Command | Action |
| --- | --- |
| `/beastarmors menu` | Open the armor Studio |
| `/beastarmors armor <type> [player]` | Give a full set, subject to available storage |
| `/beastarmors style <type>` | Style a compatible held piece |
| `/beastarmors model list` | Inspect configured models |
| `/beastarmors model new <entry> <part> [format]` | Create a template and reserve a model identity |
| `/beastarmors model inspect <filename>` | Read model identity and attachment information |
| `/beastarmors model import <entry>` | Validate and publish an updated catalog |
| `/beastarmors model give <entry> [player]` | Give the configured model to a player |
| `/beastarmors model give <part> <design> [player]` | Give a model using its category and design number |
| `/beastarmors pack` | Export the current validated resource pack |
| `/beastarmors pack send [player]` | Offer the current resource pack |
| `/beastarmors pack status [player]` | Check pack delivery |
| `/beastarmors pack reload` | Reload pack-host settings and prepare the current publication |

Console grants require a target player. In game, give commands target yourself when you omit the player. Models are granted to storage so the recipient chooses when to equip them.
