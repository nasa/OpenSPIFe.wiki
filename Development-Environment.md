### Prerequisites
If you don't have these tools installed, then download and install the following resources:
* [Java SE 7 JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
* [The Modeling Tools version of Eclipse](http://www.eclipse.org/downloads/)

### Import the SPIFe projects from Github into Eclipse

1) From Eclipse top menu, navigate to "File" and select "Import..."

2) Expand the "Git" folder, select "Projects from Git" and click "Next"

![1-2](https://github.com/abencomo/images/blob/master/ImportFromGit_1.png?raw=true)

3) Select "Clone URI" and click "Next"

![1-3](https://github.com/abencomo/images/blob/master/ImportFromGit_2.png?raw=true)

4) In the "URI" field, enter the following: https://github.com/nasa/OpenSPIFe.git

5) The remaining necessary fields should auto-fill, then click "Next"

![1-5](https://github.com/abencomo/images/blob/master/ImportFromGit_3.png?raw=true)

6) In the "Branch Selection" dialog, "master" should already be checked so click "Next"

7) In the "Local Destination" dialog, set the directory for the location destination and click "Next"

8) Now ensure "Import Existing Projects" is selected and click "Next"

![1-8](https://github.com/abencomo/images/blob/master/ImportFromGit_4.png?raw=true)

9) Import all the projects, check click "Next" and then "Finish"

![1-9](https://github.com/abencomo/images/blob/master/ImportFromGit_5.png?raw=true)

NOTE: After the projects have been imported, the Problems view will show errors.  That is okay, we will clear them out in the next section.

### Select the SPIFe target definition

1) From Eclipse top menu, navigate to "Window" and select "Preferences..." (On OSX: Eclipse > Preferences...)

2) Type "target" in the search box, select the SPIFe target, and click "Edit..."

![2-2](https://github.com/abencomo/images/blob/master/Target_1.png?raw=true)

3) It will take a few seconds to retrieve the required bundles from the eclipse.org site.  Once it completes, then the dialog should list the target content as shown below.  If there are not errors, then click "Finish" and "OK" on Preferences dialog.

![2-3](https://github.com/abencomo/images/blob/master/Target_Bundles.png?raw=true)