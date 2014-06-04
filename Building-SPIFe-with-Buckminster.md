Buckminster (http://www.eclipse.org/buckminster/) is set of frameworks and tools for automating the building and assembling of components. It comes in two versions: one is to be installed in the IDE and the second one is to be used headlessly. We will use the former for the purpose of this documentation. However, a very nice feature of Buckminster is that it provides the same tools in both version environments. This means that the IDE builds and headless builds are performed the same way; you do not have to deal with multiple ways of building and the potential differences between build technologies.

### Installing Buckminster

To install Buckminster in your Eclipse IDE, you need to use the repository that corresponds to your Eclipse version. In our case, since we are targeting Kepler (Eclipse 4.3), we will use this url:

http://download.eclipse.org/tools/buckminster/updates-4.3

The three main features to install are: **Buckminster - Core**, **Buckminster - Git Support**, and **Buckminster - PDE**.

![1-1](https://babelfish.arc.nasa.gov/confluence/download/attachments/40501832/Buckminster_updates_site.png?api=v2)

Notice that if you are planning to create builds artifacts for multiple platforms, then you need to download the delta pack from Eclipse:

http://download.eclipse.org/eclipse/downloads/drops4/R-4.3-201306052000/download.php?dropFile=eclipse-4.3-delta-pack.zip

The zip file contains platform specific executables so for example, you can build SPIFe for Linux on a Windows system. To accomplish that, then you need to add the Delta Pack to the **SPIFe.target** defined inside the **__feature_gov.nasa.arc.spife_** project. Open the target file with Target Editor and add to the Target Definition the location of the folder where you uncompressed the content the downloaded zip, as shown below.

![1-2](https://babelfish.arc.nasa.gov/confluence/download/attachments/40501832/Target_Editor.png?api=v2)

![1-3](https://babelfish.arc.nasa.gov/confluence/download/attachments/40501832/Target_Definition.png?api=v2)

***

### Building the Product

The _**_feature_gov.nasa.arc.spife**_ project already includes a **build** folder containing the **product.ant** file; which calls the p2.director ant task and it will be used for building the product.