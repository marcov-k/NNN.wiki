Training your first model and other fundamental systems.
Also refer to the [Installation](https://github.com/marcov-k/NNN/wiki/Installation) and [Compatibility](https://github.com/marcov-k/NNN/wiki/Compatibility) documentation pages.
##

## Saving / Loading a Model
### Specify the directory to save/load models from:
```
using NNNCSharp.Components.Utilities.SaveSystem;

Saver.DirectoryPath = "[your target directory]";
```
&nbsp;For Unity projects add the directory to your project's "Assets/StreamingAssets" directory (create StreamingAssets if it does not exist) and specify the path as so:
```
Saver.DirectoryPath = Path.Combine(Application.streamingDataPath, "[path to your directory from StreamingAssets/]");
```
*The framework will automatically create a directory with the given path if none exists.

### Save a model to a file:
```
using NNNCSharp.Components.Models;
using NNNCSharp.Components.Utilities.SaveSystem;

Saver.SaveModel(youModel, "[yourfilename]", "[optional short description]"); // file name without any extension
```

### Load a model from a file:
```
using NNNCSharp.Components.Models;
using NNNCSharp.Components.Utilities.SaveSystem;

Model yourModel = Saver.LoadModel("[yourfilename]"); // file name without any extension
```

## Training a Standard Model

## Training a DQN Agent

## Creating a Custom DQN Environment