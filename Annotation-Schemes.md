The annotation scheme determines how a document is supposed to be annotated, i.e., which **annotation types** can be assigned to a span, and which labels can apply to a type. Labels are organized in **label sets**, i.e., a label set consists of a set of labels which apply to one or more annotation types. In addition, you can define **link types**, which start at an annotation of a particular annotation type, and end at an annotation of a particular annotation type. Links can also be labeled, and labels for links are also organized in sets of labels.

## Overview of schemes
This page gives an overview of the schemes existing in the database. You can get a JSON preview of the scheme (a graphical representation is going to be part of a future release). The column "used in" lists the projects in which the scheme is applied. You cannot delete schemes that are currently being used in some project. This page is also the entry point for the scheme builder, which you can open by clicking on the "+Scheme" button.

[[images/schemes.png]]


## Scheme builder
With the scheme builder you can create new schemes from scratch or take an existing scheme from either the database or a file and modify it.

[[images/schemebuilder1.png]]

[[images/schemebuilder2.png]]


## Format
There are two supported file formats: JSON and XML. They follow the this structure:

**JSON**:
```json
{
	"name": "SchemeName", // General information
	"visElements": [ // defining the visualization
		{
			"visState": "hidden",
			"visKind": "graph"
		},
		{
			"visState": "hidden",
			"visKind": "timeline"
		}
	],
	"spanTypes": [
		{
			"name": "SomeType"
		}
        // further span types if needed
	],
	"labelSets": [
		{
			"name": "LabelSetName",
			"exclusive": true, // or false
			"labels": [
				{
					"name": "Label"
				}
                // further Labels if needed
			],
			"appliesToSpanTypes": [
				{
					"name": "SomeType"
				}
			]
		}
        // further LabelSets if needed
	],
	"linkTypes": [
		{
			"name": "LinkSetName",
			"startSpanType": { // reference span type
				"name": "SomeType"
			},
			"endSpanType": { // reference span type
				"name": "SomeType"
			},
			"linkLabels": [
				{
					"name": "LinkLabel",
					"options": []
				}
                // further LinkLabels if needed
			]
		}
        // further LinkSets if needed
	]
}
```

**XML**:

```xml
<?xml version="1.0"?>
<root>
	<name>Scheme Name</name>
	<visElements>
        <visElement>
		    <visState>hidden</visState> <!-- or closed -->
		    <visKind>graph</visKind>
        </visElement>
        <visElement>
		    <visState>hidden</visState>
		    <visKind>timeline</visKind>
        </visElement>
	</visElements>
	<spanTypes>
		<spanType name="SomeSpanType"/>
        <spanType name="..."/> <!-- further span types if needed -->
	</spanTypes>
    <labelSets>
        <labelSet>
		    <name>LabelSetName</name>
		    <exclusive>false</exclusive> <!-- or true -->
            <appliesToSpanTypes>
			    <spanType name="SomeSpanType"/>
		    </appliesToSpanTypes>
		    <labels>
			    <label name="Label"/>
                <label name="..."/> <!-- further Labels if needed -->
		    </labels>
        </labelSet>
	</labelSets>
	<linkTypes>
        <linkType>
		    <name>LinkSetName</name>
		    <startSpanType name="SomeSpanType"/> <!-- reference spanType -->
		    <endSpanType name="SomeSpanType"/> <!-- reference spanType -->
		    <linkLabels>
		    	<label>
			    	<name>LinkLabel</name>
			    	<options>
			    	</options>
			    </label>
                <label>...</label> <!-- further LinkLabels if needed -->
		    </linkLabels>
        </linkType>
        <!-- further link types if needed -->
	</linkTypes>
</root>
```