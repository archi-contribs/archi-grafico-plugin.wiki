_In what follows, I will describe how to use [Git](http://git-scm.com) but any other Source Code Management system could be used instead. If you already use Git, go with your prefered tool. If you've never used it before, I would suggest you to install [TortoiseGit](tortoisegit.org). For this purpose, you can follow this [[document|How to setup a lightweight Git environment]]._

The GRAFICO export format has been designed to be _Git friendly_. This is achieve through the use of multiple files (one per element or diagram) that Git can track and merge easily. This offers several advantages, even in a single user mode.

### Overview
Using Git and the GRAFICO export format allows you to:
* Keep track of each changes you do on a model, anotate them and set "tags" for important versions.
* Create "branches" for specific topic/projects, forked of the main model, and merge them when needed.

### Git as an enhanced changelog
This use-case involves the creation of one git repository per ArchiMate model. An advice is to group all these models inside a top level folder (the model repository).

* Decide where you want to keep your models and create a top level folder for that purpose. I assume this folder is named `Archi Model Repository`.
* Open a model in Archi and export it in a folder inside `Archi Model Repository`. Let's say you've just exported Archisurance model inside `Archi Model Repository\Archisurance`.
* Open an explorer window an right clic on `Archi Model Repository\Archisurance`.

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-01.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-02.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-03.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-04.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-05.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-06.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-07.png)

![](http://gdriv.es/miscellaneous/github/grafico/howto/single-08.png)