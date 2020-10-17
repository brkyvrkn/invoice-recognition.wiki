## Download

Visit [installation site](http://zbar.sourceforge.net/iphone/sdkdoc/install.html) and click the link in the _Downloading_ section, but the downloaded file was not compiled with arm64 architecture. So, we need to re-compile it.

> or [deep-download link](https://sourceforge.net/projects/zbar/files/iPhoneSDK/ZBarSDK-1.2.dmg/download)

Copy the following folder into Desktop

![alt text](https://github.com/brkyvrkn/InvoiceRecognition/blob/master/docs/zbar_copy.png "ZBar Copy Screen")

```bash
cd ~/Desktop/ZBarSDK
lipo -create libzbar.a -o libzbar.a
```

## Integrating

Drag the folder and drop into the file explorer in the Xcode where you desired, and make sure that the boxes are selected as shown below

![alt text](https://github.com/brkyvrkn/InvoiceRecognition/blob/master/docs/integration_1.png "Copy Screen")

