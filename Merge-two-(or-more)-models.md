_This requires a good understanding of the [[GRAFICO format|GRAFICO-explained]]. Be sure to read [[its description|GRAFICO-explained]] before trying anything._

With the GRAFICO export format, you can easily copy (parts of) a model into another one. For doing so you have to: 

#### Preparation of the source model
1. Open the source model in Archi.
1. If needed, remove any unwanted diagrams and elements to keep only the bare minimum.
1. If you use any specific folder hierarchy for your ArchiMate elements and diagrams, you may want to make sure your folders match those of the target model.
1. Export the source model in GRAFICO (in the following I'll assume you did it into a folder named "**source**").
1. Close the model.

#### Preparation of the target model
1. Open the target model in Archi.
1. Export the target model in GRAFICO (in the following I'll assume you did it into a folder named "**target**").
1. Close the model.

#### Merge of folder hierarchy
* Copy content of **source** into **target** with the important exception of the following files:
````
source\model\folder.xml
source\model\application\folder.xml
source\model\business\folder.xml
source\model\connectors\folder.xml
source\model\derived\folder.xml
source\model\diagrams\folder.xml
source\model\implementation_migration\folder.xml
source\model\motivation\folder.xml
source\model\relations\folder.xml
source\model\technology\folder.xml
````
* If source and target models have a common ancestor, you'll certainly have some other conflicts. In such case, you'll have to decide which version to keep. Most of copy tools (including copy operation from default Windows Explorer) offer to copy *and* create a backup of conflicting file. This allows you to then check conflicts using some diff tool ([winmerge](http://winmerge.org), [diffuse](http://diffuse.sourceforge.net), [p4merge](http://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools)...).
* You should now be able to import the **target** folder and see both models merged.