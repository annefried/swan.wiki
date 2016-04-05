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
   "spanTypes":[ // defining span types
      "SomeType",
      ... // further span types if needed
   ],
   "labelSets":[ // LabelSets
      {  
         "name":"LabelSetName",
         "exclusive":true, // or false
         "appliesToSpanTypes":[  
            "SomeType"
         ],
         "labels":[  
            "Label",
            ... // further Labels if needed
         ]
      },
      ... // further LabelSets if needed
   ],
   "linkTypes":[ // LinkSet
      {  
         "name": "LinkSetName",
         "startSpanType":"spanType", // reference span type
         "endSpanType":"spanType", // reference span type
         "linkLabels":[  
            "LinkLabel",
            ... // further LinkLabels if needed
         ]
      },
      ... // further LinkSets if needed
   ]
}
```

```
**XML**:

```xml
<?xml version="1.0"?>
<root>
  <name>SchemeName</name>
  <spanTypes>
    <spanType>SomeSpanType</spanType>
    <spanType>...</spanType> <!--further span types if needed-->
  </spanTypes>
  <labelSets>
    <labelSet>
      <name>LabelSetName</name>
      <exclusive>false</exclusive> <!--or true-->
      <appliesToSpanTypes>
        <spanType>TargetType</spanType>
      </appliesToSpanTypes>
      <labels>
        <label>Label</label>
        <label>...</label> <!--further Labels if needed-->
      </labels>
    </item>
  </labelSets>
  <linkTypes>
    <linkType>
      <name>LinkSetName</name>
      <startSpanType>SomeSpanType</startSpanType> <!--reference spanType-->
      <endSpanType>SomeSpanType</endSpanType> <!--reference spanType-->
      <linkLabels>
        <label>LinkLabel</label>
        <label>...</label> <!--further LinkLabels if needed-->
      </linkLabels>
    </linkType>
    <!-- further link types if needed -->
  </linkTypes>
</root>
```