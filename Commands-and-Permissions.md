# Commands

| Command                        | Description                                           | Related Permissions                     |
|:-------------------------------|:------------------------------------------------------|:----------------------------------------|
| `/nophantoms reload`           | Toggles phantoms for yourself or the specified player | `pp.reload`                             |
| `/nophantoms get`              | Toggles phantoms for yourself or the specified player | `pp.nophantoms`                         |
| `/nophantoms toggle [player]`  | Toggles phantoms for yourself or the specified player | `pp.nophantoms`, `pp.nophantoms.others` |
| `/nophantoms enable [player]`  | Toggles phantoms for yourself or the specified player | `pp.nophantoms`, `pp.nophantoms.others` |
| `/nophantoms disable [player]` | Toggles phantoms for yourself or the specified player | `pp.nophantoms`, `pp.nophantoms.others` |

# Permissions

| Permission             | Description                                            | Default |
|:-----------------------|:-------------------------------------------------------|:--------|
| `pp.nophantoms`        | Allows the player to use `/nophantoms`                 | `true`  |
| `pp.reload`            | Allows the player to use `/nophantoms reload`          | `op`    |
| `pp.nophantoms.others` | Allows the player to toggle phantoms for other players | `op`    |
| `pp.nophantoms.bypass` | Allows the player to bypass the `/nophantoms` cooldown | `op`    |