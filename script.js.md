# QuickScript

The QuickScript should be sufficient for the vast majority of scripts. It provides a simple interface to install the following types of applications:
* Windows executable (InstallerScript)
* Steam game (SteamScript)
* .zip file (ZipScript)

## SteamScript
A basic script looks like:

```javascript
include(["Functions", "QuickScript", "SteamScript"]);

new SteamScript()
    .name("A Game")              // name of the game
    .editor("The developer")     // editor of the game (see Steam store: developer)
    .author("Forename Surname")  // author of this script (you)
    .appId(123456)               // Steam application ID
    .go();
```

This script will install the game for the category "Games" and create a shortcut for 
`Steam.exe steam://rungameid/265890`.

If you need a different category, use:
```javascript
    .catgory("Category") 
```
For a different shortcut (e.g. if you want to pass arguments):
```javascript
    .executable("Steam.exe", ["-applaunch", 123456, "-someArgument"]) 
```
## InstallerScript
A basic script looks like:

```javascript
include(["Functions", "QuickScript", "InstallerScript"]);

new InstallerScript()
    .name("Application-Name")                       // name of the application
    .editor("Editor")                               // editor of the application
    .applicationHomepage("http://www.someurl.com")  // application homepage
    .author("Forename Surname")                     // author of this script (you)
    .url("http://url_to_exe")                       // where the exe can be downloaded
    .checksum("exe_checksum")                       // sha1sum of the exe
    .category("Category")                           // category
    .executable("Application.exe")                  // exe name (for the shortcut)
    .go();
```

## ZipScript
A basic script looks like:

```javascript
include(["Functions", "QuickScript", "ZipScript"]);

new ZipScript()
    .name("Application-Name")                       // name of the application
    .editor("Editor")                               // editor of the application
    .applicationHomepage("http://www.someurl.com")  // application homepage
    .author("Forename Surname")                     // author of this script (you)
    .url("http://url_to_exe")                       // where the .zip can be downloaded
    .checksum("exe_checksum")                       // sha1sum of the zip
    .category("Category")                           // category
    .executable("Application.exe")                  // exe name (for the shortcut)
    .go();
```