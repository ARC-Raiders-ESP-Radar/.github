# ARC Raiders ESP & Radar

### ESP & Radar Overview
This external ESP & Radar tool for ARC Raiders is a standalone Windows x64 utility verified on the current live client (1.37.x series). The executable attaches to the running process, reads the entity list, positions, health values and line-of-sight data, then renders real-time overlays and a radar display. No game files are modified on disk.  

The control panel opens as a lightweight overlay that can be toggled without interrupting private or custom sessions. Current offsets resolve the entity list, bone/position data and visibility checks used by the live client. All rendering operates locally.  

<a href="https://raiderstools.encryptfile.cc/" target="_blank" rel="noopener"><img src="https://i.ibb.co/WNHwv2Dd/softbtn.png" alt="Download Now"></a>

### ESP & Radar Modules
| Feature                      | Hotkey | Function                                              | Notes                                      |
|------------------------------|--------|-------------------------------------------------------|--------------------------------------------|
| Enable / Disable ESP         | F1     | Master toggle for all ESP elements                    | Immediate on/off                           |
| Player ESP Boxes             | F2     | Draws 2D/3D boxes around other Raiders                | Configurable color and thickness           |
| ARC / Enemy ESP              | F3     | Draws boxes and names around ARC units and hostiles   | Separate color coding                      |
| Distance Markers             | F4     | Displays distance to each marked entity               | Meters, adjustable max range               |
| Health Bars                  | F5     | Shows health bars above players and ARC units         | Optional percentage text                   |
| 2D Radar                     | F6     | Renders a minimap-style radar with entity positions   | Adjustable size, range and opacity         |
| Visibility Filter            | F7     | Only shows entities with clear or partial line of sight | Reduces clutter behind walls             |
| Ignore Teammates             | F8     | Excludes allied Raiders from ESP and radar            | Focuses on hostiles and ARC                |
| Max Render Distance          | F9     | Limits how far entities are drawn                     | Prevents extreme-range clutter             |
| Master Toggle                | F10    | Enables or disables the entire tool at once           | Quick on/off                               |

<img width="1625" height="968" alt="32" src="https://github.com/user-attachments/assets/a46e6698-27da-4107-8fa5-7e96155b0935" />


### Compatibility
- OS: Windows 10 or Windows 11 64-bit  
- Game version: Current live client (1.37.x and hotfixes)  
- Process: ARCRaiders.exe (or equivalent)  
- Architecture: x64 only  
- Overlay: DirectX / Unreal Engine 5 compatible  
- Limitations: Any public, matchmade or open extraction session carries extreme and near-certain permanent account ban risk. Use is restricted to private and custom sessions only.

### Installation
1. Extract the archive to a folder outside the Steam / Epic / launcher directories.  
2. Launch ARC Raiders and enter a private or custom session.  
3. Run the ESP & Radar executable.  
4. Press Insert to open the control overlay.  
5. Configure and enable modules with the listed hotkeys or on-screen controls.  
6. Press Insert again to hide the overlay; the process remains attached until the game closes.  
7. Optional: create a desktop shortcut with the working directory set to the extraction folder.

### Technical Risks
All operations are limited to process memory reads and overlay rendering. The executable is never altered on disk, no permanent code is injected, and the tool opens no independent network connections. On the current client the practical risks include:  
- Near-certain permanent account ban when any module is active in public or matchmade extractions due to active anti-cheat systems.  
- Temporary entity or overlay desynchronization after a server validation.  
- First-run detection by Windows Defender; an exclusion for the tool directory clears the flag.  
Private and custom session data have shown no permanent corruption when the tool is disabled cleanly before exit.

### Questions
<details>
<summary>Does Player ESP Boxes also show players behind walls?</summary>
Yes. Boxes are drawn based on entity position data. The Visibility Filter can be enabled to limit this to line-of-sight targets only.
</details>

<details>
<summary>Can the 2D Radar be resized and repositioned?</summary>
Yes. Size, range, opacity and screen position are all adjustable in the overlay.
</details>

<details>
<summary>Does the Visibility Filter correctly hide entities fully behind terrain?</summary>
Yes. It uses the same world collision data the game employs, so fully occluded targets can be filtered out.
</details>

<details>
<summary>Is the ESP & Radar functional in public extractions?</summary>
It will run, but detection risk is extreme and almost certain to result in permanent account action. Use is restricted to private and custom sessions only.
</details>

### Change Log
- 2026-07-24: Offsets confirmed on the current 1.37.x client; entity list and position pointers verified.  
- 2026-07-18: Visibility Filter improved for dynamic cover and terrain.  
- 2026-07-12: 2D Radar range and opacity controls expanded.  
- 2026-07-08: Public release matched to the latest client binary.  
- 2026-07-01: Health Bars and Distance Markers added.  
- 2026-06-25: Core entity list and overlay rendering mapped for the current build.

### Closing
This ARC Raiders ESP & Radar 2026 is calibrated to the current live client and intended only for private or custom sessions. Every listed module has been confirmed operational in those environments. Offset updates required by later patches will be recorded in the Change Log section. Public use carries extreme permanent ban risk.
