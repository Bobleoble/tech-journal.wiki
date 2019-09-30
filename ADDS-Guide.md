[Just Follow This...](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit)
### Brief Summary
* Search **Active Directory Users and Computers** on Windows
* Go to **felix.local**
* Right click -> new -> OU -> Name it **SYS255**
* Create OU for **Accounts**, **Computers**, **Groups**
* Go to accounts, and make users alice, bob, and charlie
* Drag WKS01 from felix.local\computers OU to the SYS255\computers OU
* New object -> group
* Group name: custom-desktop
* Group scope: global
* Group type: security
* OK
* Go to properties of custom-desktop and add alice and bob to members tab -> Apply
* Search **Group Policy Management**
* Open forest -> domains -> felix.local -> SYS255
* Right click SYS255 -> Create GPO in this domain
* Add custom-desktop group to the security filter
* Under scope tab -> display links in this location: felix.local
* Location: SYS255
* Security Filtering: add custom-desktop (FELIX\custom-desktop)
* Remove Authenticated User -> OK
* Security Filtering -> Add ->Domain Computers (FELIX\Domain Computers)
* Go to Delegation tab -> Advanced -> set apply group policy to deny, not allow and apply
* Download wallpaper
* Place in wallpaper folder
* Share folder and copy file path
* Apply policy to custom-desktop
* Apply wallpaper path to policy