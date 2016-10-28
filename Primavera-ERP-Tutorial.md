## Introduction

This tutorial is designed to build an application to perform order management for a company. The requirements are that employees can register purchase orders, as well as their receptions and that the purchase orders are integrated into an external system (**Primavera ERP**).

## Prerequisites

This tutorial assumes that you have created a tenant based on the myMIS **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

You will also need an installation of the myMIS Connector. The installation and configuration process is described in [this tutorial](Connector-Configuration).

It assumes you have access to a template which includes the configurations for the Primavera ERP. If you do not have access to one, but you have an installation of the ERP, please contact us.

## Steps

Begin by following the [Modeling tutorial](Modeling-Tutorial). After the Purchase Management application from that tutorial is complete, here we will add integration into an external system to its orders:

1. Access the application. Create a connector, in **Administration > Connectors**, and configure your myMIS Connector to use its endpoint and license file.

  For help with configuring the connector, see [this tutorial](Connector-Configuration).

2. Configure the **Primavera** external entity to access your ERP using this connector.

  [![](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/1.png)](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/1.png)

3. Create at least one **Item** and **Supplier** whose codes in the platform match to codes that exist in the Primavera ERP system.

4.  Access the modeler, and create an external entity with the code **GetERPItem**. It should have the following parameters:

  * **Query:**

        SELECT Artigo, Descricao
        FROM Artigo

  * **Query Key Parameter:**

      Artigo

  * **Script:**

     Upload the [RemoteQuery.cs](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/master/PrimaveraTutorial/Scripts/RemoteQuery_V2.cs) file.

  [![](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/2.png)](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/2.png)

5. Test the connector by accessing the external entity you just created and verifying if the list of articles shows up.

6. Access the modeler again. Now we are going to write to the ERP instead of just reading. Access **Scripting** in the menu, and create an Extensibility Script named **PurchaseOrder** with the following configuration:

  * **External System:**

    Primavera

  * **Entity:**

    Interaction -> PurchaseManagement -> PurchaseRequest

  * **Action:**

    State transition -> After -> ManagerApprove to Completed

   * **Files:**
   
    Upload the [PurchaseOrder.cs](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/master/PrimaveraTutorial/Scripts/PurchaseOrder_V2.cs) file, set to Remote execution.

  [![](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/3.png)](https://raw.githubusercontent.com/numbersbelieve/myMIS-Tutorials/5a357f9c6c08223070fb42bfccb9983dc965b5bd/PrimaveraTutorial/Images/3.png)

7. Access the application, and create and approve a new **PurchaseOrder** document, using an **Item** resource that has the same code as an ERP article, and a **Supplier** that has the same code as an ERP supplier. Verify in the ERP that the document is integrated successfully.

## Next Steps
There are a set of exercises associated with this tutorial you can follow to improve the produced application and your knowledge of the platform. See [the exercises page](Primavera-ERP-Tutorial-Exercises).

You can continue the tutorials by performing [the SQL tutorial](SQL-Tutorial). 
