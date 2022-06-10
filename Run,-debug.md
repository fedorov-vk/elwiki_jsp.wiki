To run ElWiki from the IDE - defined startup configurations, for Linux and Windows:
* elwikijsp 2021-12 (lnx).launch
* elwikijsp 2021-12 (win).launch

The launch configuration also defines a working directory, as: `${workspace_loc}/__runtime-elwikijsp_2021-12`

A log file is generated relative to this working directory.
Location of log file is defined in the file `org.elwiki.log4.definition/log4j.xml`.

All ElWiki functions related to the file system are performed relative to the wiki working directory.
The wiki directory is defined in the file "org.wiki.configuration/preferences.ini". Set as `WS/`,
 and during runing it is also placed in the directory defined by the launch configuration (see above).

The URI for accessing the ElWiki homepage from the browser is set as follows: `http://localhost:8088/cmd.view`