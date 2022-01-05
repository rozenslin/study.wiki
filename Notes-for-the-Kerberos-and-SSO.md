Kerberos is a network authentication protocol, designed to go-thru the unsafe network.
* It has a authClient + authServer + authCenter structure (3 heads)
* The auth carriers are called 'tickets' 
* All data is encrypted and it's mutual auth, so no single side can know secret of other's. This will avoid the eavesdropping, etc.
* It can be easily incorporated with the unified admin database and tools, for us, it's AD.
* It's originated from Hades's hellhound, three-headed...
