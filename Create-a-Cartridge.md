### Setup Directories
Before you begin implementing the cartridge details, you must setup setup the directory structure. Inside the RapidFire/Cartridges directory, you must create a sub directory for the new cartridges like so:

```
/RapidFire/Cartridges
   |-MyCartridge
   |---android
   |---ios
```

### Cartridge Public Interface
Start by creating the declaration for the Cartridge class' public interface.

```
#ifndef MYCARTRIDGE_H
#define MYCARTRIDGE_H

#include "cartridge.h"

class MyCartridge : public Cartridge
{
public:
    MyCartridge();
    void somethingUseful();
};

#endif /* MYCARTRIDGE_H */
```

This file must not include any platform specific types, functions etc, as it will be use by you C++ code, which will not have access to any platform specific functionality. This is simply the shared interface that you will want to use in your game code.