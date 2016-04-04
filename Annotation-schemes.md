The annotation scheme determines how a document is supposed to be annotated, i.e., which **annotation types** can be assigned to a span, and which labels can apply to a type. Labels are organized in **label sets**, i.e., a label set consists of a set of labels which apply to one or more annotation types. In addition, you can define **link types**, which start at an annotation of a particular annotation type, and end at an annotation of a particular annotation type. Links can also be labeled, and labels for links are also organized in sets of labels.

# Overview of schemes
This page gives an overview of the schemes existing in the database. You can get a JSON preview of the scheme (a graphical representation is going to be part of a future release). The column "used in" lists the projects in which the scheme is applied. You cannot delete schemes that are currently being used in some project. This page is also the entry point for the scheme builder, which you can open by clicking on the "+Scheme" button.

[[images/DiscAnno_Schemes_Overview.png]]


# Scheme builder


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
         "endType":"TargetType", // reference TargetType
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
         "name":"SituationEntityType3",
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
<?xml version="1.0"?>
<root>
  <name>SchemeName</name>
  <targetTypes>
    <item>TargetType</item>
    <item>...</item> <!--further TargetTypes if needed-->
  </targetTypes>
  <labelSets>
    <item>
      <name>LabelSetName</name>
      <exclusive>false</exclusive> <!--or true-->
      <appliesToTargetTypes>
        <item>TargetType</item>
      </appliesToTargetTypes>
      <labels>
        <item>Label</item>
        <item>...</item> <!--further Labels if needed-->
      </labels>
    </item>
  </labelSets>
  <linkSets>
    <item>
      <name>LinkSetName</name>
      <startType>TargetType</startType> <!--reference TargetType-->
      <endType>TargetType</endType> <!--reference TargetType-->
      <allowUnlabeledLinks></allowUnlabeledLinks>
      <linkLabels>
        <item>LinkLabel</item>
        <item>...</item> <!--further LinkLabels if needed-->
      </linkLabels>
    </item>
  </linkSets>
</root>
```

**XML example**:
```xml
<?xml version="1.0"?>
<root>
  <name>ThreeLinkSetsComplex</name>
  <targetTypes>
    <item>verb</item>
    <item>passage</item>
  </targetTypes>
  <labelSets>
    <item>
      <name>SituationEntityType1</name>
      <exclusive>false</exclusive>
      <appliesToTargetTypes>
        <item>verb</item>
      </appliesToTargetTypes>
      <labels>
        <item>STATE</item>
        <item>EVENT</item>
        <item>GENERIC</item>
        <item>OTHER</item>
      </labels>
    </item>
    <item>
      <name>SituationEntityType2</name>
      <exclusive>true</exclusive>
      <appliesToTargetTypes>
        <item>verb</item>
      </appliesToTargetTypes>
      <labels>
        <item>STATE</item>
        <item>CHOCO</item>
        <item>NONE</item>
        <item>OTHER</item>
      </labels>
    </item>
    <item>
      <name>SituationEntityType3</name>
      <exclusive>false</exclusive>
      <appliesToTargetTypes>
        <item>passage</item>
      </appliesToTargetTypes>
      <labels>
        <item>STATE</item>
        <item>CHOCO</item>
        <item>NONE</item>
        <item>OTHER</item>
      </labels>
    </item>
  </labelSets>
  <linkSets>
    <item>
      <name>LinkSet1</name>
      <startType>verb</startType>
      <endType>verb</endType>
      <allowUnlabeledLinks></allowUnlabeledLinks>
      <linkLabels>
        <item>before</item>
        <item>after</item>
        <item>overlap</item>
      </linkLabels>
    </item>
    <item>
      <name>LinkSet2</name>
      <startType>verb</startType>
      <endType>verb</endType>
      <allowUnlabeledLinks></allowUnlabeledLinks>
      <linkLabels>
        <item>brown</item>
        <item>yellow</item>
        <item>red</item>
      </linkLabels>
    </item>
    <item>
      <name>LinkSet3</name>
      <startType>verb</startType>
      <endType>passage</endType>
      <allowUnlabeledLinks></allowUnlabeledLinks>
      <linkLabels>
        <item>brown</item>
        <item>blue</item>
        <item>red</item>
      </linkLabels>
    </item>
  </linkSets>
</root>
```