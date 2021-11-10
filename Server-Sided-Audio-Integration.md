## Introduction
Below are two third-party resources that allow for streaming of R* audio files from server to client. These audio files can be for various things but some people use them for sirens. 

* **Server-Sided-Sounds-and-Sirens (S<sup>4</sup>)**<br>
Supports up to 214 tones for FREE. More information and where to download here: [[Release] Server-Sided-Sounds-and-Sirens - GitHub](https://github.com/fk-1997/Server-Sided-Sounds-and-Sirens). I am in no way affiliated with this resource or its creator. More wiki updates to follow. 

* **WM-ServerSirens (WM-SS)** <br>
Provides 8 tones for free, but for more there is a paywall. More information and where to download here: [[Release] WM-ServerSirens - FiveM](https://forum.cfx.re/t/release-wm-serversirens-fivem-server-side-siren-resource-walshey-marcus/1491908). I am in no way affiliated with 'Walshey Modifications' or this resource.

***

## How to Integrate: 
1. **Request Audio Bank**
<br>First we need to request the audio bank to ensure the sounds are loaded. We can place this line above the SIRENS table near line #32.
     * Server-Sided-Sounds-and-Sirens:
        * `RequestScriptAudioBank("DLC_SERVERSIDEAUDIO\\OISS_SSA_VEHAUD_BCSO_NEW", false)`     
        * `RequestScriptAudioBank("DLC_SERVERSIDEAUDIO\\OISS_SSA_VEHAUD_BCFD_OLD", false)`
        * ... (too many to list take `"DLC_SERVERSIDEAUDIO\\<OAC name in caps>"`)
        * `RequestScriptAudioBank("DLC_SERVERSIDEAUDIO\\OISS_SSA_VEHAUD_USFS_OLD", false)`   
    * WM-ServerSirens:
        * Free: `RequestScriptAudioBank("DLC_WMSIRENS\\SIRENPACK_ONE", false)`     
        * Paid: `RequestScriptAudioBank("DLC_WALSHEY\\SIRENPACK_ONE", false)`
        * Paid: `RequestScriptAudioBank("DLC_WALSHEY\\SIRENPACK_TWO", false)` 
        * Paid: `RequestScriptAudioBank("DLC_WALSHEY\\SIRENPACK_THREE", false)`
        * Paid: `RequestScriptAudioBank("DLC_WALSHEY\\SIRENPACK_FOUR", false)`   
      ![](https://i.gyazo.com/b0214396124fe6a4f8f48e9b81fe4804.png)
     > ⚠️ Make sure you are using ASCII quotes not UTF8 quotes from CFX forum post. Correct: " vs Incorrect: “. This will result in a parsing error and many other errors as SIRENS.lua file will not be loaded.


2. **Configuration of SIRENS table (SIRENS.lua)**
<br>In this table you have the option to add additional tones or replace existing tones. 
* To add additional tones simply copy & paste additional lines into the table like this: 
```
SIRENS = {
--[[1]]	  { Name = "Airhorn", 		String = "SIRENS_AIRHORN", 				Ref = 0 }, --1
--[[2]]	  { Name = "Wail", 	        String = "VEHICLES_HORNS_SIREN_1", 			Ref = 0 }, --2
--[[3]]	  { Name = "Yelp", 	        String = "VEHICLES_HORNS_SIREN_2", 			Ref = 0 }, --3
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
-- START OF WM-SERVERSIRENS --
--[[15]]  { Name = "Example Tone", 	String = "SIREN_ALPHA", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --15
--[[16]]  { Name = "Siren Bravo", 	String = "SIREN_BRAVO", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --16
--[[17]]  { Name = "Custom C", 	        String = "SIREN_CHARLIE", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --17
--[[18]]  { Name = "Yelp", 	        String = "SIREN_DELTA", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --18
--[[19]]  { Name = "Priority", 	        String = "SIREN_ECHO", 	        Ref = "DLC_WMSIRENS_SOUNDSET" }, --19
--[[20]]  { Name = "Siren 3", 	        String = "SIREN_FOXTROT", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --20
--[[21]]  { Name = "Yelp", 	        String = "SIREN_GOLF", 	        Ref = "DLC_WMSIRENS_SOUNDSET" }, --21
--[[22]]  { Name = "Custom H", 	        String = "SIREN_HOTEL", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --22
}
```

* To replace tones simply change the **`String`** to the desired siren string `SIREN_XXXXX` and the **`Ref`** to "DLC_WMSIRENS_SOUNDSET". See example below.
    <br>⚠️ _This is not recommended. Instead, consider managing the use of default tones by removing them from SIREN_ASSIGNEMENTS if so desired._
```
SIRENS = {
--[[1]]  { Name = "Airhorn", 	        String = "SIREN_ALPHA", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --1
--[[2]]  { Name = "Wail", 	        String = "SIREN_BRAVO", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --2
--[[3]]  { Name = "Yelp", 	        String = "SIREN_CHARLIE", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --3
--[[4]]  { Name = "Priority", 	        String = "SIREN_DELTA", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --4
--[[5]]  { Name = "Airhorn", 	        String = "SIREN_ECHO", 	        Ref = "DLC_WMSIRENS_SOUNDSET" }, --5
--[[6]]  { Name = "Wail", 	        String = "SIREN_FOXTROT", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --6
--[[7]]  { Name = "Yelp", 	        String = "SIREN_GOLF", 	        Ref = "DLC_WMSIRENS_SOUNDSET" }, --7
--[[8]]  { Name = "Priority", 	        String = "SIREN_HOTEL", 	Ref = "DLC_WMSIRENS_SOUNDSET" }, --8
}
```
