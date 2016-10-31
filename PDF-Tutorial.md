## Introduction

This tutorial is designed to build a simple integration flow that exports an agent (Customer) from the myMIS Platform to XML, HTML and PDF formats.

## Prerequisites

This tutorial assumes that you have created a tenant based on the myMIS **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

You will also need an installation of the myMIS Connector. The installation and configuration process is described in [this tutorial](Connector-Configuration).

_If you are performing this tutorial on top of a tenant that was already used to execute a previous tutorial, when there is an instruction to create an Entity and then perform further operations on that entity, if you already created one with the given name, you can reuse the one that already exists._

## Exporting an entity to HTML

1. Start by accessing the **Modeler**.

  1.1. Open the user menu (click in the user name, placed in the top-right corner)

  1.2. Choose the option **Modeler**

2. Following the prompts to create an agent called Customer. You do not need to create a Resource, as we will have no interactions for this example.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/1.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/1.png)

3. In **Entities > Agents**, edit the agent Customer, and add the following attributes to it:

  3.1. **ContractStart** and **ContractEnd**, of type **Date**
  
  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/2.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/2.png)
  
  3.2. **Address**, of type **Text**
    
  3.3. **FinancialID**, of type **Text**

  3.4. **Supplier**, of type **Other Entity > Agent > myCompany**

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/3.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/3.png)
  3.5. Save the changes
4.  Access **External > Systems** in the menu, and create an external system called **ExternalSystem**, which will represent the server where we want to export our customers' files. Before saving the external system:

  4.1. Add a default value (for example, 1) to the **SystemVersion** attribute, and make it **not Visible**. It is not necessary for this example.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/4.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/4.png)

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/5.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/5.png)

  4.2. Make the **Username** and **Password** fields also **not Visible** (we won't need them for this example)

  4.3. Add a new attribute, **FilePath**, of type **Text**

5. Access the application. Create a connector, in **Administration > Connectors**, and configure your **myMIS Connector** to use its endpoint and license file.

  For help with configuring the connector, see [this tutorial](Connector-Configuration).

6. Create a **myCompany**, in **Configurations > myCompany**.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/12.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/12.png)
  
7. Access **Configurations > ExternalSystem** and create an instance of the external system that uses this connector. Define the external machine's path where you want your documents to be saved to in the **FilePath** attribute.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/6.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/6.png)

8. Access the modeler again. Access **Scripting** in the menu, and create an **Extensibility Script** named **Create Customer File** with the following configuration:

  * **External System:**

    ExternalSystem

  * **Entity:**

    Agent -> Customer

  * **Action:** 

    Create -> After

  * **Files:**
   
    Upload the [CustomerHTML.cs](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Scripts/CustomerHTML_V2.cs) file, set to Remote execution.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/7.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/7.png)

9. Access the application, and create a new **Customer**. Verify that the HTML file is exported to the folder you defined in step 6.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/8.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/8.png)

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/9.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/9.png)


## Exporting an entity to PDF
First, you will need to configure your remote machine to have the necessary DLLs. This script was tested by extracting the HtmlRenderer.dll, HtmlRenderer.PdfSharp.dll and PdfSharp.dll from the package available at  https://www.nuget.org/packages/HtmlRenderer.PdfSharp/1.5.0.6

Either add those DLLs to the C:/DLLs/ folder, or edit the provided script to use a different folder. You can also use dynamic DLL references and add the folder to the paths in the Connector, but there is a higher probability of collisions with already installed DLLs.

1. Access the modeler. Access **Scripting** in the menu, and edit the **Create Customer File** extensibility script to use [CustomerHTMLandPDF.cs](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Scripts/CustomerHTMLandPDF_V2.cs) instead.

2. Access the application, and create a new **Customer**. Verify that the HTML file and PDF file are exported to the folder you defined.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/10.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/XMLTutorial/Images/10.png)

## Next Steps
There are a set of exercises associated with this tutorial you can follow to improve the produced application and your knowledge of the platform. See [the exercises page](PDF-Tutorial-Exercises).

To continue the tutorials, execute [the Extensiblility tutorial](Extensibility-Tutorial) next.