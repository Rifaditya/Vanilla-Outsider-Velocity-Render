# Velocity Render (Upcoming v1.8.x Draft)

> **Prioritize chunk loading and meshing along your direction of travel.**

In vanilla Minecraft, the client section queue sorts chunk compilation purely by Euclidean distance from the camera, and the server loads chunks in an even ring around each player. During fast Elytra flight or ice-boat travel, terrain behind you receives the same compile priority as terrain straight ahead.

**Velocity Render** adjusts both sides based on your velocity vector:
- **Client Section Sorting**: Hooks vanilla's `SectionTaskDynamicQueue.poll()` (`CompileTaskDynamicQueue` on 1.20.1–26.1.2) to bias compile sorting toward your forward velocity cone.
- **Server Corridor Tickets**: Requests temporary `TicketType.PLAYER_LOADING` forward corridor chunk tickets along a 70/30 blend of movement direction and camera yaw, then clears them when slowing down, changing dimensions, or disconnecting.

**Honest Expectations**: This does not speed up per-chunk world generation, bypass hardware limits, guarantee 20 TPS, or prevent pop-in if you travel faster than your hardware or server can generate chunks. Note also that render engines replacing vanilla's chunk section builder (such as Sodium) bypass vanilla's client section queue hook, while server-side predictive tickets continue working normally.

---

## Core Capabilities (v1.8.x / Multi-Anchor Parity)

### Client-Side Anisotropic Meshing Bias
- Applies a 3D dot-product distance bias (`euclideanDistSqr - 2.0 * dotProduct * leadOffset`) in vanilla's `SectionTaskDynamicQueue.poll()`.
- Uses primitive `volatile` fields updated once per client tick in `ClientVelocityTracker` to avoid per-call object allocation in the queue comparator path.

### Banked Turn Widening (`TurnRateCalculator`)
- Tracks yaw rate with an Exponential Moving Average (`EMA`, alpha `0.60`).
- Expands lateral curve tickets at speeds `>= 0.50 b/t` and yaw rates `>= 4.0 deg/tick` (constrained under load if average MSPT > 25 ms).

### 3D Vertical Pitch Lookahead
- Incorporates vertical `normDy` velocity into client distance biasing and triggers server corridor recalculation after `>= 8` blocks of vertical travel.

### Server-Wide Multi-Player Ticket Budget (`TicketBudgetAllocator`)
- Shares a configurable server-wide ticket budget (`velocityrender:server_ticket_budget`, default `64`) proportionally by flyer speed with a dynamic anti-starvation floor (`4` tickets per active flyer when budget allows, otherwise `max(1, budget / activeFlyers)`).
- Automatically scales lookahead down linearly when server average tick time exceeds `25 ms` (down to a `0.20` factor floor at `45+ ms`).

### Dimension Reach Clamping
- Scales forward corridor reach per dimension (`velocityrender:nether_reach_clamp_pct` default `60`, `velocityrender:default_dense_reach_clamp_pct` default `80`) using `#c:dense_dimensions` / `#velocityrender:dense_dimensions` tags and sparse JSON overrides (`config/velocity-render/dimension_clamps.json`).

### Soft-Reflection Trajectory API (`VelocityTrajectoryAPI`)
- Detects `distanthorizons` or `bobby` at startup without hard dependencies and broadcasts `LODTrajectoryState` focus coordinates to `VelocityTrajectoryAPI` (exposing API/telemetry snapshots without modifying DH or Bobby internals).

### Optional Client Config Screen & F3 Telemetry
- Optional **Mod Menu** + **YACL v3** screen storing defaults in `config/velocity-render.json` and syncing into singleplayer GameRules.
- Optional F3 metric line (`velocityrender:f3_debug`, default `true`) that stays hidden while idle.

---

## Commands (`/velocityrender`, `/vr`)

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/vr help` | All Players | Lists available commands. |
| `/vr status` | All Players | Displays speed, reach, quota, active tickets, MSPT, and trajectory state. |
| `/vr get <rule>` | All Players | Queries current GameRule value. |
| `/vr set <rule> <value>` | Gamemasters (Level 2) | Updates setting in real time. |
| `/vr dimclamp <dim> <pct>` | Gamemasters (Level 2) | Sets reach clamp percentage for a dimension. |
| `/vr dimclamp list \| remove \| reset` | Gamemasters (Level 2) | Manages custom dimension clamp overrides. |
| `/vr reset` | Gamemasters (Level 2) | Restores all settings to defaults. |
| `/vr reload` | Gamemasters (Level 2) | Reloads configuration and dimension clamp overrides. |

---

## Native Dynamic GameRules

- `velocityrender:enabled` (Default: `true`)
- `velocityrender:lead_multiplier` (Default: `100`, min `0`)
- `velocityrender:server_ticket_budget` (Default: `64`, min `1`)
- `velocityrender:min_speed_threshold_pct` (Default: `20` = `0.20 b/t`, min `0`)
- `velocityrender:turn_widening` (Default: `true`)
- `velocityrender:vertical_lookahead` (Default: `true`)
- `velocityrender:nether_reach_clamp_pct` (Default: `60`, min `0`)
- `velocityrender:default_dense_reach_clamp_pct` (Default: `80`, min `0`)
- `velocityrender:lod_trajectory_hooks` (Default: `true`)
- `velocityrender:f3_debug` (Default: `true`)
- `velocityrender:budget_conservation` (Default: `true`) — registered policy toggle exposed via `/gamerule` and `/vr`
- `velocityrender:debug_mode` (Default: `false`)
