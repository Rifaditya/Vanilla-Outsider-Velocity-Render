<p align="center">
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.3-brightgreen?style=for-the-badge" alt="Minecraft 26.3">
</p>

# Velocity Render

> **"Prioritize chunk loading and meshing along your direction of travel."**

In vanilla Minecraft, the client section queue sorts chunk compilation purely by Euclidean distance from the camera, and the server loads chunks in an even ring around each player. During fast Elytra flight, ice-boat travel, or high-speed movement, chunks behind you compete equally for worker time with chunks directly ahead of you.

**Velocity Render** adjusts two targeted parts of that pipeline based on your movement vector:
- **Client Section Sorting:** On vanilla's `SectionTaskDynamicQueue`, forward sections receive a distance reduction bias so they sort ahead of sections behind your trajectory.
- **Server Corridor Tickets:** When a player moves at or above the configured speed threshold, the server adds temporary `TicketType.PLAYER_LOADING` tickets ahead along a blended movement-and-look vector, then removes them once the player slows down, changes dimension, or disconnects.

Part of the **Vanilla Outsider Collection**.

> **Scope & Honest Expectations (`1.0.0+26.3`):**
> Velocity Render changes queue ordering and pre-requests forward chunk tickets earlier. It does not speed up raw world generation per chunk, bypass CPU or storage limits, guarantee 20 TPS, or prevent chunk pop-in if you travel faster than your hardware or server can generate terrain.
> Currently published on **CurseForge** for **Minecraft 26.3** (Fabric), requiring **Fabric API** and **Dasik Library** (`>=1.8.0`).

---

## Features (`1.0.0+26.3`)

### Client-Side Anisotropic Meshing Bias
- **Forward Dot-Product Sorting:** Hooks vanilla's `SectionTaskDynamicQueue.poll()` and reduces apparent squared distance for sections along your travel vector (`euclideanDistSqr - 2.0 * dotProduct * leadOffset`), while rear sections fall behind in priority.
- **Low-Overhead Distance Math:** `ClientVelocityTracker` updates velocity and caches primitive `volatile` fields once per client tick, avoiding per-call object allocations in the queue comparator.

### Server-Side Predictive Chunk Tickets
- **Blended Direction Vector:** Combines normalized horizontal movement (70%) with camera yaw direction (30%) so steering into a turn shifts upcoming chunk requests ahead of full momentum change.
- **Corridor Marching & Lateral Neighbors:** Steps forward along the blended direction vector using `TicketType.PLAYER_LOADING` tickets, adding lateral neighbors from step 4 onward at speeds >= 0.75 b/t (15 m/s).
- **MSPT Load Scaling:** If server average tick time exceeds 25 ms, `msptFactor` linearly scales forward lookahead down toward a 20% factor floor at 45+ ms (while respecting the minimum base cap of 4 chunks) to reduce extra ticket pressure under load.
- **Clean Ticket Lifecycle:** Forward tickets are removed as soon as a player drops below `min_speed_threshold_pct`, switches dimensions, disables the rule, or disconnects.

### Compatibility & Sidedness
- **Server-Only (Vanilla Clients Allowed):** Predictive `PLAYER_LOADING` tickets, MSPT scaling, GameRules, and `/vr` commands run entirely server-side. Vanilla clients can join without installing the mod.
- **Client-Only (Vanilla Servers):** Client velocity tracking and vanilla queue compile sorting work on vanilla or unmodded servers.
- **Render Engine Mods Note:** Mods that replace vanilla's chunk section builder pipeline (such as Sodium) bypass the client queue mixin on the client side, while server-side predictive chunk loading continues operating normally.

---

## In-Game Commands (`/velocityrender`, `/vr`)

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/vr help` | `0` (All Players) | Displays available commands and syntax. |
| `/vr status` | `2` (OP) | Shows active velocity render state and current GameRule values. |
| `/vr get <rule>` | `2` (OP) | Queries the current value of a Velocity Render GameRule. |
| `/vr set <rule> <value>` | `2` (OP) | Updates a Velocity Render GameRule at runtime. |
| `/vr reset` | `2` (OP) | Resets all Velocity Render GameRules back to defaults. |

---

## Native GameRules (`1.0.0+26.3`)

| GameRule | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `velocity_render:enabled` | Boolean | `true` | `true` / `false` | Master toggle for client meshing bias and server forward tickets. |
| `velocity_render:lead_multiplier` | Integer | `100` | `0` – `300` | Percentage scaling for forward lookahead distance. |
| `velocity_render:min_speed_threshold_pct` | Integer | `100` | `1` – `200` | Minimum movement speed percentage required before activating forward prediction. |
| `velocity_render:budget_conservation` | Boolean | `true` | `true` / `false` | Enables MSPT-aware forward lookahead throttling when tick times exceed 25 ms. |
| `velocity_render:debug_mode` | Boolean | `false` | `true` / `false` | Enables per-tick diagnostic logging when triggered. |

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Property | Value |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Vanilla Outsider Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/velocity-render/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on CurseForge, provided the mod file is referenced through official CurseForge distribution. Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites is prohibited.<br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> Licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or ports must credit Dasik (Rifaditya), stay under **DSRL v1.0**, and use a distinct name/ID/icon. Zero-change re-uploads are not permitted.

<p align="center"><strong>Made for the Minecraft community</strong><br><em>Part of the Vanilla Outsider Collection</em></p>
