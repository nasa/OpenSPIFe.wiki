### Prerequisites
If you don't have these tools installed, then download and install the following resources:
* [Java SE 7 JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
* [The Modeling Tools version of Eclipse Kepler (4.3.2)](http://www.eclipse.org/downloads/)

---
### Import the SPIFe projects from Github into Eclipse

1) From Eclipse top menu, navigate to "File" and select "Import..."

2) Expand the "Git" folder, select "Projects from Git" and click "Next"

![1-2](https://raw.githubusercontent.com/abencomo/images/master/ImportFromGit_1.png)

3) Select "Clone URI" and click "Next"

![1-3](https://github.com/abencomo/images/raw/master/ImportFromGit_2.png)

4) In the "URI" field, enter the following: https://github.com/nasa/OpenSPIFe.git

5) The remaining necessary fields should auto-fill, then click "Next"

![1-5](https://github.com/abencomo/images/raw/master/ImportFromGit_3.png)

6) In the "Branch Selection" dialog, "master" should already be checked so click "Next"

7) In the "Local Destination" dialog, set the directory for the location destination and click "Next"

8) Now ensure "Import Existing Projects" is selected and click "Next"

![1-8](https://github.com/abencomo/images/raw/master/ImportFromGit_4.png)

9) Import all the projects, check click "Next" and then "Finish"

![1-9](https://github.com/abencomo/images/raw/master/ImportFromGit_5.png)

>NOTE: After the projects have been imported, the Problems view will show errors.  That is okay, we will clear them out in the next section.

---
### Select the SPIFe target definition
The **Target Platform** is set of features and plugins that SPIFe depends on for compiling, testing, and running. It allows you to run and test SPIFe against dependencies without installing them in your Eclipse development environment; which you may be already using to develop other applications.

The SPIFe target platform is defined in a target definition file named **SPIFe.target**, located inside the _**_feature_gov.nasa.arc.spife**_ project and it can set as the current target platform using the **Target Editor** or the Eclipse corresponding **Preferences** page.

1) From Eclipse Package Explorer, expand the _**_feature_gov.nasa.arc.spife**_ project and right click on the **SPIFe.target** file to display the context menu.  Then, select **Open With** and click on **Target Editor** option. 

![2-1](https://babelfish.arc.nasa.gov/confluence/download/attachments/40501832/Target_Editor.png?api=v2)

>Notice that it will take a few seconds for the editor to retrieve the required bundles from the eclipse.org site. This process will resolve all the specified requirements, possibly downloading them from remote repositories, and installing them in a separate place so that will not conflict with you Eclipse installation.

2) Then, click on the **Set As Target Platform** link located on the top right corner. That will trigger a full build of the workspace and fix the errors previously shown in the Problems view.

![2-2](https://babelfish.arc.nasa.gov/confluence/download/attachments/40501832/SetAsTargetPlatform.png?api=v2)

>NOTE: If the Target Editor shows broken locations, then it means you have a broken target definition probably caused by eclipse workspace cache (aka bundle pool) of the target bundles. Type "target" in the search box, select the SPIFe target, and click "**Edit...**"



3) It will take a few seconds to retrieve the required bundles from the eclipse.org site.  Once it completes, then the dialog should list the target content as shown below. If that is the case, then click "Finish" and "OK" on Preferences dialog. Otherwise, if there are errors, then it means you have a broken target definition probably caused by eclipse workspace cache (aka bundle pool) of the target bundles.  To fix that go to step 4.

![2-3](https://github.com/abencomo/images/raw/master/Target_Bundles.png)

4) If the Target dialog looks like the one shown below, then you need to select the "../nebula/snapshot" target and click the "**Updated**" button.

![2-4](https://raw.githubusercontent.com/abencomo/images/master/Broken_Target_1.png)

The Target Content dialog should now look like the one shown on step 3 so complete that step.

---
### Launch SPIFe from Eclipse

1) From Eclipse top menu, navigate to "Run" and select "Debug Configurations..."

2) On the left side tree, select "SPIFe.product" under "Eclipse Application" and click "Debug"

![3-2](https://raw.githubusercontent.com/abencomo/images/master/Launch_Configuration.png)

If you see SPIFe as shown below, then **Congratulations!**  Your development environment is now set up.

![Launch](https://raw.githubusercontent.com/abencomo/images/master/SPIFeFirstLaunch.png)