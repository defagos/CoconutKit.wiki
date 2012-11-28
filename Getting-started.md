# Adding CoconutKit to a project

CoconutKit can be used both in binary form or as a dependency managed by [CocoaPods](https://github.com/CocoaPods/CocoaPods). Adding the CoconutKit source code directly to a project is not recommended and therefore not officially supported.

### Should I use binaries or CocoaPods?

CoconutKit has been packaged as a `.staticframework`, which is simply a folder containing a `.framework` for public headers and binaries, a `.bundle` for resources, as well as a `.m` file compiled to fix linker issues. This is the recommended way to use CoconutKit since:

* CoconutKit does not need to be compiled again from sources
* Only public headers are visible, private headers do not appear in your project
* Thanks to the supplied `.m` file, you do not need to use the `-ObjC` linker flag, except of course if other libraries used by your project require it

Alternatively, you can add CoconutKit using CocoaPods:

* CoconutKit will be compiled again when your project is cleaned up
* Private headers will be unreachable, but will still be visible and pollute your workspace (e.g. they will appear in the *Open Quickly* Xcode window)
* ... but you will be able to use the debugger to step through CoconutKit code

Switching between both solutions is easy, you can therefore choose whichever seems the most appropriate to you and change later if needed.

### Adding CoconutKit binaries to a project

To add CoconutKit binaries to your project, proceed as follows:

1. Grab the zip file of the most recent binaries from the CoconutKit [download page](https://github.com/defagos/CoconutKit/downloads), and uncompress it somewhere
2. Open your Xcode project
3. In the project navigator, right-click on your project and select *Add files*  
![Add files](images/add-to-project-binaries.png)  
Locate the `.staticframework` folder, and click *Add*. In both cases, be sure that the *Create groups for any added folders* option is checked  
![Select .staticframework](images/add-staticframework-binaries.png)  
4. Open your project `.pch` file, and import the CoconutKit global public header by adding `#import <CoconutKit/CoconutKit.h>` to it
5. Edit your target so that your project links against `CoreData.framework`, `MessageUI.framework` and `QuartzCore.framework`  
![Link against frameworks](images/link-against-frameworks-binaries.png)
6. Your project should now compile and link successfully. Congratulations, you are ready to use CoconutKit!

### Adding CoconutKit to a project using CocoaPods

To add CoconutKit to your project using CocoaPods, proceed as follows:

1. Install CocoaPods by following the [instructions](https://github.com/CocoaPods/CocoaPods#installation)
2. Add a file called `Podfile` next to your project `.xcodeproj` directory, adding CoconutKit as dependency (version 2.0 in the example below):

	```
    	platform :ios
    	pod 'CoconutKit', '~> 2.0'
	```

3. Create the CocoaPods workspace by running `pod install` from this directory
4. Open your project `.pch` file, and import the CoconutKit global public header by adding `#import "CoconutKit.h"` to it
5. Edit your target so that your project links against `CoreData.framework`, `MessageUI.framework` and `QuartzCore.framework`  
![Link against frameworks](images/link-against-frameworks-cocoapods.png)
6. Your project should now compile and link successfully. Congratulations, you are ready to use CoconutKit!

# Updating CoconutKit

Updating CoconutKit is easy, whether you are using binaries or CocoaPods.

### Updating CoconutKit binaries

You must first remove all references to the previous versions you were using:

1. In the project navigator, right-click on the CoconutKit `.staticframework` folder and remove it (when prompted, you should select *Remove References*, not *Move to Trash*)  
![Remove references](images/remove-old-version-binaries.png)
2. In your target settings, search for *Framework Search Paths*, and delete the entry corresponding to the CoconutKit version you just removed  
![Remove framework search path entry](images/remove-old-framework-search-path-binaries.png)

Then add CoconutKit binaries to your project again, as described above.

### Updating CoconutKit using CocoaPods

1. Update the CoconutKit version declared in your project `Podfile`
2. Run the `pod update` command