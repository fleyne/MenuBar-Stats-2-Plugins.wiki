#How to build a plugins for MenuBar Stats 2


A plugin barebone project is provided. It has been saved in Xcode 8.1

##Basic Supporting Files

![A module](https://seense.com/menubarstats/github/mbs2-1module.png)

As you can see above, a UI module is strutuctured as such:   

* Icon.    
* Title.   
* An NSView with the info do be displayed.   
* Principal class.


The elements above are embeded by MBS2 core in a superview that is the module UI.

###Icon   
The icon is preferably a PDF format image. Why? In order to avoid any issue linked to retina display and to minimize the file size.
Simply add the icon to your bundle project.
Then add to the fileInfo.plist the Information Property List:   
MBSBundleIcon and the value is a string with the name of the image.  

Example: 
	```<key>MBSBundleIcon</key>
	<string>picto_disk.pdf</string>```


###Title   
The tile of the module is defined in the fileInfo.plist the Information Property List:   
MBSBundleDisplayName and the value is a string with the tile.    

Example: 
	```<key>MBSBundleDisplayName</key>
	<string>Disk</string>```


###An NSView with the info do be displayed    
More details are given later on this NSView.   


###Principal class
Define the Principal class that will be used by MBS2 core to get the mandatory objects.   

Example: 
	```<key>NSPrincipalClass</key>
	<string>YOURPREFIXModuleControllerDISK</string>```
	
	
	
##The Principal Class mandatory methods and objects.   
MBS2 core is managing mandatory objects which must be provided by the module.

###The NSViews

Many of the MBS2 NSViews are provided by the module.

####Mandatory-Optional views
```
-(NSView*) statusbarView;   			//mandatory   
-(NSView*) statusbarCombinedView; 		//mandatory   
-(NSView*) statusbarStandAloneView;   	//mandatory   
-(NSView*) preferencesModuleView; 		//optional   
-(NSView*) preferenceNotificationView; 	//optional     
```


####StatusBarView
The StatusBarView is the NSView in the menubar.   
```-(NSView*) statusbarView;```

This method cannot return a nil value.

####StatusbarCombinedView
The StatusbarCombinedView is the NSView for the module in combined mode. The view width is at 250px.   
```-(NSView*) statusbarCombinedView;```

This method cannot return a nil value.

####StatusbarStandAloneView
The StatusbarStandAloneView is the NSView for the module in standalone mode. The view width is at 250px.  
```-(NSView*) statusbarStandAloneView;```

This method can return a nil value. In this case the combinedView is used in the Standalone mode.

####PreferencesModuleView
The PreferencesModuleView is the NSView used in the preferences module. The view width is at ~400px.  
```-(NSView*) preferencesModuleView;```

This method can return a nil value, for example if no preferences choice are provided for the module.

####PreferenceNotificationView
The PreferenceNotificationView is the NSView used in the preferences module. The view width is at ~400px.  
```-(NSView*) preferenceNotificationView;```

This method can return a nil value, for example if no notifications choice are provided for the module.


###The Menus   

Each modules can provide 2 menus that are handled by MBS2 core.

![Menus](https://seense.com/menubarstats/github/mbs2-1modulemenu.png)

The Gear icon show a menu while clicking. This menu is composed dynamically by MBS2 core. A part of the items are defined by the module.   
The 3Dot icon show a menu while clicking, it is a specific menu for the module.

####Mandatory-Optional Menus
```
-(NSMenu*) moduleMenuOption;   //optional   
-(NSMenu*) moduleMenuPref;     //optional   
```


####ModuleMenuPref
The ModuleMenuPref is the menu that define items that are accessible as general items, not really module specific. For example this menu is used today for all the items giving you access to System Preferences or other system utilities related to the module.   
While in combined mode, MBS2 core consolitated the menu items from all modules to present properly a consolidated menu items list.   


```-(NSMenu*) moduleMenuPref;```



####ModuleMenuOption
The ModuleMenuOption is a menu which is part of the title bar of the module (3dots icon), which is module specific. Just define the menu, MBS2 core will generate all the UI related part.

```-(NSMenu*) moduleMenuOption;```


###The Init and Update Methods

3 methods are mandatory.

####Mandatory Methods
```
-(void) initMainApp;   //mandatory   
-(void) updateModel;   //optional   
-(void) updateViews;   //optional   
```


####InitMainApp   
The InitMainApp is used to initialize anything you need once the module is loaded. Meaning you do not need to include anything in the regular init method.

MBS2 core initialize the module with the following code:   

```
Class principalClass = [bundle principalClass];   
id module = [[principalClass alloc] init];   
[module initMainApp];  
```

####UpdateModel & UpdateViews   
MBS2 core update on regular basis (based on the general timer) the both module methods (updateModel and updateView).

> NB: In order to minimize the CPU load (very important!), your module need to know when to really update the view and model and process or not once the method is triggered by MBS2 core. For example if the views are not visibles, or if the general timer is too frequent... 


MBS2 core call the following code on regular basis.
> NB: The updateModel is called in a separated thread!

```
dispatch_async(taskQ, ^{
        if([[[self modules] objectForKey:bundleIdentifier] respondsToSelector:@selector(updateModel)])
           [[[self modules] objectForKey:bundleIdentifier] updateModel];
        dispatch_async(dispatch_get_main_queue(), ^{
            if([[[self modules] objectForKey:bundleIdentifier] respondsToSelector:@selector(updateViews)])
               [[[self modules] objectForKey:bundleIdentifier] updateViews];
        });
    });
```




###Other specific
Internally MBS2 use my own preferences object. Which is not mandatory as such. But there is no check on the module for the presence of the ivar (as mainly so far I was the only one to develop the modules). So you need to keep it as such in the .h principal class to avoid a crash.

The mandatory ivar is:   
```
@property(nonatomic, assign) id mbsPreferencesDefault;
```

You can use this object to save the preferences specific to your module.   
This object has the following protocol:

```
@protocol mbsPreferencesProtocol    
-(id)objectForKey:(NSString*) key forBundleIdentifier:(NSString*) bundleIdentifier;    
-(void)removeObjectForKey:(NSString*) key forBundleIdentifier:(NSString*) bundleIdentifier;    
-(void)setObject:(id) object forKey:(NSString*) key forBundleIdentifier:(NSString*) bundleIdentifier;    
@end    
```





##Conclusion
This is the basic to build your own modules.   

###Plugins Location
MBS2 core is looking in any standard macOS places for the modules.

```
NSLibraryDirectory   
NSAllDomainsMask   
NSSystemDomainMask   

/Application Support/MenuBar Stats/PlugIns/
```

###General
As you can see there is not a lot of mandatory methods, objects. Beside this your plugin can do anything you wish as you wish.   
Make sure to use your own prefix for your classes, to avoid internal conflict.  
The generic MBS2 gauge objects, graph objects, progress bar objects... are not part actually of this project. They may be added in the future.   
If you plan to distribute your plugin, please inform me ;) There is no restriction, just try to follow the UI/UX style ;)  
I could as well include it on the MBS Plugin Manager, to be discussed. 