Build

simply run make at root


To use in ios app:

inlcude the libvoro.* generated static library in your project and update header search path to point headers to location of install (unless you want to bundle the headers)

Also - disable bitcode in the settings


When you include the compiled .a file in the objective c project, ensure that you make it compile as objective-c++ which means change teh file extension from .m -> .mm or the keyword namespace from the C++ context will not be recognised
(//https://stackoverflow.com/questions/17534766/unknown-type-name-namespace-when-importing-a-header-file-with-a-namespace)