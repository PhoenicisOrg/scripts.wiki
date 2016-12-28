A basic script looks like:

```javascript
include(["Functions", "QuickScript", "InstallerScript"]);

new InstallerScript()
    .name("Application-Name")
    .editor("Editor")
    .editorUrl("http://www.someurl.com")
    .author("Forename Surname")
    .url("http://url_to_exe")
    .checksum("exe_checksum")
    .category("Category")
    .executable("Application.exe")
.go();
```

## Script types
* InstallerScript: installs a Windows executable
* SteamScript: installs a game from Steam (**TBD**)
* ZipScript: installs application in a .zip file