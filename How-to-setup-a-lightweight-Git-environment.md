In the following I will guide you through the installation and setup of [Git](http://git-scm.com) and [TortoiseGit](tortoisegit.org). TortoiseGit is a very good integration of Git features inside Windows Explorer. It allows you to work on Git repository quite easily.

### Download setup files
* Go to the [TortoiseGit download page](https://code.google.com/p/tortoisegit/wiki/Download?tm=2) and download the latest stable version (was 1.8.13.0 as of this writing).
* Go to the [official Git download page](http://git-scm.com/downloads) and download the latest stable version (was 1.9.5 as of this writing).

### Installation of TortoiseGit
![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-01.png)

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-02.png)

You can disable all additional components:

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-03.png)

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-04.png)

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-05.png)

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-06.png)

### Installation of Git
![](http://gdriv.es/miscellaneous/github/grafico/git/Git-01.png)

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-02.png)

You can disable all additional components:

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-03.png)

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-04.png)

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-05.png)

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-06.png)

![](http://gdriv.es/miscellaneous/github/grafico/git/Git-07.png)

### Configuration of TortoiseGit
Go to "Start Menu>All programs>TortoiseGit>Settings" and to the "General>Context Menu" entry on left. The following screen should appear:

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-settings-01.png)

Uncheck the "Select/deselect all" checkbox so that no checkboxes on the list are checked.

Go to the "General>Set Extended Menu Item" entry on left. The following screen should appear:

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-settings-02.png)

Check all checkboxes on the list except the following:
* Clone
* Pull
* Push
* Commit
* Diff
* Show log
* Switch/Checkout
* Merge
* Create Branch
* Create Tag
* Create repository here

Go to the "Git" entry on the left. The following screen should appear:

![](http://gdriv.es/miscellaneous/github/grafico/tortoisegit/TG-settings-03.png)

In "Config Source", select "Global" and then set your name and email in the "User Info" textfields.

Last, depending on your context, you may want to set up a proxy server on the "Network" entry on the left.

Now clic on "OK" or "Apply". Congratulation, You now have Git and TortoiseGit installed and well set up.
