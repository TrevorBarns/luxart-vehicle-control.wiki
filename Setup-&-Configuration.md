### Configuration of SETTINGS.lua
Open SETTINGS.lua and configure settings to your liking. Items with prefix/postfix 'default' means the end player will be able to modify/override these later. <br>
⚠️ (v3.2.3) Make sure to set a community ID (community_id) as it is required.
***

### Configuration of SIRENS table: (SIRENS.lua)
```
SIRENS = {
--[[1]]	  { Name = "Airhorn", 		String = "SIRENS_AIRHORN", 				Ref = 0 }, --1
--[[2]]	  { Name = "Wail", 		String = "VEHICLES_HORNS_SIREN_1", 			Ref = 0 }, --2
--[[3]]	  { Name = "Yelp", 		String = "VEHICLES_HORNS_SIREN_2",	 		Ref = 0 }, --3
--[[4]]	  { Name = "Priority", 		String = "VEHICLES_HORNS_POLICE_WARNING", 		Ref = 0 }, --4		
--[[5]]	  { Name = "Futura", 		String = "RESIDENT_VEHICLES_SIREN_WAIL_01", 		Ref = 0 }, --5
--[[6]]	  { Name = "Hetro", 		String = "RESIDENT_VEHICLES_SIREN_WAIL_02", 		Ref = 0 }, --6
--[[7]]	  { Name = "Sweep-1", 		String = "RESIDENT_VEHICLES_SIREN_WAIL_03", 		Ref = 0 }, --7
--[[8]]	  { Name = "Sweep-2", 		String = "RESIDENT_VEHICLES_SIREN_QUICK_01", 		Ref = 0 }, --8
--[[9]]	  { Name = "Hi-Low",		String = "RESIDENT_VEHICLES_SIREN_QUICK_02",		Ref = 0 }, --9
--[[10]]  { Name = "Whine Down",	String = "RESIDENT_VEHICLES_SIREN_QUICK_03", 		Ref = 0 }, --10
--[[11]]  { Name = "Powercall", 	String = "VEHICLES_HORNS_AMBULANCE_WARNING", 		Ref = 0 }, --11
--[[12]]  { Name = "QSiren", 		String = "VEHICLES_HORNS_FIRETRUCK_WARNING", 		Ref = 0 }, --12
--[[13]]  { Name = "Fire Yelp", 	String = "RESIDENT_VEHICLES_SIREN_FIRETRUCK_WAIL_01", 	Ref = 0 }, --13
--[[14]]  { Name = "Fire Yelp", 	String = "RESIDENT_VEHICLES_SIREN_FIRETRUCK_QUICK_01", 	Ref = 0 }, --14
}
```
* For most users, **`Name`** is the only field that needs to be modified. It determines the default name for each tone and will be displayed in LVC Menu, these can be generic like "Siren 1, Siren 2, etc." or specific based on departments recommended siren. The end user will be able to change these. 
* For advanced users: 
    * **`String`** and **`Ref`** can be changed to change which audio file is pulled based on tone. Rearranging default resident.rpf names is not recommended as it serves no benefit. Instead rearranging the siren assignments order would be easier. The only time changing `String` and `Ref` would be recommended is for integration of WM-ServerSirens. See [WM-ServerSiren Integration](https://github.com/TrevorBarns/luxart-vehicle-control/wiki/WM-ServerSirens-Integration).
    * **`Option`** an additional key can be added to each tones table determines the default option state that each tone is in. The end user can change these later.<br>
_Example:_ 
`{ Name = "CustomName", 	String = "SIREN_STRING", 	Ref = 0,     Option = 1 },` 

      | Option Value | Behavior |
      | :---: | --- |
      | 1  | Cycle & Button   |
      | 2  | Cycle Only  |
      | 3  | Button Only  |
      | 4  | Disabled  |


***

### Configure SIREN_ASSIGNMENTS table: (SIRENS.lua)
```
SIREN_ASSIGNMENTS = {
--['<gameName>'] = { <airhorn tone>, <siren tone-1>, <siren tone-2>, ... <siren tone-n> },
['DEFAULT'] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 }, 
['FIRETRUK'] = { 12, 13, 14, 11 }, 
['AMBULAN'] = { 1, 2, 3, 4, 11 }, 
['LGUARD'] = { 1, 2, 3, 4, 11 },
}
```
⚠️ **The default or fallback key `['DEFAULT']` should always be present and never removed. Doing so will result in issues.**
* It is recommended that default AI vehicles are assigned tones however, it is not required as they will fallback on DEFAULT key if non is provided.
* In this table you can add additional vehicles for assignment using the vehicles `<gameName>` exactly as found in `vehicles.meta`. **It is case sensitive**.<br>
* Both R* and LVC however, truncate down to 11 characters. **It is important that the first 11 characters are unique.**<br>
    * **Example**: <br>If my addon vehicles `<gameName>` is "_2008 Ford CVPI CHP_" and I have another vehicle "_2008 Ford CVPI LSPD_" both of these after truncate equate to "_2008 Ford C_" therefor LVC will not be able to differentiate these. A more appropriate name may be "_LSPDCVPI1_". Of course the naming convention is going to be highly dependent on the number of vehicles you have.   
* In the example above, you can see that the first tone in the vehicles tone table tells LVC what to use as a horn, followed by a number of sirens. (_currently a minimum of 2 tone is required_)

#### Wildcards (v3.2.3)
Supported Wildcards:
* `#` represents 1 or more digits. 

How it works:
1. LVC checks for vehicle profile matching game name. *e.g.['veh1']*
2. If not found, attempts wildcard search, meaning wildcards will be used *secondary* to custom profiles. *e.g. ['veh#']*
3. If not found, use default profile. *e.g. ['DEFAULT']*

*Example*: <br>* `['veh#'] = { ... }` will be used for vehicles with game names `veh1`, `veh2`, ..., `veh9999`, etc. where exact profile not found.

**Examples and premade packs can be found here: https://github.com/TrevorBarns/luxart-vehicle-control-extras/**
 
***

### Additional Configuration Options (advanced)
#### Resource Convars (fxmanifest.lua)
* `experimental` will mute experimental messages for server console.
* `debug_mode` increases console logging for client, prints \<modelName> of vehicle if no profile was found.