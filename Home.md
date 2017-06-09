Build

simply run make at root


To use in ios app:

inlcude the libvoro.* generated static library in your project and update header search path to point headers to location of install (unless you want to bundle the headers)

Also - disable bitcode in the settings