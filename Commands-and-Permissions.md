# Commands

| Command                        | Description                                            | Related Permissions                     |
|:-------------------------------|:-------------------------------------------------------|:----------------------------------------|
| `/nophantoms reload`           | Reloads the plugin                                     | `pp.reload`                             |
| `/nophantoms get [player]`     | Get the phantom status of yourself or another player   | `pp.nophantoms`, `pp.nophantoms.others` |
| `/nophantoms toggle [player]`  | Toggles phantoms for yourself or another player        | `pp.nophantoms`, `pp.nophantoms.others` |
| `/nophantoms enable [player]`  | Enables phantoms for yourself or the specified player  | `pp.nophantoms`, `pp.nophantoms.others` |
| `/nophantoms disable [player]` | Disables phantoms for yourself or the specified player | `pp.nophantoms`, `pp.nophantoms.others` |

# Permissions

| Permission             | Description                                            | Default |
|:-----------------------|:-------------------------------------------------------|:--------|
| `pp.nophantoms`        | Allows the player to use `/nophantoms`                 | `true`  |
| `pp.reload`            | Allows the player to use `/nophantoms reload`          | `op`    |
| `pp.nophantoms.others` | Allows the player to toggle phantoms for other players | `op`    |
| `pp.nophantoms.bypass` | Allows the player to bypass the `/nophantoms` cooldown | `op`    |