At current moment required plugins for IntelliJ works on version 2021.3.3 but does not work on later IDE. Plugins to work with Eclipse plugins are ”Eclipse PDE Partial” (https://plugins.jetbrains.com/plugin/16761-eclipse-pde-partial) and ”Eclipse Interoper-ability” plugin. 

Before setting up IntelliJ for development Rodin development library archive file need to be extracted in location where files can reside permanently.

For adding eclipse target in IntelliJ:

1. Open Settings
1. In the left panel under Languages & Frameworks need to select Eclipse Target
1. In right side of settings dialog need to press +
1. Add alias and select folder where are extracted Rodin development libraries
1. Go to tab Content and press a button to reload libraries
1. If there is not selected recently added Rodin/Eclipse SDK than need to select it.