Currently, development can be doing under Linux or under Windows.

## Prerequisites
### Tools
* Java: version 11
* Maven: v3.8.1
* Eclipse IDE (for almost all): Eclipse IDE for RCP and RAP Developers. Least version - 2021-12 (4.22.0)
* Eclipse IDE (for model developing): Eclipse IDE for RCP and RAP Developers. Least version - 2021-12 (4.22.0)

These IDE can be downloaded from [[eclipse.org](https://www.eclipse.org/downloads/packages/)]


## Preparing IDE, get project repository

Select from menu 'Help -> Eclipse Marketplace...' and adding following:
* Eclipse Enterprise Java and Web Developer Tools 3.24 (from 'Eclipse Marketplace'). This is helpful for JSP and other.
* Sirius 6.6 (from 'Eclipse Marketplace')

### Get ElWiki from repository

In the 'Git' perspective of IDE - select 'Clone Git repository'. At first dialog - specify URI of this repository. At dialog 'Local Destination' - specify required directory.

Next step - 'Import Projects...' (select this from pull-down menu)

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

### Configuring IDE

In the preferences set - deselect: Version Control (Team) > Git > Projects > Automatically ignore derived resources by adding them to .gitignore

In the 'Plug-in Development' perspective - set in the properties of conteiner directories ('bundles', ... 'tests') 'Derived' option of resource.


## Configuring target platform

Building ElWiki from IDE - requires definition of Target Platform.

The parameters of the target platform are in the '*.target' files of the 'TargetPlatform' project, respectively for Linux and Windows.

For example, '2021-12_all(wnd).target' - is for developing under Windows.
This file contains a set of directories that point to the p2 repositories.
The description of these repositories should correspond to their actual location.

### Local repositories

The p2 repositories required for ElWiki are built using maven. To create these local offline repositories, run maven in the 'p2_repositories' directory located in the root of the Git repository ElWiki:
> mvn p2:site

The p2 repository of Eclipse 2022-12 is used also to build ElWiki. A local copy of this repository is used to develop the project. (you can use the original repository, accessible via http, but this approach makes it difficult to experiment with Eclipse plugins)
A local copy of the repository is created using a script [[doMirror_2021-12.cmd](../utilities/doMirror_2021-12.cmd)].
This script should be run in a suitable location. Size of the received local repository 2021-12 - 2Gb.

The description of the location of these repositories is determined from the actual location.

For Linux, the placement of repository directories is described in the following files:
* [[/elwikijsp.root/repositories_list.sh](../elwikijsp.root/repositories_list.sh)] - used for building with maven
* [[/TargetPlatform/021-12_all(lnx).target](https://github.com/fedorov-vk/elwiki_jsp/blob/master/TargetPlatform/2021-12_all(wnd).target)] - used for building under IDE

For Windows, the placement is described in the following files:
* [[/elwikijsp.root/repositories_list.cmd](../elwikijsp.root/repositories_list.cmd)]
* [[/TargetPlatform/021-12_all(lnx).target](https://github.com/fedorov-vk/elwiki_jsp/blob/master/TargetPlatform/2021-12_all(wnd).target)]

Target platform options - are in the .target files of [[TargetPlatform](../TargetPlatform)] project, respectively for Linux an Windows
