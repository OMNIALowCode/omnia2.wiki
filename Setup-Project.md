### Omnia Extension - Setup Scripting Project

> File > New Project > Visual C# > Select 'Omnia Scripting Template' > Ok

After you follow the steps above, the following window which will help you setup your scripting project will appear.

[![](https://github.com/numbersbelieve/omnia/raw/master/media/OMNIAExtension/Images/Setup%20Project/Setup%20-%20Before Authentication.png)](https://github.com/numbersbelieve/omnia/raw/master/media/OMNIAExtension/Images/Setup%20Project/Setup%20-%20Before Authentication.png)

As it is possible to observe, there's four lists, in each you will be able to choose an item that will represent a configuration to your scripting project.

In the first list, you can choose the subscription in which you will choose the context to setup the scripting project.

After that, click on the **'Click here to authenticate..'** text. This command will direct you to your subscription's authenticating endpoint.

Once authenticated, your **Tenant**, **Entity Kind** and **Entity Type** lists will be populated, being the first items in each list chosen by default. You can now specify in which Tenant your context is located, and also which Entity Kind and Entity Type configurations you want to setup your scripting project with.

[![](https://github.com/numbersbelieve/omnia/raw/master/media/OMNIAExtension/Images/Setup%20Project/Setup%20-%20After Authentication.png)](https://github.com/numbersbelieve/omnia/raw/master/media/OMNIAExtension/Images/Setup%20Project/Setup%20-%20After Authentication.png)

After specifying the desired items to setup the project with, click the **'Ok'** button.

Once the **'Ok'** button is clicked, a new Omnia Scripting Project will be created.

The **Entity.cs** class will be downloaded from your Subscription platform. The **Program.cs** Endpoint and Tenant attributes will also be configured based on the configuration previously made.
