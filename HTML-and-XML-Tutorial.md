## Introduction

This tutorial is designed to build a simple integration flow that exports an agent (Customer) from the OMNIA Platform to XML and HTML file, created in an on-premise machine.

## Prerequisites

This tutorial assumes that you have created a tenant based on the OMNIA **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

You will also need an installation of the OMNIA Connector. The installation and configuration process is described in [this tutorial](Connector-Configuration).

_If you are performing this tutorial on top of a tenant that was already used to execute a previous tutorial, when there is an instruction to create an Entity and then perform further operations on that entity, if you already created one with the given name, you can reuse the one that already exists._


Download the C# Scripts files that can be found in this tutorial's folder:

1. [Customer HTML](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Scripts/CustomerHTML_V2.cs) that will be used to create the HTML file in the on-premise system.

_We would like to invite you to open the C# Scripts and see that this is simple C#, that you can adjust to meet your needs. If you want to know more about OMNIA Scripting Extensibility and how you can use Visual Studio to script development, please take a look at the **Scripting** chapter from the [Modeling Manual](https://github.com/numbersbelieve/omnia/raw/master/media/Manuals/Modeling%20Manual.pdf)._

_This tutorial is undergoing updates for version 2.0 of the OMNIA Platform. The screenshots may not match what you see on the screen._

## Exporting an entity to HTML

1. Start by accessing the **Modeler**.

    1.1. Open the user menu (click in the user name, placed in the top-right corner)

    1.2. Choose the option **Modeler**

2. Through the top navigation menu, access **Entities > Agents**. Create an **Agent** Type (**Add new** button), and set its Code and Name to **"Customer"**.

  [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/1.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/1.png)

3.  Using the option _Add Attribute_ in the Attributes section, add the following attributes to it:

    3.1. **ContractStart**, of type **Date**
    
    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/2.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/2.png)

    3.2. **ContractEnd**, of type **Date**
    
    3.3. **Address**, of type **Text**
        
    3.4. **FinancialID**, of type **Text**

4. **Save** the **Customer** entity.

5.  Access **External > Systems** in the menu, and create an external system called **ExternalSystem**, which will represent the server where we want to export our customers' files. Before saving the external system:

    5.1. Add a **Default Value** (for example, *1*) to the **SystemVersion** attribute.

    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/4.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/4.png)

    5.2 Make the **SystemVersion** attribute **not Visible**, in the **Interface** Tab, because it's not necessary for this example.

    5.3 Accept the changes.

    5.4. Edit the **Username** attribute and make it not **Visible**, in the **Interface** Tab.

    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/5.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/5.png)

    5.5. Edit the **Password** attribute and make it not **Visible**, in the **Interface** Tab.

    5.6. Add a new attribute, **FilePath**, of type **Text**.

    5.7. **Accept** the changes to the **FilePath** attribute.

    5.7. **Save** the External System.

6. Access the application. 

7. Create a connector, in **Administration > Connectors**, and configure your **OMNIA Connector** to use its endpoint and license file.

  For help with configuring the connector, see [this tutorial](Connector-Configuration).

8. Create a **myCompany**, in **Configurations > myCompany > Create**.
    
    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/12.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/12.png)
  
9. Access **Configurations > ExternalSystem > Create** and create an instance of the external system that uses this connector. 

  Define the external machine's path where you want your documents to be saved to in the **FilePath** attribute.

    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/6.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/6.png)

10. Access the modeler again.

    10.1. Open the user menu (click in the user name, placed in the top-right corner)

    10.2. Choose the option Modeler 

11. Access **Entities -> Agents** in the menu. Select the Customer agent, and access the **Configure Scripts** button. Press Add new, and create an **Extensibility Script** named **Create Customer File** with the following configuration:

    * **External System:** *ExternalSystem*

    * **Entity Kind:** *Agent*

    * **Entity Type:** *Customer*

    * **Execution Moment:** *Create -> After*

    * **Files:** Upload the [CustomerHTML.cs](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Scripts/CustomerHTML_V2.cs) file, set to **On-premise** execution.

        [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/7.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/7.png)

12. Access the application.

13. Create a new **Customer**.

    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/8.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/8.png)

14. Verify that the HTML file is exported to the folder you defined in *step 9*.

    [![](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/9.png)](https://github.com/numbersbelieve/omnia/raw/master/media/XMLTutorial/Images/9.png)

## Next Steps

To continue the tutorials, execute [the Extensiblility tutorial](Cloud-Extensibility-Tutorial) next.