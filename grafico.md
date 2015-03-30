GRAFICO stands for "**G**it F**r**iendly **A**rchi **Fi**le **Co**llection" and is a way to persist an ArchiMate model in a bunch of XML files (one file per ArchiMate element or view).

Exporting a model leads to the folowing folder hierarchy (_root_ is the folder choose when exporting the model from Archi):
* _root/_
  * _images/_
    * ...
  * _model/_
    * _application/_
      * ...
      * folder.xml
    * _business/_
      * ...
      * folder.xml
    * _connectors/_
      * ...
      * folder.xml
    * _derived/_
      * ...
      * folder.xml
    * _diagrams/_
      * ...
      * folder.xml
    * _implementation_migration/_
      * ...
      * folder.xml
    * _motivation/_
      * ...
      * folder.xml
    * _relations/_
      * ...
      * folder.xml
    * _technology/_
      * ...
      * folder.xml
    * folder.xml

