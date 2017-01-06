The SetupWizard guides the user through the installation. It provides tools for several purposes:

__Content__
* [Create](#create)
* [Presentation](#presentation)
* [License](#license)
* [Show a Message](#show-a-message)
* [Query user input](#query-user-input)
* [Show progress](#show-progress)
* [Close](#close)

## Create
```javascript
var setupWizard = SetupWizard(applicationName);
```

## Presentation
Shows a default script presentation with information about the installed application, its editor, application homepage and the author of the script.
```javascript
setupWizard.presentation(application, editor, applicationHomepage, scriptAuthor);
```

## License
There are several possibilities to show a licence.

Message + license file:
```javascript
setupWizard.licenceFile(message, filePath);
```

Message + license text:
```javascript
setupWizard.licence(message, licenseText);
```

## Show a message
To show a message and wait until the user clicks "Next":
```javascript
setupWizard.message(message);
```

## Query user input
### Text
Query text:
```javascript
var userText = setupWizard.textbox(message);
```

Query text with default value:
```javascript
var userText = setupWizard.textbox(message, default);
```
### File
Query file:
```javascript
var userFilePath = setupWizard.browse(message);
```

Query file with default directory and allowed file extension:
```javascript
var userFilePath = setupWizard.browse(message, directoryPath, ["txt", "pdf"]);
```

### Menu
Show a menu with items to select from:
```javascript
var userChoice = setupWizard.browse(message, ["option1", "option2"]);
```

## Show progress
For a spinning wheel:
```javascript
setupWizard.wait(message);
```

For a progress bar:
```javascript
var progressBar = setupWizard.progressBar(message);
progressBar.setText(text);
progressBar.setProgressPercentage(0.);
```
You can find an example for the progress bar usage in the [corefonts verb](https://github.com/PlayOnLinux/Scripts/blob/master/Functions/Verbs/corefonts/script.js).

## Close
Don't forget to close the SetupWizard when the installation is finished:
```javascript
setupWizard.close();
```