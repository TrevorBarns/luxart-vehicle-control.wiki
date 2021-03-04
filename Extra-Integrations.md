### Introduction
The "extra_integration" plugin handles specific actions based on vehicles state (braking, accelerating, reversing, stopped, etc.). The primary function is to enable LVC to add / remove vehicle extras based on these states. This allows vehicle developers to map extras to specific vehicle features like light bar brake lights, or rear emergency light reverse override.  Future states and extras may be added later. For example: corner module disable on exit, which could black out a side of the light bar an officer is exiting on to increase officer visibility. 

**Currently Supported States/Extras:**
| Common Name | Variable Name | Action | 
|   :---:     |     ---       |  ---   |
| Brake Lights | `EXTRA_ASSIGNMENTS.Brake` | Adds extra when vehicles brake pedal is depressed, removes on release. |
| Reverse Lights | `EXTRA_ASSIGNMENTS.Reverse` | Toggles extra when vehicles reverse lights are active. |
| Take-downs | `EXTRA_ASSIGNEMENTS.Takedowns` | Toggles extra when take-downs are enabled (requires takedowns plugin) | 

### Configuration
1. Ensure that `plugins_installed` is set to true in `lux_vehcontrol_full/SETTINGS.lua`.
2. Open the SETTINGS.lua located in `lux_vehcontrol_full/plugins/takedowns`. Adjust settings to your liking.

    | Common Name | Variable Name | Action | Data Constraints | Default |
    |   :---:     |   ---     |   ---      |    :---:     |  :---: | 
    | Master-switch | `ei_masterswitch` | Toggles if plugin is enabled. Disabling this removes it from plugin menu, stops it's functionality. | true / false| true |
    | Brake Lights Enabled | `brakes_ei_enabled` | Toggles all EI brake light functions. | true / false  | true |
    | Reverse Lights Enabled | `reverse_ei_enabled` | Toggles all EI reverse light functions. | true / false  | true |
    | Take-downs Enabled | `takedown_ei_enabled` | Toggles all EI take-downs light integration. | true / false  | true |
    | Auto Brake Lights | `auto_brake_lights` | Sets brake lights and extras (if so enabled) when vehicle is stopped | true / false | true |
    | Auto Park | `auto_park` | Turns off brake lights and extras if so set by auto brake lights after a specific amount of time set in game. | true / false | true |

3. Finished ✅ , configure your personal settings in game under 'Plugins/Takedowns' menu.