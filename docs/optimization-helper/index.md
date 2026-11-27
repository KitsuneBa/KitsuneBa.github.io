---
sidebar_label: Overview & Usage
---

# Optimization Helper

**Optimization Helper** is a unified Unity editor window that inspects your VRChat avatars and Animator Controllers, calculates an accurate performance score, and provides one-click tools to reduce VRAM usage, clean unused material data, and locate heavy hierarchy components.

Whether preparing an avatar for crowded public worlds or optimizing for standalone Quest users, Optimization Helper gives you clear, actionable guidance on where performance is lost and how to recover it.

---

## How It Works

1. In Unity, open the tool from the menu bar:
   **Tools -> KitsuneBa's Tools -> Optimization Helper**
2. Drag and drop one or more **Avatar GameObjects** from your Hierarchy or **Animator Controllers** from your Project window into the **Drag and Drop Avatars or Controllers Here** box at the top.
3. Select between any added avatars or controllers in the list, or attach **OptimizationHelper_On_Build** (**Add Component -> KitsuneBa -> Optimization Helper**) directly to an avatar for automated build-time actions.

---

## Key Features

- **Build Tracker & Optimization Tools:** Tracks every build pass chronologically and by duration across NDMF, VRCFury, Modular Avatar, AAO, and d4rk, compares Pre-Build vs. Post-Build deltas, logs upload & VRAM usage, and offers one-click installation/toggling of compatible avatar optimizers (`AAO Trace And Optimize`, `d4rk Avatar Optimizer`, `LAC Texture Compressor`, `VRCFury Blendshape / Direct Tree Optimizer`, and `Optimization Helper On Build`).
- **Overall Performance Score & Grade:** Evaluates both avatar components and Animator Controllers into a clear grade (from `Excellent` down to `F---- (FPS Killer)`), with independent toggles to isolate component overhead versus controller overhead.
- **PC, Mobile & Suggested Thresholds:** Compares polygons, skinned meshes, material slots, PhysBones, contacts, constraints, lights, and particle systems against standard VRChat limits alongside **Suggested by KitsuneBa** recommended targets.
- **Deep Animator Controller Breakdown:** Counts total layers, states, sub-state machines, transitions, AnyState transitions, conditions, and Write Defaults (`ON` vs `OFF`), with a sortable per-layer table to pinpoint heavy FX layers.
- **One-Click Material & Texture Optimization:** Batch-compress textures (with automatic **Mip Streaming**), clean unused textures or clear unused shader properties for PC → Mobile conversions, configure shadow casting and distance fade on lilToon and Poiyomi shaders, adjust render queues, and create instant material backups.
- **Hierarchy Component & Bone Finder:** Quickly locate components or **Bone** pseudo-components across complex avatar armatures with **[Exact]** filtering and **+ From Parent** / **+ From Parent and Children** selection tools.
- **Exact Mesh & Texture VRAM Footprint:** Calculates GPU memory consumption in megabytes (MB) for every mesh (base + blendshapes) and texture inside the **Analysis** tab.
- **On-Build Component (`OptimizationHelper_On_Build`):** Non-destructively switch object tags (`EditorOnly` / `Untagged`), toggle components on/off, and run texture or material cleanup automatically on build.
