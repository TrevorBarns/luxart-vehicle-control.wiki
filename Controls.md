### Table Guide:
**Variable / Line #:** Outlines where the control can be changed, a variable name means it would be located in SETTINGS.lua, otherwise it outlines a file and line number (as of v3.2.0 these may be out of date later).

**Control Type:** 
* **STATIC** uses hardcoded keys using CFX natives [IsControlJustPressed](https://runtime.fivem.net/doc/natives/?_0x580417101DDB492F) (or similar) these are not changeable by end user. 
* **RKM** (Registered Key Mapping) uses CFX native [RegisterKeyMapping](https://runtime.fivem.net/doc/natives/?_0xD7664FD1) which can have default keys set by developer, and end user customization in GTA V Settings, at the _cost of controller support_, and more difficult to implement combo key.
  * How RKMs work: [Using The New Console Key Bindings - FiveM Cook Book](https://cookbook.fivem.net/2020/01/06/using-the-new-console-key-bindings/)
  * List of possible RKM keys: https://pastebin.com/u9ewvWWZ

**Default Key:** Out-of-box setup default keyboard key.

**Default Controller:** Out-of-box setup default controller key (only applicable to STATIC _Control Type_)

**Action:** What to expect to occur, some controls depend on the state of the controller and are outlined in _italics_.

**RKM Command:** If RKM _Control Type_ then there exists some registered command for it, listed here. These will work in chat, some are modifiable, others like the LVC menu would require changing of RageUIs core code. 

***

### Controls Table:
| Variable / Line # | Control Type  | Default Key | Default Controller | Action | RKM Command |
| :---     |   :---:     |   :---:      |    :---:     |  --- | --- |
| open_menu_key          | RKM |  **O** | (N/A) | Open Main Menu (RageUI)  | `/rageui-O` |
| lockout_default_hotkey | RKM | (none) | (N/A) | Lock-out all LVC keybinds  | `/lvclock` |
| tkd_key | STATIC | **H** | **DPAD RIGHT**  | Toggle TKD light if tkd_combokey is depressed |
| tkd_combokey | STATIC | **LEFT-SHIFT** | **A** | Activates tkd_key key |
| [cl_lvc.lua#117](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L117) | STATIC | **~** / **`** | (none) | Unlock / activate radio wheel control (Q) |
| | | | |
| [cl_lvc.lua#689](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L689) | STATIC |  **Q** | **DPAD-LEFT** | Toggle Emergency Lights | 
| [cl_lvc.lua#689](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L689) | STATIC |  **Y** | (none) | Toggle Emergency Lights | 
| [cl_lvc.lua#709](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L709) | STATIC |  **LEFT ALT** | **DPAD-DOWN** | Toggle Primary Siren |
| [cl_lvc.lua#709](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L709) | STATIC |  **,** (comma) | (none) | Toggle Primary Siren | 
| [cl_lvc.lua#749](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L749) | STATIC |  **ARROW UP** | **DPAD-UP** | Toggle Auxiliary Siren |
| | | | |
| [cl_lvc.lua#801](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L801) | STATIC |  **R** | **B** | Cycle Primary Siren _(if siren is on)_ |
| [cl_lvc.lua#801](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L801) | STATIC |  **.** (period) | (none) | Cycle Primary Siren _(if siren is on)_ |
| [cl_lvc.lua#815](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L815) | STATIC |  **R** | **B** | Primary Manual Tone _(if siren is off)_ |
| [cl_lvc.lua#L815:L832](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L815:L832) | STATIC |  **R+E** | **B+L3** | Secondary Manual Tone _(if siren is off)_ |
| [cl_lvc.lua#832](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L832) | STATIC |  **E** | **L3** | Horn / Airhorn |
| | | | |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-1** | (none) | Play 1st Siren Tone | `/_lvc_siren_1` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-2** | (none) | Play 2nd Siren Tone | `/_lvc_siren_2` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-3** | (none) | Play 3rd Siren Tone | `/_lvc_siren_3` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-4** | (none) | Play 4th Siren Tone | `/_lvc_siren_4` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-5** | (none) | Play 5th Siren Tone | `/_lvc_siren_5` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-6** | (none) | Play 6th Siren Tone | `/_lvc_siren_6` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-7** | (none) | Play 7th Siren Tone | `/_lvc_siren_7` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-8** | (none) | Play 8th Siren Tone | `/_lvc_siren_8` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-9** | (none) | Play 9th Siren Tone | `/_lvc_siren_9` |
| [cl_lvc.lua#313](https://github.com/TrevorBarns/luxart-vehicle-control/blob/3.2.0/UTIL/cl_lvc.lua#L313) | RKM |  **Numrow-0** | (none) | Play 10th Siren Tone | `/_lvc_siren_10` |