## Installing and configuring the myMIS Connector

1. Obtain the connector's installer from [http://www.numbersbelieve.com/deploy](http://www.numbersbelieve.com/deploy).

2. In a tenant of the platform, create a connector by accessing Administration > Connectors > Create. 
There, give a name to it, and save it.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/1.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/1.png)

3. Access the connectors' list and download the license file (License.lic, see red highlight in image), and copy the code.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/2.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/2.png)

4. In the installer, locate the path to the downloaded license.lic file, as well as the code you copied, and input the URL of the subscription's api (e.g. https://wsmymis<random string>.azurewebsites.net/api/)

5. After installing, you may need to edit the configuration file of the connector. It may be necessary to configure the Plugin section to add the path to folders with DLLs - for example, you may want to add a folder with the DLLs to connect to a specific system that you then reference in scripts that communicate with that system.

6. The connector is ready to use. There are two ways of executing it: via console, by running the MyMis.Connector.exe, and via the Windows service automatically installed. The first case is ideal for development, but for production applications the service is a better option. Logs in the console mode are seen directly in the console, and in the service they go to the Event Viewer.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/3.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/e5eacf708a904f7081226cab53ce4ae265861512/DeploymentTutorial/3.png)