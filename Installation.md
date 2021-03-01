## Resource Installation
Installing for the first time: 
1. Download the latest ~~stable~~ pre-release from [releases](https://github.com/TrevorBarns/luxart-vehicle-control/releases)
2. Copy `RageUI` folder from 'dependencies' folder to desired resources folder.
4. Copy `lux_vehcontrol_full` folder to desired resources folder. 
5. Add `ensure lux_vehcontrol_full` to server.cfg.
6. Installation Complete: move on to [Setup & Configuration](https://github.com/TrevorBarns/luxart-vehicle-control/wiki/Setup-&-Configuration)✅ 

***
Updating from a version prior to 3.2.0:
1. Download the latest ~~stable~~ pre-release from [releases](https://github.com/TrevorBarns/luxart-vehicle-control/releases)
2. Copy `RageUI` folder from 'dependencies' folder to desired resources folder.
4. Create a new resource folder OR backup your existing resource, we'll use it later.
5. Copy `lux_vehcontrol_full` to desired resources folder. 
6. Open `SETTINGS.lua` from both old version and new version. Consolidate by migrating existing settings to new SETTINGS.lua, careful not to override anything other than setting states.
7. Open `VEHICLES.lua` (old) and `SIRENS.lua` (new).
8. Transfer existing tone names from tone_names table in VEHICLES.lua to SIRENS table located in SIRENS.lua.    
`tone_table = { "CustomA", "CustomB", ..., "CustomZ" }` -> `SIRENS = { { Name = "CustomA", String = "...", Ref = 0 }, ...`
9. Transfer existing tone assignments from VEHICLES table in VEHICLES.lua to SIREN_ASSIGNMENTS table in SIRENS.lua.
    ```
    VEHICLES = {                                         -->     SIREN_ASSIGNMENTS = {
    ['DEFAULT'] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 },     -->     ['DEFAULT'] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 }, 
    ['FIRETRUK'] = { 12, 13, 14, 11 },                   -->     ['FIRETRUK'] = { 12, 13, 14, 11 }, 
    ['AMBULAN'] = { 1, 2, 3, 4, 11 },                    -->     ['AMBULAN'] = { 1, 2, 3, 4, 11 }, 
    ['LGUARD'] = { 1, 2, 3, 4, 11 },                     -->     ['LGUARD'] = { 1, 2, 3, 4, 11 },
    ['someCustomModel'] = { 1, 2, 3, 4, 11 },            -->     ['someCustomModel'] = { 1, 2, 3, 4, 11 },
    }                                                    -->     }
    ```
