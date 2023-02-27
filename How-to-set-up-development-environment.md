Currently, development can be doing under Linux or under Windows.

## Prerequisites
### Tools
* Java, v17
* Maven, v3.8.1
* Eclipse IDE #1 (for almost all): Eclipse IDE for RCP and RAP Developers. Least version - 2022-03 (4.23.0)
* Eclipse IDE #2 (for model developing): Eclipse Modeling Tools. Least version - 2022-03 (4.23.0)

These IDE can be downloaded from [[eclipse.org](https://www.eclipse.org/downloads/packages/)]


## Preparing IDE, getting project

Optional addition -- In the RCP IDE, select from menu 'Help -> Eclipse Marketplace...' and adding following:
* _Eclipse Enterprise Java and Web Developer Tools 3.25_ (default selected components). This is helpful for JSP and other.
* _Sirius 7.0_ (default selected components). This is useful for reviewing modeling projects without switching to modeling IDE.

Also add filter "target" to hide target directory of projects. It should be remembered that in this case, everything containing "target" at the beginning of the name will not be available in the IDE.

### Get ElWiki from repository

In the 'Git' perspective of RCP IDE - select 'Clone Git repository'. At first dialog - specify URI of this repository. At dialog 'Local Destination' - specify required directory, see note.

> **NOTE:** Locations of the p2 repositories, H2 DB - depend on the location of the cloned Git repository.
Thus, they are currently configured relative to the following directories:
> * Linux: `/home/vfedorov/dev/dev_wikijsp/GIT/elwiki+jsp_2021-12/`
> * Windows: `D:/devj/dev_wikijsp/GIT/elwiki+jsp_2021-12/`

> If the location of the local Git repository is not the same as above, then you should configure the path definition for the p2, H2 DB repositories, as described follow.



Next step - it is necessary to import the required projects into workspace, 'Import Projects...' (select this from pull-down menu).

Select only the following:
* 'Launchers' project for desired platform, linux or windows.
* 'TargetPlatform' project
* 'elwikijsp.root' project
* take off selection of 'bundles', but everything under it - leave selected
* take off selection of 'bundles_4tests', but everything under it - leave selected
* take off selection of 'bundles_elwiki', but everything under it - leave selected
* take off selection of 'bundles_elwiki_model', but everything under it - leave selected
* take off selection of 'bundles_extra', but everything under it - leave selected
* take off selection of 'bundles_managers', but everything under it - leave selected
* take off selection of 'features', but everything under it - leave selected
* take off selection of 'tests', but everything under it - leave selected

### Configuring RCP IDE

In the preferences set - deselect: Version Control (Team) > Git > Projects > Automatically ignore derived resources by adding them to .gitignore

In the 'Plug-in Development' perspective - set in the properties of conteiner directories ('bundles', ... 'tests') 'Derived' option of resource.

### Modeling IDE

In the 'Git' perspective of Modeling IDE - select 'Add existing local Git Repository', and specify directory where located cloned repository from previous step.

After that, import the projects: _org.elwiki.data_, _org.elwiki.data.edit_.


## Configuring target platform

Building ElWiki from IDE or Maven - requires definition of Target Platform.

The parameters of the target platform are in the '*.target' files of the
 [TargetPlatform](https://github.com/fedorov-vk/elwiki_jsp/tree/master/TargetPlatform) project, respectively for Linux and Windows.

For example, '2021-12_all(wnd).target' - is for developing under Windows.
This file contains a set of directories that point to the p2 repositories.
The description of these repositories should correspond to their actual location.

### Local repositories

The p2 repositories required for ElWiki are built using maven. To create these local offline repositories, run maven in the 'p2_repositories' directory located in the root of the Git repository ElWiki:
> mvn p2:site

The p2 repository of Eclipse 2021-12 is used also to build ElWiki. A local copy of this repository is used to develop the project. (you can use the original repository, accessible via http, but this approach makes it difficult to experiment with Eclipse plugins)
A local copy of the repository is created using a script
 [doMirror_2021-12.cmd](https://github.com/fedorov-vk/elwiki_jsp/blob/master/utilities/doMirror_2021-12.cmd).
This script should be run in a suitable location. Size of the received local repository 2021-12 - 2Gb.

The description of the location of these repositories is determined from the actual location.

For Linux, the placement of repository directories is described in the following files:
* [/elwikijsp.root/repositories_list.sh](https://github.com/fedorov-vk/elwiki_jsp/blob/master/elwikijsp.root/repositories_list.sh) - is used for building with maven
* [/TargetPlatform/2021-12_all(lnx).target](https://github.com/fedorov-vk/elwiki_jsp/blob/master/TargetPlatform/2021-12_all(lnx).target) - is used for building, running under IDE

For Windows, the placement is described in the following files:
* [/elwikijsp.root/repositories_list.cmd](https://github.com/fedorov-vk/elwiki_jsp/blob/master/elwikijsp.root/repositories_list.cmd)
* [/TargetPlatform/2021-12_all(wnd).target](https://github.com/fedorov-vk/elwiki_jsp/blob/master/TargetPlatform/2021-12_all(wnd).target)

Target platform options - are in the .target files of
 [TargetPlatform](https://github.com/fedorov-vk/elwiki_jsp/tree/master/TargetPlatform)
 project, respectively for Linux an Windows.
