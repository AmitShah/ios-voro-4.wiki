compiling voro++-4 for iOS:
http://stackoverflow.com/questions/13805302/minimal-c-build-for-armv7-armv7s-from-command-line

validating build: 
http://stackoverflow.com/questions/12001195/how-can-i-know-which-architecture-an-a-file-is-built-for

http://stackoverflow.com/questions/2793392/how-do-i-compile-a-static-library-fat-for-armv6-armv7-and-i386
http://blog.diogot.com/blog/2013/09/18/static-libs-with-support-to-ios-5-and-arm64/

IOSROOT=/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer
$IOSROOT/usr/bin/g++ -c foo.cpp -arch armv7s -isysroot $IOSROOT/SDKs/iPhoneOS6.0.sdk



MACOSX support
-there is an error in common.hh for Xcode that prevents build, remove “and” after the comment
