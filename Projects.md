## Creating projects

In DiscAnno, projects are a collection of documents. Documents are single text documents and can be uploaded in the .txt format. You can assign several annotators to a project. A project may also have more than one project manager. Annotators only see the projects they have been assigned to, project managers see all the projects which they manage, and admin users have access to everything.

# Manage Your Projects
[[images/pe_admin.png]]

In the project section you can create, delete or edit projects. The progress bars show the current status of the project depending on the amount of assigned annotators and documents. By clicking the scheme symbol, you can view the scheme assigned with a project. Currently, you cannot modify the scheme of existing projects. If you absolutely need to make a change, go to the Scheme builder, create a copy of the scheme, make your changes, save the scheme and create a new project with the new scheme. (This might be changed in a future release.)

Click on the "+ Project" button to create a new project. The project name needs to be unique across the DiscAnno installation (this is because project managers only see their own projects, but annotators may work for more than one project manager). If you have not created the scheme for your project yet, you need to do so. Go to the <a href="#Scheme">scheme</a> section to learn how it works.

## Exporting projects

The export functionality is only available if documents and users are assigned to the project, otherwise the symbol is grayed out. Documents can be exported in a stand-off XML format or as UIMA XMIs.
This is the XML format:
```
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<document>
TODO: add meaningful example
</document>
```
The UIMA type system is included with the zip file containing the XMIs. It has the following types:
* de.unisaarland.discanno.export.uimaTypes.DiscAnnotation: annotations covering the span of the annotation, including attributes representing the annotator who created the annotation and the labels assigned.
* de.unisaarland.discanno.export.uimaTypes.DiscAnnoLabel: representing links between annotations of the type DiscAnnotation. DiscAnnotations have pointers to the links which start at the respective annotation.
Check out the UIMA type system for details, and [this page](https://uima.apache.org/) for general information on Apache UIMA.

## Configuring projects
When you click on the Edit button for a project, you can add annotators or project managers to your project. Project managers have access to all users available in the database.

Click on the left "+" Button to toggle the project and get a complete overview of the project. The progress bars per document indicate how many annotators marked the document as completed. If you have the corresponding permissions, you can even remove documents.

Add a document to the project by clicking "+ Document". Documents need to be simple .txt files. All annotations in DiscAnno are simply represented in a stand-off format corresponding to character offsets in the original file. If your file has weird whitespaces on lines, don't worry, DiscAnno's editor won't show them, but still export the correct offsets (for the original input document) for you.

You can also upload spans as marked for annotation using the following JSON format, which also simply corresponds to character offsets in the input documents. Make sure that your .txt files and the .json files have the same prefixes, and that the annotation types that you assign in the JSON file match your annotation scheme.
The current version does not yet support upload of links defined for annotation; this will follow in the next release.

```
{
   "targets":[
      {
         "type":"verb",
         "begin":"5",
         "end":"11"
      },
      {
         "type":"verb",
         "begin":"12",
         "end":"17"
      },
      {
         "type":"verb",
         "begin":"26",
         "end":"37"
      }
   ]
}
```
