<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.3-brightgreen?style=for-the-badge" alt="Minecraft 26.3">
</p>
<h2>Velocity Render</h2>
<blockquote><p><strong>"Prioritize chunk loading and meshing along your direction of travel."</strong></p></blockquote>
<p>In vanilla Minecraft, the client section queue sorts chunk compilation purely by Euclidean distance from the camera, and the server loads chunks in an even ring around each player. During fast Elytra flight, ice-boat travel, or high-speed movement, chunks behind you compete equally for worker time with chunks directly ahead of you.</p>
<p><strong>Velocity Render</strong> adjusts two targeted parts of that pipeline based on your movement vector:</p>
<ul>
  <li><strong>Client Section Sorting:</strong> On vanilla's <code>SectionTaskDynamicQueue</code>, forward sections receive a distance reduction bias so they sort ahead of sections behind your trajectory.</li>
  <li><strong>Server Corridor Tickets:</strong> When a player moves at or above the configured speed threshold, the server adds temporary <code>TicketType.PLAYER_LOADING</code> tickets ahead along a blended movement-and-look vector, then removes them once the player slows down, changes dimension, or disconnects.</li>
</ul>
<p>Part of the <strong>Vanilla Outsider Collection</strong>.</p>
<blockquote><p><strong>Scope &amp; Honest Expectations (<code>1.0.0+26.3</code>):</strong> Velocity Render changes queue ordering and pre-requests forward chunk tickets earlier. It does not speed up raw world generation per chunk, bypass CPU or storage limits, guarantee 20 TPS, or prevent chunk pop-in if you travel faster than your hardware or server can generate terrain. Currently published on <strong>CurseForge</strong> for <strong>Minecraft 26.3</strong> (Fabric), requiring <strong>Fabric API</strong> and <strong>Dasik Library</strong> (<code>>=1.8.0</code>).</p></blockquote>
<hr>
<h2>Features (<code>1.0.0+26.3</code>)</h2>
<h3>Client-Side Anisotropic Meshing Bias</h3>
<ul>
  <li><strong>Forward Dot-Product Sorting:</strong> Hooks vanilla's <code>SectionTaskDynamicQueue.poll()</code> and reduces apparent squared distance for sections along your travel vector (<code>euclideanDistSqr - 2.0 <em> dotProduct </em> leadOffset</code>), while rear sections fall behind in priority.</li>
  <li><strong>Low-Overhead Distance Math:</strong> <code>ClientVelocityTracker</code> updates velocity and caches primitive <code>volatile</code> fields once per client tick, avoiding per-call object allocations in the queue comparator.</li>
</ul>
<h3>Server-Side Predictive Chunk Tickets</h3>
<ul>
  <li><strong>Blended Direction Vector:</strong> Combines normalized horizontal movement (70%) with camera yaw direction (30%) so steering into a turn shifts upcoming chunk requests ahead of full momentum change.</li>
  <li><strong>Corridor Marching &amp; Lateral Neighbors:</strong> Steps forward along the blended direction vector using <code>TicketType.PLAYER_LOADING</code> tickets, adding lateral neighbors from step 4 onward at speeds >= 0.75 b/t (15 m/s).</li>
  <li><strong>MSPT Load Scaling:</strong> If server average tick time exceeds 25 ms, <code>msptFactor</code> linearly scales forward lookahead down toward a 20% factor floor at 45+ ms (while respecting the minimum base cap of 4 chunks) to reduce extra ticket pressure under load.</li>
  <li><strong>Clean Ticket Lifecycle:</strong> Forward tickets are removed as soon as a player drops below <code>min_speed_threshold_pct</code>, switches dimensions, disables the rule, or disconnects.</li>
</ul>
<h3>Compatibility &amp; Sidedness</h3>
<ul>
  <li><strong>Server-Only (Vanilla Clients Allowed):</strong> Predictive <code>PLAYER_LOADING</code> tickets, MSPT scaling, GameRules, and <code>/vr</code> commands run entirely server-side. Vanilla clients can join without installing the mod.</li>
  <li><strong>Client-Only (Vanilla Servers):</strong> Client velocity tracking and vanilla queue compile sorting work on vanilla or unmodded servers.</li>
  <li><strong>Render Engine Mods Note:</strong> Mods that replace vanilla's chunk section builder pipeline (such as Sodium) bypass the client queue mixin on the client side, while server-side predictive chunk loading continues operating normally.</li>
</ul>
<hr>
<h2>In-Game Commands (<code>/velocityrender</code>, <code>/vr</code>)</h2>
<table>
  <thead>
    <tr>
      <th>Command</th>
      <th>Permission</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>/vr help</code></td>
      <td><code>0</code> (All Players)</td>
      <td>Displays available commands and syntax.</td>
    </tr>
    <tr>
      <td><code>/vr status</code></td>
      <td><code>2</code> (OP)</td>
      <td>Shows active velocity render state and current GameRule values.</td>
    </tr>
    <tr>
      <td><code>/vr get <rule></code></td>
      <td><code>2</code> (OP)</td>
      <td>Queries the current value of a Velocity Render GameRule.</td>
    </tr>
    <tr>
      <td><code>/vr set <rule> <value></code></td>
      <td><code>2</code> (OP)</td>
      <td>Updates a Velocity Render GameRule at runtime.</td>
    </tr>
    <tr>
      <td><code>/vr reset</code></td>
      <td><code>2</code> (OP)</td>
      <td>Resets all Velocity Render GameRules back to defaults.</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Native GameRules (<code>1.0.0+26.3</code>)</h2>
<table>
  <thead>
    <tr>
      <th>GameRule</th>
      <th>Type</th>
      <th>Default</th>
      <th>Range</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>velocity_render:enabled</code></td>
      <td>Boolean</td>
      <td><code>true</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Master toggle for client meshing bias and server forward tickets.</td>
    </tr>
    <tr>
      <td><code>velocity_render:lead_multiplier</code></td>
      <td>Integer</td>
      <td><code>100</code></td>
      <td><code>0</code> – <code>300</code></td>
      <td>Percentage scaling for forward lookahead distance.</td>
    </tr>
    <tr>
      <td><code>velocity_render:min_speed_threshold_pct</code></td>
      <td>Integer</td>
      <td><code>100</code></td>
      <td><code>1</code> – <code>200</code></td>
      <td>Minimum movement speed percentage required before activating forward prediction.</td>
    </tr>
    <tr>
      <td><code>velocity_render:budget_conservation</code></td>
      <td>Boolean</td>
      <td><code>true</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Enables MSPT-aware forward lookahead throttling when tick times exceed 25 ms.</td>
    </tr>
    <tr>
      <td><code>velocity_render:debug_mode</code></td>
      <td>Boolean</td>
      <td><code>false</code></td>
      <td><code>true</code> / <code>false</code></td>
      <td>Enables per-tick diagnostic logging when triggered.</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Property</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Vanilla Outsider Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/velocity-render/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on CurseForge, provided the mod file is referenced through official CurseForge distribution. Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites is prohibited.<br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> Licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or ports must credit Dasik (Rifaditya), stay under <strong>DSRL v1.0</strong>, and use a distinct name/ID/icon. Zero-change re-uploads are not permitted.</p></blockquote>
<p align="center"><strong>Made for the Minecraft community</strong><br><em>Part of the Vanilla Outsider Collection</em></p>