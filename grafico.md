GRAFICO stands for "**G**it F**r**iendly **A**rchi **Fi**le **Co**llection" and is a way to persist an ArchiMate model in a bunch of XML files (one file per ArchiMate element or view).

### Folder hierarchy
Exporting a model leads to the following folder hierarchy (**root** is the folder chose when exporting the model from Archi):

    `- root/
       |- images/
       |  `- ...
       `- model/
          |- application/
          |  |- ...
          |  `- folder.xml
          |- business/
          |  |- ...
          |  `- folder.xml
          |- connectors/
          |  |- ...
          |  `- folder.xml
          |- derived/
          |  |- ...
          |  `- folder.xml
          |- diagrams/
          |  |- ...
          |  `- folder.xml
          |- implementation_migration/
          |  |- ...
          |  `- folder.xml
          |- motivation/
          |  |- ...
          |  `- folder.xml
          |- relations/
          |  |- ...
          |  `- folder.xml
          |- technology/
          |  |- ...
          |  `- folder.xml
          `- folder.xml

The **images** folder contains images used inside the model if any (mainly on Canvas views).

The **model** folder contains the whole model and views. The same pattern is used in a recursive manner: a "container" (the model itself is a container, same is true for any element or view folder) is saved as a folder on disk containing a **folder.xml** file (description and properties of the container itself), a bunch of XML files (description and properties of contained elements) and sub-folders (containers included inside this one).

### Sample folder.xml for the whole model

### Sample folder.xml for an folder

### Sample XML file for an archimate element

### Sample XML file for a diagram