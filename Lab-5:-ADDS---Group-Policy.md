### OU Structure Creation 
* Add an Organizational Unit titled "SYS255"
    * Under this OU, create OU's for Accounts, Computers and Groups
    * Under Accounts OU, you can create new objects, but it makes sense to create User objects here.
        * Create users alice, bob and charlie
    * Under Computers OU, it makes sense to create Computer objects here.
        * Drag WKS01-NATHAN from nathan.local\Computers OU to the SYS255\Computers OU 
    * Under Groups OU, it makes sense to create Group objects here.
        * Create a global security group called 'custom-desktop' here. 
        * Add alice and bob (not charlie) as members
### Group Policies - User
* Open Group Policy Management (in Server Manager > Tools)
* Select the SYS255 OU and create a GPO names sys255-desktop
* Right click GPO and Edit
* Add custom-desktop, Domain Computers groups to Security Filtering section, and remove Authenticated Users. 
* Under Delegation > Advanced, make sure Domain Computers has Deny checked for 'Apply group policy'
* Define what the sys255-desktop policy enforces:
    * Store a file in a shared folder in the C: location to serve as a Desktop Wallpaper
    * Right-click sys255-desktop, click Edit
    * User Configuration > Policies > Administrative Templates > Desktop > Desktop > Desktop Wallpaper
    * Enabled, and put \\AD01-NATHAN\Wallpapers\wallpaper.jpg
    * Apply, and close Group Policy Editor
### Group Policies - Computer
* Under SYS255 > Computers, add a GPO called 'DisableLastLogin' 
* The Security Filter should apply to Domain Computers, and not Authenticated Users.
* Edit policy such that "Do not display last user name" is enabled. 
* In Group Policy Management Editor, it us under: 
    * Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options > Interactive Logon: Don't display last signed-in 


***
* `gpresult /r` can show you applied group policy objects
* `gpupdate /force` and `gpresult /scope computer /r` can update, apply, and display changed policies.