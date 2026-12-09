# 🎛️ Master Release Queue: Vanilla Outsider — Velocity Render

> **Mod Project Master Ground-Truth Document**  
> *Last Synchronized: 2026-12-09*  
> **Modrinth**: Deleted (`bfvgClpI` removed) | **CurseForge ID**: `1742373` (`vo-velocity-render`, `Active — CurseForge-Only`) | **Lead SemVer**: `1.8.6`

---

## 📊 Multi-Version Release Matrix & Queue Status

| Target MC | Generational Era | Live on Platforms | Next Queued Version | Status & Cadence Action | Feature Highlights / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MC 26.4** | Modern Snapshot Lead | None | `1.8.6+26.4-snapshot-5` | ⏸️ **Unreleased Snapshot Preview** | Minecraft 26.4 Modular Debug API adaptation. Purged legacy `DebugScreenOverlayMixin`, registered native `VelocityRenderDebugEntry` into `BuiltInClientRegistries.DEBUG_SCREEN_ENTRY` with default `IN_OVERLAY` wiring. 5-pillar test harness passing (81/81). |
| **MC 26.3** | Modern Lead | CurseForge: `1.0.0+26.3`<br>Modrinth: *(Deleted)* | `1.1.0+26.3` (queued through `1.8.5+26.3`) | **Active (CurseForge-Only, Thursday)** | Configured as CurseForge-only (`BL-HUB-036`); updated CurseForge HTML pasted live and deleted Modrinth project cleared (`BL-VR-026`). Sequential Thursday rollout on CurseForge continues with `1.1.0+26.3` (once global pause lifts). |
| **MC 26.2** | Modern Sovereign | None | `1.8.5+26.2` | ⏸️ **Pending Release** | Modern sovereign anchor port; full feature parity, 5-pillar test harness. |
| **MC 26.1.2** | Modern Sovereign | None | `1.8.5+26.1.2` | ⏸️ **Pending Release** | Modern sovereign anchor port; CompileTaskDynamicQueue hook adaptation, 5-pillar test harness. |
| **MC 1.21.11** | Generational Anchor | None | `1.0.0+1.21.11` | ⏸️ **Pending Release** | Generational anchor port; CompileTaskDynamicQueue hook adaptation, 5-pillar test harness. |
| **MC 1.21.1** | Generational Anchor | None | `1.0.0+1.21.1` | ⏸️ **Pending Release** | Generational anchor port; SectionRenderDispatcher distance bias hook adaptation, 5-pillar test harness. |
| **MC 1.20.1** | Legacy Anchor | None | `1.0.0+1.20.1` | ⏸️ **Pending Release** | Legacy anchor port; ChunkRenderDispatcher distance bias hook adaptation, Java 17, 5-pillar test harness. |

---

## 🏛️ Project Operating Rules & Architectural Invariants

1. **1 Jar 1 Version Policy**:
   - Each targeted Minecraft version anchor maintains its own isolated subproject directory (`Velocity Render v26.3/`).
2. **Universal 1 Step = 1 SemVer Bump Law**:
   - Every applicable roadmap step increments SemVer.
