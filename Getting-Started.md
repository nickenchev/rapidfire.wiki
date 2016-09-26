# Getting Started
RapidFire is intended to 

## iOS Project Configuration
1. Copy the RapidFire directory into your project
2. Remove all reference to "android" directories as Xcode should not be compiling those.

### Include Paths
Ensure the RapidFire directory is added to the project include search paths:
**Build Settings -> Header Search Paths**

The search paths line should look similar to this, depending on where your sources were copied relative to your project source root. For example, if using cocos2d-x, you may want something like this: ```$(SRCROOT)../Classes/RapidFire```

## Android Project Configuration