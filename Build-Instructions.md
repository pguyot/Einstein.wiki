# How to build Einstein

## General remarks

Einstein is built for OS X and iOS using Xcode or for Unix and Cygwin using [Perforce Jam](http://www.perforce.com/jam/jam.html).

For now, the Einstein ROM Extension (REx) can only be built using Apple Newton C++ Tools and Apple Newton Toolkit, available on [UNNA](http://www.unna.org/) as part of the [NewtonDev environment](http://www.unna.org/view.php?/development/NewtonDev) and running in Mac OS 9 or Classic on OS X.

For your convenience, a binary of the Einstein REx is available under the `_Data_` directory.  (Note: The REx is not the ROM. We cannot distribute the ROM. Please read "About the ROM" below.)

Please see [[Known Issues]] for some issues you may encounter while running Einstein.

## Building on OS X, for OS X, using Xcode

  1. Get the latest Xcode from Apple and install it.
  1. Open Einstein.xcodeproj, located in `_Build_/Xcode6` 
  1. Choose "Einstein" as your Active Target.
  1. Build!

## Building on OS X, for iOS, using Xcode

  1. Get the latest Xcode with iOS SDK from Apple and install it.
  1. Open Einstein.xcodeproj, located in `_Build_/Xcode6`
  1. Choose "iOSEinstein" as your Active Target.
  1. From the same menu, choose whether you are building for Simulator or Device (actual hardware).
  1. From the same menu, choose either iPad or iPhone as a target. (for example: iPhone Simulator 4.2)
    - due to a bug in Xcode, the iPad emulator version will not launch correctly - the iPhone simulator however will
    - due to another bug, once you built an iOS version, you can not switch back to build a native OS X version. If you want to switch back to native development, you must hold down the Alt key when clicking on the 'Overview' pulldown menu
  1. Build!

## About the ROM

Einstein requires an 8 MB Newton ROM dump image (8,388,608 bytes exactly) to run.  Please see [[Dumping The Rom]] for more information about extracting the ROM image from your owned Newton device.

Development efforts are currently concentrated on the 717006 ROM, which corresponds to Apple's last official release of Newton OS -- version 2.1.

For iOS builds, it must be named `717006.rom` and in the application's Documents folder at runtime.

For the iOS simulator, the path to this file will be something like: `/(Home)/Library/Application Support/iPhone Simulator/(SDK Version)/Applications/(Einstein UUID)/Documents/717006.rom`

For an iOS device, use iTunes to copy the ROM file to the device as described on the [[iOS]] page.

For OS X, the ROM file can be selected at runtime.

An MD5 checksum of a known working ROM dump is 70dc5f5f3102e44f15dc93f356b98add.
