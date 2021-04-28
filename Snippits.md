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
```
