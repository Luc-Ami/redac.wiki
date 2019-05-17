# Redac's native files
Redac uses two file formats :
- files with **.kw** extension are _native_ files : they are, in fact, binaries. You can't read them with another tool than an hexadecimal editor. For your information (if you are a developper), Redac's native file format is, indeed, _Gtk Rich Text Format_, please see Gtk documentation.
- files with **.kw.rtf** extension are brother files in Microsoft Rich Text Format (ms-RTF). Thus, your note written with Redac is immediatly avalaible for almost any word processor. Tested with Abiword 3.x+, libreOffice 5.x+, OnlyOffice.
 
# Redac's configuration file
As almost all GNU/Linux apps, Redac has an hidden configuration file located according to standard **Freedesktop** specifications. In this file are stored informations about application window, preferences and so on.