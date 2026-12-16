# CrossHomes 1.1.0 (with licensing system)


## BEFORE building (you as seller)
Open `src/main/java/de/homes/license/LicenseSettings.java` and set:
- **Set homes** with `/sethome` (at your current position)
- **Delete homes** with `/delhome <slot>`
- **Teleport to a home** with `/home <slot>` or via the GUI
- **Open home GUI** with `/home` – all slots as beds (teleport) and wool (set/delete)
- **Cross-server**: Homes are available network-wide (shared database for all servers)
- **Administrators** can view and manage other players' homes (`/homesadmin <player>`)
- **Database**: SQLite (local, no installation) or MariaDB/MySQL (for servers on different machines)
- **License system**: License check against your licensing system (DrakoLicenses) on startup and during operation

## Player commands (Permission `homes.use`)

| Command | Effect |
|---|---|
| `/sethome` | Sets a home in the next free slot (at your position) |
| `/delhome <slot>` | Deletes the home in the given slot |
| `/home` | Opens the home GUI (all your slots) |
| `/home <slot>` | Teleports directly to the home in the slot |

## Admin commands (Permission `homes.admin`)

| Command | Effect |
|---|---|
| `/homesadmin <player>` | Opens the home GUI of another player |
| `/homesadmin reload` | Reloads the config and re-checks the license |
| `/homesadmin license` | Shows license status |
| `/homesadmin license check` | Re-checks the license immediately |

## Additional admin permissions

| Permission | Effect | Default |
|---|---|---|
| `homes.use` | Use homes | `true` |
| `homes.admin` | Access `/homesadmin` | `op` |
| `homes.admin.teleport` | Teleport to other players' homes | `op` |
| `homes.admin.delete` | Delete other players' homes | `op` |
| `homes.bypass.delay` | No 3-second countdown before teleport | `op` |
| `homes.limit.<number>` | Custom home slot limit (e.g. `homes.limit.5`) | – |

## Configuration (`config.yml`)

Important settings:

- `server-name` – Name of this server (must exactly match the BungeeCord/Velocity server name, different on each server)
- `database.type` – `sqlite` (local) or `mariadb` (network)
- `database.file` – Path to the SQLite file (for multiple servers on one machine: same absolute path)
- `max-slots` – Number of slots in the GUI (1–9)
- `default-limit` – Default slot limit per player (without permission)
- `teleport-delay` – Countdown in seconds before teleport (default 3)


## At the customer (config.yml)
For the customer in `config.yml`:
```yaml
license:
  key: "YOUR-LICENSE-KEY"
```
Also all license messages (`license.messages.*`) and in-game messages (`messages.license-*`) are customizable.

## Process
1. Start: Key from config is checked. No key / invalid -> Plugin is disabled before DB or commands are loaded.
2. Server unreachable: Plugin continues in offline mode (adjustable) until `OFFLINE_GRACE_MINUTES` is exceeded.
3. During operation: Re-check every `RECHECK_MINUTES` minutes (async, does not block the server).
4. The license key is shown masked in logs only (`ABCD****WXYZ`).
Without a valid key, the plugin does not start.

## Commands (Permission `homes.admin`)
- `/homesadmin license` shows license status
- `/homesadmin license check` re-checks immediately
- `/homesadmin reload` reloads config and re-checks license

```

## Security notes
- A license check in the plugin can be removed by a determined cracker from the jar. It keeps honest customers honest; for more protection obfuscate the jar.
- `http://` transmits license and API key in cleartext. Put your API behind HTTPS (e.g., Caddy/nginx).
The finished jar is in `target/CrossHomes-1.1.0.jar` and goes into the `plugins` folder of **each** server.

## Database setup

- **SQLite**: No setup required. The file `homes.db` is created automatically in the plugin folder.
- **MariaDB/MySQL**: Create a database and a user, enter the credentials in `config.yml` under `database`.

For multiple servers on **different machines**, use MariaDB and enter the same database name, user, and password on each server. For multiple servers on **one machine**, SQLite with a shared absolute path is sufficient.

## Security

- The license key is shown masked in logs only (`ABCD****WXYZ`).
