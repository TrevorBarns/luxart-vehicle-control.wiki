# Frequently Asked Questions
* **[Why is this vehicle still using the default profile even after I created a table in SIRENS_ASSIGNEMENTS?](https://github.com/TrevorBarns/luxart-vehicle-control/wiki/FAQ#why-is-this-vehicle-still-using-the-default-profile-even-after-i-created-a-table-in-sirens_assignements)**
    
## Why is this vehicle still using the default profile even after I created a table in SIRENS_ASSIGNEMENTS?

The most likely cause for this is the use of an incorrect key in SIREN_ASSIGNEMENTS. The key in siren assignments needs to align with the vehicles `<gameName>` as found in `vehicles.meta`. The keys first 11 characters also need to be unique due to base game limitations.

To verify this look at these two methods:
* **In game using LVC**: Enter the car in questions, navigate to 'Storage Management'. The description of the 'Save Profile' button will read "Using DEFAULT profile for "_\<gameName>_". Ensure this matches identically (case-sensitive) to the key as outlined in SIREN_ASSIGNMENTS. 

* **Out of game using `vehicles.meta`**: Locate the `vehicles.meta` file and verify that the vehicle in questions `<gameName>XXXXXXXX</gameName>` = ['XXXXXXXX'] in SIREN_ASSIGNMENTS.
