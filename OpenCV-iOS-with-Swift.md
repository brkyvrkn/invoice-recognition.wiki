## Download

You should select one of the iOS Pack [here](http://opencv.org/releases.html), mine is 4.3.0

## Integration

Open the project, then drag the newly downloaded package and drop into the Xcode file explorer _(at the left)_. You will see the copying instruction screen and check the boxes as seen below

![alt text](https://github.com/brkyvrkn/InvoiceRecognition/blob/master/docs/integration_1.png "Copy Screen")

After that, the copied package must be linked and can be checked in the xcodeproj file. _(xcodeproj -> target -> Build Phases -> Link Binary with Libraries)_

![alt text](https://github.com/brkyvrkn/InvoiceRecognition/blob/master/docs/integration_2.png "Linking")

## Using with Swift

Let's create such an API Interface in order to use the C++ functions in the swift. First, you need to create an empty Objective-C file with header, then change the .m extension with .mm. Therefore, It will be compiled as Objective-C++ file by Xcode due to the reason that opencv files must be compiled with architecture backed up by C++.

### Bridging Header

Xcode needs to know which files will be compiled as C++. When you create the objective-c wrapper above, it automatically asks _Would you like to configure an Objective-C bridging header?_. Next creating bridge, you need to import just OpenCVWrapper.h file since we will communicate the just wrapper.

> Files at this step, should seen as below

- InvoiceRecognition-Bridging-Header.h
```objective-c
//
//  Use this file to import your target's public headers that you would like to expose to Swift.
//

#import "OpenCVWrapper.h"
```

- OpenCVWrapper.h
```objective-c
#ifndef OpenCVWrapper_h
#define OpenCVWrapper_h

#endif /* OpenCVWrapper_h */

#import <Foundation/Foundation.h>
#import <UIKit/UIKit.h>

@interface OpenCVWrapper: NSObject

#pragma mark Event APIs

-(void) isWorking;

@end
```

- OpenCVWrapper.mm
```objective-c
#import "OpenCVWrapper.h"

#include <iostream>

#import <opencv2/opencv.hpp>
#import <opencv2/core/core.hpp>
#import <opencv2/imgcodecs/ios.h>

@implementation OpenCVWrapper

-(void) isWorking
{
    std::cout << "OpenCV working with v" << CV_VERSION << std::endl;
}

@end
```

### Accessing

You can create a new instance as
```swift
var CVWrapper = OpenCVWrapper()
```

and print out in the viewDidLoad
```swift
CVWrapper.isWorking()
```

Will see in the console
```bash
OpenCV working with v4.3.0
```