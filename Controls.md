## Luxart Vehicle Control - Default Keys
| Variable / Line # | Control Type  | Default Key | Default Controller | Action | RKM Command |
| :---     |   :---:     |   :---:      |    :---:     |  :--- | :--- |
| open_menu_key          | RKM |  **O** | (N/A) | Open Main Menu (RageUI)  | `/rageui-O` |
| lockout_default_hotkey | RKM | (none) | (N/A) | Lock-out all LVC keybinds  | `/lvclock` |
| tkd_key | STATIC | **H** | **DPAD RIGHT**  | Toggle TKD light if tkd_combokey is depressed |
| tkd_combokey | STATIC | **LEFT-SHIFT** | **A** | Activates tkd_key key |
| `cl_lvc.lua#L117` | STATIC | **~** / **`** | (none) | Unlock / activate radio wheel control (Q) |
| | | | |
| `cl_lvc.lua#L689` | STATIC |  **Q** | **DPAD-LEFT** | Toggle Emergency Lights | 
| `cl_lvc.lua#L689` | STATIC |  **Y** | (none) | Toggle Emergency Lights | 
| `cl_lvc.lua#L709` | STATIC |  **LEFT ALT** | **DPAD-DOWN** | Toggle Primary Siren |
| `cl_lvc.lua#L709` | STATIC |  **,** (comma) | (none) | Toggle Primary Siren | 
| `cl_lvc.lua#L749` | STATIC |  **ARROW UP** | **DPAD-UP** | Toggle Auxiliary Siren |
| | | | |
| `cl_lvc.lua#L801` | STATIC |  **R** | **B** | Cycle Primary Siren _(if siren is on)_ |
| `cl_lvc.lua#L801` | STATIC |  **.** (period) | (none) | Cycle Primary Siren _(if siren is on)_ |
| `cl_lvc.lua#L815` | STATIC |  **R** | **B** | Primary Manual Tone _(if siren is off)_ |
| `cl_lvc.lua#L815:832` | STATIC |  **R+E** | **B+L3** | Secondary Manual Tone _(if siren is off)_ |
| `cl_lvc.lua#L832` | STATIC |  **E** | **L3** | Horn / Airhorn |
| | | | |
| `cl_lvc.lua#L313` | RKM |  **Numrow-1** | (none) | Play 1st Siren Tone | `/_lvc_siren_1` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-2** | (none) | Play 2nd Siren Tone | `/_lvc_siren_2` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-3** | (none) | Play 3rd Siren Tone | `/_lvc_siren_3` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-4** | (none) | Play 4th Siren Tone | `/_lvc_siren_4` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-5** | (none) | Play 5th Siren Tone | `/_lvc_siren_5` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-6** | (none) | Play 6th Siren Tone | `/_lvc_siren_6` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-7** | (none) | Play 7th Siren Tone | `/_lvc_siren_7` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-8** | (none) | Play 8th Siren Tone | `/_lvc_siren_8` |
| `cl_lvc.lua#L313` | RKM |  **Numrow-9** | (none) | Play 9th Siren Tone | `/_lvc_siren_9` |
