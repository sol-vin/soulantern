# CARBON CHANGELOG
## [0.1.21] - 2026-12-17
### 🐛 Bug Fixes
- ✓ **[CI]** fix PowerShell block closing brace in Windows release staging ([`20e7e93`](https://github.com/sol-vin/soulantern/commit/20e7e93))

### 🛠️ Chores & Tooling
- • **[DEPS]** upgrade lapis to v0.6.0 on 4.8-rc1 ([`df318e3`](https://github.com/sol-vin/soulantern/commit/df318e3))
- • **[DEPS,SAFETY]** upgrade to Lapis 4.8-stable (v0.7.16 / DeadPointerArmor) and bump to v0.1.20 ([`9d14612`](https://github.com/sol-vin/soulantern/commit/9d14612))

---
## [0.1.20] - 2026-12-17
### 🐛 Bug Fixes
- ✓ **[CI]** fix PowerShell block closing brace in Windows release staging ([`20e7e93`](https://github.com/sol-vin/soulantern/commit/20e7e93))

### 🛠️ Chores & Tooling
- • **[DEPS]** upgrade lapis to v0.6.0 on 4.8-rc1 ([`df318e3`](https://github.com/sol-vin/soulantern/commit/df318e3))

---
## [0.1.19] - 2026-11-27
### 🐛 Bug Fixes
- ✓ **[CI]** fix PowerShell syntax in Windows release deliverable staging step

---
## [0.1.18] - 2026-11-27
### 🛠️ Chores & Tooling
- • **[DEPS]** upgrade Lapis to v0.6.0 on Godot 4.8-rc1

---
## [0.1.17] - 2026-11-04
### 🐛 Bug Fixes
- ✓ resolve fireball projectile firing, 360-degree dash aiming, standalone PCK bundling, and fullscreen mode ([`7d1fa9e`](https://github.com/sol-vin/soulantern/commit/7d1fa9e))

### 🛠️ Chores & Tooling
- • **[DEPS]** upgrade Lapis and Godot target to 4.8-beta1 (v0.1.11) ([`802dac0`](https://github.com/sol-vin/soulantern/commit/802dac0))
- • **[DEPS]** upgrade Lapis to Godot 4.8-beta2 ([`6373246`](https://github.com/sol-vin/soulantern/commit/6373246))

---
## [0.1.16] - 2026-11-04
### 🐛 Bug Fixes
- ✓ resolve fireball projectile firing, 360-degree dash aiming, standalone PCK bundling, and fullscreen mode ([`7d1fa9e`](https://github.com/sol-vin/soulantern/commit/7d1fa9e))

### 🛠️ Chores & Tooling
- • **[DEPS]** upgrade Lapis and Godot target to 4.8-beta1 (v0.1.11) ([`802dac0`](https://github.com/sol-vin/soulantern/commit/802dac0))

---
## [0.1.15] - 2026-10-28
### 🐛 Bug Fixes
- ✓ resolve fireball projectile firing, 360-degree dash aiming, standalone PCK bundling, and fullscreen mode ([`7d1fa9e`](https://github.com/sol-vin/soulantern/commit/7d1fa9e))

---
## [0.1.14] - 2026-10-13
---
## [0.1.13] - 2026-10-12
---
## [0.1.12] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))
- ✓ **[RELEASE]** automate game packaging with embedded PCK executable and deliverable publishing ([`68381ec`](https://github.com/sol-vin/soulantern/commit/68381ec))
- ✓ **[CI]** add lib/.gdignore to prevent Godot scan hang and ensure standalone exe packaging ([`dce5a4a`](https://github.com/sol-vin/soulantern/commit/dce5a4a))
- ✓ **[RELEASE]** enforce true Godot engine binary selection and add boot verification smoke tests ([`1528b5e`](https://github.com/sol-vin/soulantern/commit/1528b5e))
- ✓ restore fullscreen mode, directional air dash, projectile firing, and clean release packaging ([`e3d779f`](https://github.com/sol-vin/soulantern/commit/e3d779f))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))
- • wait synchronously for Windows smoke test execution using Start-Process ([`057ceaf`](https://github.com/sol-vin/soulantern/commit/057ceaf))

---
## [0.1.11] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))
- ✓ **[RELEASE]** automate game packaging with embedded PCK executable and deliverable publishing ([`68381ec`](https://github.com/sol-vin/soulantern/commit/68381ec))
- ✓ **[CI]** add lib/.gdignore to prevent Godot scan hang and ensure standalone exe packaging ([`dce5a4a`](https://github.com/sol-vin/soulantern/commit/dce5a4a))
- ✓ **[RELEASE]** enforce true Godot engine binary selection and add boot verification smoke tests ([`1528b5e`](https://github.com/sol-vin/soulantern/commit/1528b5e))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))
- • wait synchronously for Windows smoke test execution using Start-Process ([`057ceaf`](https://github.com/sol-vin/soulantern/commit/057ceaf))

---
## [0.1.10] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))
- ✓ **[RELEASE]** automate game packaging with embedded PCK executable and deliverable publishing ([`68381ec`](https://github.com/sol-vin/soulantern/commit/68381ec))
- ✓ **[CI]** add lib/.gdignore to prevent Godot scan hang and ensure standalone exe packaging ([`dce5a4a`](https://github.com/sol-vin/soulantern/commit/dce5a4a))
- ✓ **[RELEASE]** enforce true Godot engine binary selection and add boot verification smoke tests ([`1528b5e`](https://github.com/sol-vin/soulantern/commit/1528b5e))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.9] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))
- ✓ **[RELEASE]** automate game packaging with embedded PCK executable and deliverable publishing ([`68381ec`](https://github.com/sol-vin/soulantern/commit/68381ec))
- ✓ **[CI]** add lib/.gdignore to prevent Godot scan hang and ensure standalone exe packaging ([`dce5a4a`](https://github.com/sol-vin/soulantern/commit/dce5a4a))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.8] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))
- ✓ **[RELEASE]** automate game packaging with embedded PCK executable and deliverable publishing ([`68381ec`](https://github.com/sol-vin/soulantern/commit/68381ec))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.7] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))
- ✓ **[GAMEPLAY]** prevent lantern Control from consuming mouse input, fix null-safe weapon pickup, and clean onready syntax ([`979ac69`](https://github.com/sol-vin/soulantern/commit/979ac69))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.6] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.5] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

---
## [0.1.0] - 2026-10-12
### ✨ Features & Improvements
- ✦ **[SOULANTERN]** modernize gameplay nodes, eliminate godot_helpers, and fix mouse look ([`518316a`](https://github.com/sol-vin/soulantern/commit/518316a))

### 🐛 Bug Fixes
- ✓ **[FGD]** dereference default func_godot_fgd and reference soulantern_fgd everywhere ([`43da097`](https://github.com/sol-vin/soulantern/commit/43da097))

### 🛠️ Chores & Tooling
- ✦ modernize game code with Lapis extras, signal piping, and node macros ([`676b553`](https://github.com/sol-vin/soulantern/commit/676b553))
- • Fix duplicate UID collision, remove unused goldsrc addon, and streamline TriggerTextLabel ([`7d8c36a`](https://github.com/sol-vin/soulantern/commit/7d8c36a))

