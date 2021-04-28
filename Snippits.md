# Snippits
These are a few snippits used in Visual Studio on windows. The idea is you can tab through each replacement stub. But in practice you have to remember the names. Otherwise you'll be back to selecting each with command(or alt)+d and typeing it in. Since Norm forces _ and lowercase on the names you cant do tricky Capital only stuff

## template Controller class Event code


```json

  "Normcore prop template without comments": {
  "prefix": "nn",
  "body": [
    "protected override void OnRealtimeModelReplaced(${1:ClassNamey}Model previousModel, ${1:ClassNamey}Model currentModel) {",
    "    if (previousModel != null) {",
    "        previousModel.${3:lowerCasePropNamey}DidChange -= ${2:CaptialPropNamey}DidChange;",
    "    }",
    "    ",
    "    if (currentModel != null) {",
    "        if (currentModel.isFreshModel)",
    "            currentModel.${3:lowerCasePropNamey} = ${3:lowerCasePropNamey};",
    "    ",
    "        Update${2:CaptialPropNamey}();",
    "        currentModel.${3:lowerCasePropNamey}DidChange += ${2:CaptialPropNamey}DidChange;",
    "    }",
    "}",
    "",
    "private void ${2:CaptialPropNamey}DidChange(${1:ClassNamey}Model model, ${4:type} value) {",
    "    Update${2:CaptialPropNamey}();",
    "}",
    "",
    "private void Update${2:CaptialPropNamey}() {",
    "    ${3:lowerCasePropNamey} = model.${3:lowerCasePropNamey};",
    "}",
    "",
    "public bool debug${2:CaptialPropNamey} = false;",
    "public void Set${2:CaptialPropNamey}(${4:type} val) {",
    "    model.${3:lowerCasePropNamey} = val;",
    "}"
    ],
  "description": "Normcore prop template without comments"
  },


```

## template with comments
same as above but retains original tutorials comments from website for Color tutorial

```json


  "Normcore prop template": {
  "prefix": "nnn",
  "body": [
    "protected override void OnRealtimeModelReplaced(${1:ClassNamey}Model previousModel, ${1:ClassNamey}Model currentModel) {",
    "    if (previousModel != null) {",
    "        // Unregister from events",
    "        previousModel.${3:lowerCasePropNamey}DidChange -= ${2:CaptialPropNamey}DidChange;",
    "    }",
    "    ",
    "    if (currentModel != null) {",
    "        // If this is a model that has no data set on it, populate it with the current mesh renderer color.",
    "        if (currentModel.isFreshModel)",
    "            currentModel.${3:lowerCasePropNamey} = ${3:lowerCasePropNamey};",
    "    ",
    "        // Update the mesh render to match the new model",
    "        Update${2:CaptialPropNamey}();",
    "",
    "        // Register for events so we'll know if the color changes later",
    "        currentModel.${3:lowerCasePropNamey}DidChange += ${2:CaptialPropNamey}DidChange;",
    "    }",
    "}",
    "",
    "// be sure to swap the second type value here to your models type",
    "private void ${2:CaptialPropNamey}DidChange(${1:ClassNamey}Model model, bool value) {",
    "    // Update the mesh renderer",
    "    Update${2:CaptialPropNamey}();",
    "}",
    "",
    "private void Update${2:CaptialPropNamey}() {",
    "    // Get the bool from the model and uipdate",
    "    ${3:lowerCasePropNamey} = model.${3:lowerCasePropNamey};",
    "}",
    "",
    "public bool debug${2:CaptialPropNamey} = false;",
    "// can try a get set latter",
    "public void Set${2:CaptialPropNamey}(${4:type} val) {",
    "    // Set the val on the model",
    "    // This will fire the ${3:lowerCasePropNamey}Changed event on the model, which will update the renderer for both the local player and all remote players.",
    "    model.${3:lowerCasePropNamey} = val;",
    "}"
    ],
  "description": "Normcore prop template"
  },


```


## Model
Quick Model setup, copy the Class name and select all and delete then type in the hotkey and paste back in your class name

```json



  "normcore model template": {
  "prefix": "norm",
  "body": [
    "using System.Collections;",
    "using System.Collections.Generic;",
    "using UnityEngine;",
    "using Normal.Realtime;",
    "using Normal.Realtime.Serialization;",
    "",
    "",
    "namespace Narf",
    "{",
    "    ",
    "[RealtimeModel]",
    "public class ${1:ClassNamey}Model",
    "{   ",
    "    // have to use _ and lowercase cause normcore says so....",
    "    [RealtimeProperty(1,true, true)]",
    "    private bool _${2:lowerCasePropNamey};",
    "    // private RealtimeArray<RibbonPointModel> _ribbonPoints;",
    "",
    "}",
    "",
    "",
    "}"
    ],
  "description": "normcore model template"
  },

```
