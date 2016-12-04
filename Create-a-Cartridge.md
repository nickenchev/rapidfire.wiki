# Cartridge Setup
In this guide we'll be creating an example cartridge named ```MyCartridge```. Any instance of this phrase in code or filenames should obviously be replaced by the name of the actual cartridge you are implementing.

### Setup Directories
Before you begin implementing the cartridge details, you must setup the directory structure. Inside the ```RapidFire/Cartridges``` directory, you must create a sub directory for the new cartridges like so:

```
/RapidFire/Cartridges
   |-MyCartridge
   |---android
   |---ios
```

### Cartridge Public Interface
Start by creating the declaration for the Cartridge class' public interface. Add a file called mycartridge.h

```
#ifndef MYCARTRIDGE_H
#define MYCARTRIDGE_H

#include <string>
#include "cartridge.h"

namespace RFL
{
    class MyCartridge : public Cartridge
    {
    public:
        MyCartridge(std::string cartridgeId);
        void somethingUseful();
    };
}

#endif /* MYCARTRIDGE_H */
```

This file must not include any platform specific types, functions etc, as it will be use by you C++ code, which will not have access to any platform specific functionality. This is simply the shared interface that you will want to use in your game code.

# iOS Implementation
Begin by adding `mycartridge.mm` to the `Cartridges/MyCartridge/ios` path, and we can start adding the iOS implementation of our cartridge.

First lets call the Cartridge base constructor in order to initialize the cartridge. You can do any other custom initialization your cartridge requires in the constructor.
```
RFL::MyCartridge::MyCartridge(std::string cartridgeId) : RFL::Cartridge(cartridgeId, IOSCartridgeInstance::create(this, cartridgeId, [[MyCartridgeiOS alloc] init]))
{
}
```

You may have noticed that we are passing an instance of ```IOSCartridgeInstance``` to the Cartridge constructor and wondering what its for.
```IOSCartridgeInstance``` is a basically a wrapper around our Objective-C implementation class, and allows our Objective-C++ Cartridge implementation to access an Objective-C class instance and vice versa. This is almost always useful since it allows our Cartridge to access Objective-C code, and our Objective-C code to callback to our Objective-C++ Cartridge implementation.

If your Cartridge doesn't require any state, and you simply want to implement some stateless methods, you can just call ```RFL::Cartridge(cartridgeId)``` and leave the 2nd parameter out. 

### Objective-C Code
Since we decided to implement our in an Objective-C class (```MyCartridgeiOS```), we can now create it as we like. You can throw it right in the ```mycartridge.mm``` file, or add separate .h and .m files for it, up to you.

```
@interface MyCartridgeiOS : NSObject

- (void)somethingUseful;

@end

- (void)somethingUseful
{
    // objective-c code to do something super useful
}
```

And now we can implement our ```somethingUseful()``` method:
```
void RFL::MyCartridge::somethingUseful()
{
    IOSCartridgeInstance *inst = (IOSCartridgeInstance *)getCartridgeInstance();
    MyCartridgeiOS *mycartios = (MyCartridgeiOS *)inst->getObjCInstance();

   [mycartios somethingUseful];
}
```

If you did not decide to use an ```IOSCartridgeInstance``` then you can simply write any valid Objective-C++ code in the ```void RFL::MyCartridge::somethingUseful()``` definition. If you need more help with bridging C++ and Objective-C, such ass passing data, lambdas, or whatever, there are plenty of guides and tutorials available with a simple Google search.

# Android Implementation
Add the Cartridge contractor, and be sure to call the base constructor:
```
	public AdMob(String id, long nativePtr)
	{
		super(id, nativePtr);
		setAppEventHandler(new AppEventHandler() {
			
			@Override
			public void onResume() {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onPause() {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void onDestroy() {
				// TODO Auto-generated method stub
				
			}
			
			@Override
			public void initialize() {
				// TODO Auto-generated method stub
				
			}
		});
	}
```
Add the MyCartridge class to the com.ensoft.rapidfire.cartridges package, this class must extend the Cartridge class.
Implement the required Cartridge methods, the most important being the initialize() method. If your cartridge wants to be notified of app events such as onPause, onDestroy, etc, be sure to set an implementation of AppEventHandler in the MyCartridge constructor, for example:



Add your somethingUseful()