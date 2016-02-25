The scheme determines how a document is supposed to be annotated. ...

# Manage Your Schemes
[[images/DiscAnno_Schemes_Overview.png]]

Simply manage your created schemes. You can add further schemes, view or delete them. If the scheme is still used by a project, the delete action is not possible and the symbol is greyed out.

# GUI Scheme Builder
You have additionally the possibility to create the scheme with the built-in scheme builder:
[[images/DiscAnno_GUI_Scheme_Builder.png]]

With the scheme builder you can modify a new scheme from already uploaded schemes or upload a scheme and modify it.

# Format
There are two supported file formats: JSON and XML. They follow the this structure:

**JSON**:
```json
{  
   "name":"SchemeName", // General information
   "targetTypes":[ // defining TargetTypes
      "TargetType",
      ... // further TargetTypes if needed
   ],
   "labelSets":[ // LabelSets
      {  
         "name":"LabelSetName",
         "exclusive":true, // or false
         "appliesToTargetTypes":[  
            "TargetType"
         ],
         "labels":[  
            "Label",
            ... // further Labels if needed
         ]
      },
      ... // further LabelSets if needed
   ],
   "linkSets":[ // LinkSet
      {  
         "name": "LinkSetName",
         "startType":"TargetType", // reference TargetType
         "endType":"TargetType", // TargetType
         "allowUnlabeledLinks":false, // or false
         "linkLabels":[  
            "LinkLabel",
            ... // further LinkLabels if needed
         ]
      },
      ... // further LinkSets if needed
   ]
}
```

**JSON example**:
```json
{  
   "name":"ThreeLinkSetsComplex",
   "targetTypes":[  
      "verb",
      "passage"
   ],
   "labelSets":[
      {  
         "name":"SituationEntityType1",
         "exclusive":false,
         "appliesToTargetTypes":[  
            "verb"
         ],
         "labels":[  
            "STATE",
            "EVENT",
            "GENERIC",
            "OTHER"
         ]
      },
      {  
         "name":"SituationEntityType2",
         "exclusive":true,
         "appliesToTargetTypes":[  
            "verb"
         ],
         "labels":[  
            "STATE",
            "CHOCO",
            "NONE",
            "OTHER"
         ]
      },
      {  
         "name":"SituationEntityType2",
         "exclusive":false,
         "appliesToTargetTypes":[  
            "passage"
         ],
         "labels":[  
            "STATE",
            "CHOCO",
            "NONE",
            "OTHER"
         ]
      }
   ],
   "linkSets":[  
      {  
         "startType":"verb",
         "endType":"verb",
         "allowUnlabeledLinks":false,
         "linkLabels":[  
            "before",
            "after",
            "overlap"
         ]
      },
      {  
         "startType":"verb",
         "endType":"verb",
         "allowUnlabeledLinks":false,
         "linkLabels":[  
            "brown",
            "yellow",
            "red"
         ]
      },
      {  
         "startType":"verb",
         "endType":"verb",
         "allowUnlabeledLinks":false,
         "linkLabels":[  
            "brown",
            "yellow",
            "red"
         ]
      },
      {  
         "startType":"verb",
         "endType":"passage",
         "allowUnlabeledLinks":true,
         "linkLabels":[  
            "brown",
            "blue",
            "red"
         ]
      }
   ]
}
```
**XML**:

```xml
TODO
```

**JSON example**:
```xml
TODO
```