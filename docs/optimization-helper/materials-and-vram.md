---
sidebar_label: Tabs, Analysis & Build Tracker
---

# Tabs, Analysis & Build Tracker

**Optimization Helper** is organized into **five tabs** (`Build Tracker`, `Analysis`, `Materials & Textures`, `Finder`, and `Debug`), plus the non-destructive **`OptimizationHelper_On_Build`** component.

---

## Tab 1: Build Tracker

The **Build Tracker** tab automatically records avatar test builds and VRChat uploads so you can measure every framework pass and post-build savings:

- **Summary & Pre-Build vs. Post-Build Delta:** Compares triangles, vertices, skinned meshes, material slots, PhysBones, animator layers, states, and VRAM before and after optimization passes execute.
- **Passes Breakdown:** Chronological and duration-sorted breakdown of every build pass across **NDMF**, **VRCFury**, **Modular Avatar**, **AAO (Avatar Optimizer)**, **d4rk Avatar Optimizer**, and **Toggle Accelerator**. Includes a **Scan Editor.log for Last Build** button to recover the most recent build log anytime.
- **Optimization Tools Panel:** Detects installed third-party optimization components (`AAO Trace And Optimize`, `d4rk Avatar Optimizer`, `LAC Texture Compressor`, `VRCFury Blendshape Optimizer`, `VRCFury Direct Tree Optimizer`, and `Optimization Helper On Build`) with one-click **Add All** / **Get Tool** / **Toggle** controls.
- **Upload Logs (VRAM Subsection):** Captures Play Mode test and VRChat upload bundle sizes alongside compressed Mesh and Texture VRAM breakdowns.
- **Raw Logs & Debug Log:** Inspect full captured pass output and internal tracker diagnostics.

---

## Tab 2: Analysis

The **Analysis** tab provides an immediate breakdown of everything impacting your avatar's frame rate, performance rank, and GPU memory:

### Performance Score & Grade
- Calculates a weighted score and performance grade: `Excellent`, `Good`, `Medium`, `Poor`, `Very Poor`, `Extremely Poor`, `Critically Poor`, or `F---- (FPS Killer)`.
- Features independent checkboxes for **Controllers** and **Components** scoring so you can isolate animator complexity from heavy meshes and PhysBones.

### Avatar Components & Animator Controllers Diagnostics
- Compares triangles, vertices, skinned meshes, material slots, PhysBones, contacts, constraints, lights, audio sources, and particle systems against VRChat PC, Quest Mobile, and **Suggested by KitsuneBa** targets.
- Scans Animator Controllers for total layers, states, sub-state machines, `StateMachineBehaviour` scripts, **Write Defaults** consistency (`ON` vs `OFF`), self-transitions, **AnyState** transitions, and conditions via a sortable per-layer table.

### Mesh & Texture VRAM Breakdown
- **Mesh VRAM:** Displays every mesh on the avatar with vertex count, triangle count, blendshape count, base memory, blendshape memory, and total VRAM in megabytes (MB).
- **Texture VRAM:** Details every texture with its format, resolution, mipmap status, crunch compression state, and GPU memory footprint in megabytes (MB).

---

## Tab 3: Materials & Textures

The **Materials & Textures** tab includes dedicated tools to optimize textures, strip unused material data, and adjust shader settings:

### 1. Texture Optimization
- Scans all textures referenced by avatar materials and animators, automatically enables **Mip Streaming**, and lets you filter by maximum resolution (`32` up to `8192`).
- Batch-configure compression format, texture quality (`None`, `Low`, `Normal`, `High`), and optional **Crunch Compression** (`0` to `100`), with **Lock Textures** to protect face masks, normal maps, or UI icons.

### 2. Material Cleaner (`Clean Textures` vs. `Clear Properties`)
- **Clean Textures:** Safely strips orphaned texture references left behind by previous shaders while keeping float/color/vector data intact.
- **Clear Properties:** Strips all unused serialized textures, floats, vectors, and colors, which is ideal when cleaning materials for **PC → Mobile** conversions.

### 3. Shadow Casting & Distance Fade
- Batch-configure shadow-casting modes across avatar renderers, and set **lilToon** or **Poiyomi** distance fading and darkness levels (`Slightly Dark`, `Balanced Dark`, `Extra Dark`).

### 4. Render Queue & Material Backup
- Batch-adjust material render queues (`Opaque 2000`, `Cutout 2450`, `Transparent 3000`, or custom values), with **One-Click Backup** to duplicate materials into `Assets/Materials/Backup/` before editing.

---

## Tab 4: Finder

The **Finder** tab lets you search and inspect your avatar hierarchy without hunting through armature bone chains:

- **Filter by Component or Bone:** Locate `SkinnedMeshRenderer`, `MeshRenderer`, `VRCPhysBone`, `VRCPhysBoneCollider`, `VRCContactReceiver`, `VRCParentConstraint`, `AudioSource`, `Light`, `ParticleSystem`, and **Bone** pseudo-components.
- **Search, Exact Match & Parent Helpers:** Use **[Exact]** matching for precise name searches, sort by Name / Triangles / Materials / Vertices, and expand selections with **+ From Parent** or **+ From Parent and Children**.

---

## Tab 5: Debug

Provides internal diagnostics, cache/logging controls, and troubleshooting information for Optimization Helper.

---

## On-Build Component (`OptimizationHelper_On_Build`)

Attach **Add Component -> KitsuneBa -> Optimization Helper** directly to your avatar to configure non-destructive build-time actions:

- **Tag Switcher:** Automatically switch GameObject tags between `EditorOnly` and `Untagged` on build (keeping test props hidden in final uploads or un-tagging objects dynamically during build).
- **Component Toggler:** Enable or disable specific components automatically during avatar build.
- **Automated Texture & Material Cleanup:** Toggle **Clean Textures**, **Clear Properties**, or build-time texture compression rules right from the avatar inspector.
