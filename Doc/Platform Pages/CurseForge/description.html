<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Language-Java_17%20%7C%2021%20%7C%2025-orange?style=for-the-badge&amp;logo=java" alt="Java 17 | 21 | 25">
  <img src="https://img.shields.io/badge/License-GPLv3-green?style=for-the-badge" alt="License GPLv3">
  <img src="https://img.shields.io/badge/Minecraft-1.20.1%20--%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 1.20.1 - 26.3">
</p>

<h2>Velocity Render</h2>

<blockquote>
  <p><strong>Prioritize chunk loading and meshing along your direction of travel.</strong></p>
</blockquote>

<p>In vanilla Minecraft, the client section queue sorts chunk compilation purely by Euclidean distance from the camera, and the server loads chunks in an even ring around each player. During fast Elytra flight, ice-boat travel, or high-speed movement, chunks behind you compete equally for worker time with chunks directly ahead of you.</p>

<p><strong>Velocity Render</strong> adjusts two targeted parts of that pipeline based on your movement vector:</p>
<ul>
  <li><strong>Client Section Sorting:</strong> On vanilla section compile queues (<code>SectionTaskDynamicQueue</code> / <code>CompileTaskDynamicQueue</code>), forward sections receive a distance reduction bias so they sort ahead of sections behind your trajectory.</li>
  <li><strong>Server Corridor Tickets:</strong> When a player moves at or above the configured speed threshold, the server adds temporary <code>TicketType.PLAYER_LOADING</code> tickets ahead along a blended movement-and-look vector, then removes them once the player slows down, changes dimension, or disconnects.</li>
</ul>

<p>Part of the <strong>Vanilla Outsider Collection</strong>.</p>

<blockquote>
  <p><strong>Scope &amp; Honest Expectations:</strong><br>
  Velocity Render changes queue ordering and pre-requests forward chunk tickets earlier. It does not speed up raw world generation per chunk, bypass CPU or storage limits, guarantee 20 TPS, or prevent chunk pop-in if you travel faster than your hardware or server can generate terrain.</p>
  <p><strong>1 Jar 1 Version Policy &amp; Dependencies (CurseForge Exclusive):</strong><br>
  I build 1 dedicated JAR per Minecraft version (<code>1.20.1</code>, <code>1.21.1</code>, <code>1.21.11</code>, <code>26.1.2</code>, <code>26.2</code>, <code>26.3</code>). Please download the file matching your Minecraft version directly from CurseForge.<br>
  <strong>Required on all anchors:</strong> <strong>Fabric API</strong> and <strong>Dasik Library</strong> (<code>&gt;=1.8.0</code> on MC 26.3 v1.0.0; <code>&gt;=1.9.0</code> on MC 26.1.2 / 26.2 / 26.3 v1.8.5+; <code>&gt;=1.1.0</code> on MC 1.20.1 / 1.21.1 / 1.21.11).<br>
  <strong>Optional on client (1.20.1&ndash;26.2 &amp; 26.3 v1.7.0+):</strong> <strong>Mod Menu</strong> and <strong>YetAnotherConfigLib (YACL v3)</strong> for an in-game settings screen.</p>
</blockquote>

<hr>

<h2>Features</h2>

<h3>Client-Side Anisotropic Meshing Bias</h3>
<ul>
  <li><strong>Forward Dot-Product Sorting:</strong> Hooks vanilla's <code>SectionTaskDynamicQueue.poll()</code> (<code>CompileTaskDynamicQueue</code> on MC 1.20.1&ndash;26.1.2) and reduces apparent squared distance for sections along your travel vector (<code>euclideanDistSqr - 2.0 * dotProduct * leadOffset</code>), while rear sections fall behind in priority.</li>
  <li><strong>Low-Overhead Distance Math:</strong> <code>ClientVelocityTracker</code> updates velocity and caches primitive <code>volatile</code> fields once per client tick, so the queue sorting helper reads primitives without per-call object allocations.</li>
</ul>

<h3>Server-Side Predictive Chunk Tickets</h3>
<ul>
  <li><strong>Blended Direction Vector:</strong> Combines normalized horizontal movement (70%) with camera yaw direction (30%) so steering into a turn shifts upcoming chunk requests ahead of full momentum change.</li>
  <li><strong>Corridor Marching &amp; Lateral Neighbors:</strong> Steps forward along the blended direction vector using <code>TicketType.PLAYER_LOADING</code> tickets. In <code>v1.0.0+26.3</code>, lateral neighbors are added from step 4 onward at speeds &ge; 0.75 b/t (15 m/s). In <code>v1.8.x</code> and MC 1.20.1&ndash;26.2 builds, <code>TurnRateCalculator</code> uses EMA-smoothed yaw rate (&ge; 4 deg/tick at &ge; 0.50 b/t) to widen inner/outer curve chunks.</li>
  <li><strong>MSPT Load Scaling:</strong> If server average tick time exceeds 25 ms, <code>msptFactor</code> linearly scales forward lookahead down toward a 20% factor floor at 45+ ms (while respecting the minimum base cap of 4 chunks) to reduce extra ticket pressure when the server is already busy.</li>
  <li><strong>Clean Ticket Lifecycle:</strong> Forward tickets are removed as soon as a player drops below <code>min_speed_threshold_pct</code>, switches dimensions, disables the rule, or disconnects.</li>
</ul>

<h3>Additional Features in MC 1.20.1&ndash;26.2 &amp; MC 26.3 v1.1.0&ndash;v1.8.5 Builds</h3>
<p>Note: The initial <code>1.0.0+26.3</code> release contains the core systems above. The multi-version builds for MC 1.20.1, 1.21.1, 1.21.11, 26.1.2, and 26.2 (as well as sequential <code>26.3</code> updates) add:</p>
<ul>
  <li><strong>3D Vertical Pitch Lookahead (<code>vertical_lookahead</code>):</strong> Factors vertical velocity into client compile bias and triggers server corridor updates after &ge; 8 blocks of altitude change.</li>
  <li><strong>Multi-Player Ticket Quota Pool (<code>server_ticket_budget</code>):</strong> Shares a server-wide forward ticket budget (default: 64) proportionally across active flyers with a minimum per-player floor (up to 4 tickets each, or <code>max(1, budget / flyers)</code> under heavy contention).</li>
  <li><strong>Dimension Reach Clamps:</strong> Scales forward corridor reach in the Nether (default: 60%) and tagged dense dimensions (<code>#c:dense_dimensions</code> / <code>#velocityrender:dense_dimensions</code>, default: 80%), saved as sparse overrides in <code>config/velocity-render/dimension_clamps.json</code>.</li>
  <li><strong>F3 Telemetry Line (<code>f3_debug</code>):</strong> Displays a compact diagnostic metric line on the F3 overlay only while moving above threshold; stays hidden while stationary.</li>
  <li><strong>Optional Mod Menu &amp; YACL Config Screen:</strong> Lets players edit client defaults via <code>config/velocity-render.json</code> and sync values into singleplayer GameRules without requiring GUI libraries on dedicated servers.</li>
  <li><strong>Soft-Reflection Trajectory Bridge (<code>lod_trajectory_hooks</code>):</strong> Detects <code>distanthorizons</code> or <code>bobby</code> if installed without hard dependencies and publishes trajectory focus snapshots to <code>VelocityTrajectoryAPI</code>. (Note: this exposes trajectory state and telemetry hooks; it does not directly rewrite internal Distant Horizons or Bobby generator queues.)</li>
  <li><strong>Uncapped Stress-Test Bounds:</strong> Removes upper bounds on lead multiplier and ticket budget (minimum 0 / 1), logging a periodic console warning if forward reach exceeds 500 chunks.</li>
</ul>

<h3>Compatibility &amp; Sidedness</h3>
<ul>
  <li><strong>Server-Only (Vanilla Clients Allowed):</strong> Predictive <code>PLAYER_LOADING</code> tickets, MSPT scaling, GameRules, and <code>/vr</code> commands run entirely server-side. Vanilla clients can join without installing the mod.</li>
  <li><strong>Client-Only (Vanilla Servers):</strong> Client velocity tracking and vanilla queue compile sorting work on vanilla or unmodded servers.</li>
  <li><strong>Render Engine Mods Note:</strong> Because client compile sorting targets vanilla's <code>SectionTaskDynamicQueue</code> / <code>CompileTaskDynamicQueue</code>, mods that keep vanilla's section queue are unaffected, whereas render mods that replace vanilla's chunk section builder pipeline (such as Sodium) bypass the client queue mixin on the client side. Server-side predictive chunk loading continues operating normally in either setup.</li>
</ul>

<hr>

<h2>Quick Reference Matrix</h2>

<table>
  <thead>
    <tr>
      <th>Area</th>
      <th>Vanilla Behavior</th>
      <th>Velocity Render Behavior</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Client Section Queue</strong></td>
      <td>Euclidean distance from camera</td>
      <td>Forward velocity dot-product distance bias (vanilla chunk queue)</td>
    </tr>
    <tr>
      <td><strong>Server Chunk Loading</strong></td>
      <td>Radial player view distance only</td>
      <td>Forward corridor <code>PLAYER_LOADING</code> tickets along 70/30 velocity-look vector</td>
    </tr>
    <tr>
      <td><strong>High Server Tick Time</strong></td>
      <td>Unscaled chunk requests</td>
      <td>Scales down lookahead factor linearly when average MSPT &gt; 25 ms</td>
    </tr>
    <tr>
      <td><strong>Multi-Player Flyers (1.3+)</strong></td>
      <td>No shared forward quota</td>
      <td>Speed-weighted share of <code>server_ticket_budget</code> (default 64) with anti-starvation floor</td>
    </tr>
    <tr>
      <td><strong>Dimensions (1.5+)</strong></td>
      <td>Same reach behavior everywhere</td>
      <td>Configurable per-dimension reach clamp percentage via GameRules and tags</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>In-Game Commands (<code>/velocityrender</code>, <code>/vr</code>)</h2>

<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Permission</th>
      <th>Availability</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/vr help</code></td>
      <td>All Players</td>
      <td>All versions</td>
      <td>Lists available <code>/vr</code> subcommands.</td>
    </tr>
    <tr>
      <td><code>/vr status</code></td>
      <td>All Players</td>
      <td>All versions</td>
      <td>Shows current speed (b/t &amp; m/s), reach, active tickets, and server MSPT.</td>
    </tr>
    <tr>
      <td><code>/vr get &lt;rule&gt;</code></td>
      <td>All Players</td>
      <td>All versions</td>
      <td>Reads the current world value of a Velocity Render setting.</td>
    </tr>
    <tr>
      <td><code>/vr set &lt;rule&gt; &lt;value&gt;</code></td>
      <td>Gamemasters (Level 2)</td>
      <td>All versions</td>
      <td>Updates the setting immediately for the current world.</td>
    </tr>
    <tr>
      <td><code>/vr dimclamp &lt;dim&gt; &lt;pct&gt;</code></td>
      <td>Gamemasters (Level 2)</td>
      <td>1.5+ / Backports</td>
      <td>Sets custom forward reach percentage for a dimension ID.</td>
    </tr>
    <tr>
      <td><code>/vr dimclamp list | remove | reset</code></td>
      <td>Gamemasters (Level 2)</td>
      <td>1.5+ / Backports</td>
      <td>Inspects, removes, or resets custom dimension clamp overrides.</td>
    </tr>
    <tr>
      <td><code>/vr reset</code></td>
      <td>Gamemasters (Level 2)</td>
      <td>All versions</td>
      <td>Restores all Velocity Render settings to default values.</td>
    </tr>
    <tr>
      <td><code>/vr reload</code></td>
      <td>Gamemasters (Level 2)</td>
      <td>All versions</td>
      <td>Reloads configuration and dimension clamp overrides (in supported versions).</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Native GameRules &amp; Configuration</h2>

<blockquote>
  <p><strong>Config vs. In-Game GameRules:</strong><br>
  World behavior is controlled per-world via native GameRules (the <strong>Edit Game Rules</strong> screen, <code>/gamerule</code>, or <code>/vr set</code>). On versions with optional Mod Menu / YACL support, <code>config/velocity-render.json</code> stores client defaults and syncs to singleplayer worlds; in <code>1.0.0+26.3</code>, settings live in world GameRules.</p>
</blockquote>

<h3>Core GameRules (All Versions)</h3>
<ul>
  <li><code>velocityrender:enabled</code> (Default: <code>true</code>): Master toggle for client bias and server ticket loading.</li>
  <li><code>velocityrender:lead_multiplier</code> (Default: <code>100</code>): Forward reach scaling in percent (0&ndash;300 in <code>1.0.0+26.3</code>; uncapped <code>min 0</code> in <code>1.8.0+</code> / backports).</li>
  <li><code>velocityrender:min_speed_threshold_pct</code> (Default: <code>20</code> = 0.20 b/t / 4.0 m/s): Minimum speed before forward bias activates (1&ndash;200 in <code>1.0.0+26.3</code>; 0+ in <code>1.8.0+</code> / backports).</li>
  <li><code>velocityrender:budget_conservation</code> (Default: <code>true</code>): Registered configuration GameRule exposed via <code>/gamerule</code> and <code>/vr</code> (automatic MSPT scaling above 25 ms runs unconditionally).</li>
  <li><code>velocityrender:debug_mode</code> (Default: <code>false</code>): Logs periodic speed, MSPT, reach, and ticket counts to the console every 40 ticks while active.</li>
</ul>

<h3>Expanded GameRules (MC 1.20.1&ndash;26.2 &amp; MC 26.3 v1.1.0+)</h3>
<ul>
  <li><code>velocityrender:turn_widening</code> (Default: <code>true</code>): Enables EMA yaw-rate lateral widening on sharp turns.</li>
  <li><code>velocityrender:vertical_lookahead</code> (Default: <code>true</code>): Enables vertical velocity bias and 8-block altitude corridor recalculation.</li>
  <li><code>velocityrender:server_ticket_budget</code> (Default: <code>64</code>): Total server-wide forward ticket budget split across active flyers.</li>
  <li><code>velocityrender:f3_debug</code> (Default: <code>true</code>): Shows compact Velocity Render metrics in the F3 screen when active.</li>
  <li><code>velocityrender:nether_reach_clamp_pct</code> (Default: <code>60</code>): Forward reach scale percentage in <code>minecraft:the_nether</code> (0 disables forward corridor tickets).</li>
  <li><code>velocityrender:default_dense_reach_clamp_pct</code> (Default: <code>80</code>): Forward reach scale percentage in dimensions tagged <code>#c:dense_dimensions</code> or <code>#velocityrender:dense_dimensions</code>.</li>
  <li><code>velocityrender:lod_trajectory_hooks</code> (Default: <code>true</code>): Broadcasts lookahead trajectory state via <code>VelocityTrajectoryAPI</code> when soft-detected LOD mods are present.</li>
</ul>

<hr>

<h2>How-To &amp; Quick Setup</h2>

<ol>
  <li><strong>Install Required Mods:</strong> Place <strong>Fabric API</strong>, <strong>Dasik Library</strong> (check matching minimum version for your Minecraft version), and the matching <strong>Velocity Render</strong> JAR in your <code>mods</code> folder.</li>
  <li><strong>Verify Active State In-Game:</strong> While moving fast (e.g., flying with Elytra or riding an ice boat), run <code>/vr status</code> to check your speed, active forward reach, ticket count, and current server MSPT.</li>
  <li><strong>Tune for Your Hardware:</strong>
    <ul>
      <li>To scale lookahead further on strong hardware: <code>/vr set lead_multiplier 150</code></li>
      <li>To raise or lower multi-player server ticket limits (v1.3+ / backports): <code>/vr set server_ticket_budget 64</code></li>
      <li>To reduce or disable lookahead in heavy dimensions (v1.5+ / backports): <code>/vr dimclamp minecraft:the_nether 50</code></li>
    </ul>
  </li>
</ol>

<hr>

<h2>Support</h2>

<p>If you enjoy the <strong>Vanilla Outsider</strong> collection and want to support ongoing development:</p>

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

<blockquote>
  <p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you prefer supporting without PayPal or Ko-fi.</p>
</blockquote>

<hr>

<h2>Credits, Links &amp; Permissions</h2>

<table>
  <thead>
    <tr>
      <th>Item</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td>GNU GPLv3</td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/velocity-render/">Official Studio Docs</a> (Main) | <a href="https://github.com/Rifaditya/Vanilla-Outsider-Velocity-Render/wiki">GitHub Wiki</a></td>
    </tr>
    <tr>
      <td><strong>Source &amp; Issues</strong></td>
      <td><a href="https://github.com/Rifaditya/Vanilla-Outsider-Velocity-Render">GitHub Repository</a> | <a href="https://github.com/Rifaditya/Vanilla-Outsider-Velocity-Render/issues">Issue Tracker</a></td>
    </tr>
  </tbody>
</table>

<blockquote>
  <p><strong>Modpack Permissions &amp; Distribution:</strong><br>
  You are welcome to include this mod in any modpack, provided the mod file is downloaded from its official <strong>CurseForge</strong> distribution page. Re-uploading, mirroring, or redistributing the compiled mod JAR to unauthorized third-party sites is not permitted.</p>
  <p><strong>License &amp; Fork Guidelines:</strong><br>
  Licensed under <strong>GNU GPLv3</strong>. You are welcome to read, learn from, and fork the source code for genuine modifications or community ports under GPLv3 with attribution. Zero-change 1:1 re-uploads under another project name are not permitted.</p>
</blockquote>

<hr>

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Vanilla Outsider Collection</em>
</p>
