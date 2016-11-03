## Introduction

After you complete the first tutorial's steps, and create a basic purchases management application, this Advanced tutorial adds a request fulfillment logic, as well as customized lists and dashboards to it. It also explains the roles and security functions of the platform, allowing you to define multiple profiles for different types of users.

## Prerequisites

This tutorial assumes that you have created a tenant based on the myMIS **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

It is necessary to have completed the steps in the [Modeling tutorial](Modeling-Tutorial), as this tutorial builds upon it. 

## Request fulfillment

1. Through the top navigation menu, access **Processes and Interactions** and under the **PurchasesManagement** process, click in the option **Add Interaction** to create a new interaction with code **GoodsPurchaseReceipt** and name **Goods Purchase Receipt**.

2. Under the **Details** section, use the option Add new to create an **Event** with code **ItemReceipt** and name **Item Receipt**.
<br/>It should be of **Increment** kind, between the **provider Supplier** and the **receiver myCompany**, transactioning the **resource Item**.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/19.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/19.png)

3. **Save** the Interaction.

4. Go back to the modeler and through the top navigation menu access **Processes and Interactions**. Using the context menu to **GoodsPurchaseReceipt** interaction, select the **Configure Fulfillments** option.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/20.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/20.png)

  Select the commitment **GoodsPurchaseRequest** as the one you want to fulfill and click in **Add Fulfillment** option. The configurations will be filled in by default. 

Save the changes.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/21.PNG)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/21.PNG)

5. Go back to the application. Access the **Purchase Management > Goods Purchase Receipt > Create** option and submit a new **Goods Purchase Receipt** interaction. 

  Note the **Import** button. Use it to satisfy the commitment you approved in the last section. After click in the Import button, a list will be shown to select the Commitments to fulfill. Select the records you want to fulfill and save the interaction.

  If you create a new Goods Purchase Receipt afterwards and access the Import button again, the previous commitment will not show up, because it was already fulfilled.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/27.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/27.png)

## Customizing lists 

1. Go back to the modeler and through the top navigation menu access **Processes and Interactions**. Using the context menu to **PurchaseRequest** interaction, select the **Configure Views** option.

2. Add a new list, named **Pending Purchase Requests**, with the following settings:

   2.1. Add the **NumberSerieCode**, **Number**, **DateCreated**, **Supplier** _(Agent:#Supplier.Code)_, **CompanyCode** _(Agent:Company.Code)_ and **ApproverEmail** fields to the list. 
<br/>The ApproverEmail field will have to be entered manually (in the dropdown, select the option **Other**, and type in the value), but the others are available from the selector

   2.2. Add labels to identify these fields.

   2.3. In the **Data filtering** section, add the condition **ApprovalStageCode='ManagerApprove'**

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/22.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/22.png)

   2.4. Access the tab **Operations**, and make all operations unavailable except for Approve.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/24.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/24.png)

   2.5. **Save** the list.

3. In **Data Visualisation > Dashboards**, create a Dashboard named **Homepage**.

4. Mark the **Homepage dashboard** checkbox. 

5. Add a **List** type element to the dashboard, identifying the list you just created, and setting it to size 12, row 1 and column 1.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/23.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/23.png)

6. Save the dashboard

7. Access the application again, and submit a new **Purchase Request** for approval. Verify that it is seen in the **Dashboard** you just created by accessing the homepage or **Dashboards > Homepage**.

## Security configurations
1. In the application, access **Administration > Security Configurations > Roles > Create**, to create a role, named **SubmittingUser**. 

2. Set access to **Data Access** and **List** on every entity and interaction. 

3. For the Purchase Request and Goods Purchase Receipt interactions, they should also have access to **Create** and **Edit**, as well as the default view for those operations.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/25.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/25.png)

4. **Save** the created role.

5. Create a new user, accessing **Administration > Security Configurations > Users > Create**, utilizing this role. Login with them (preferrably on a separate browser) and verify what options they have access to. Submit a **PurchaseOrder** and approve it with your modeling user.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/26.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ModelingTutorial/Images/26.png)

## Next Steps
Continue learning about the platform by following through to the next tutorial, [the SQL tutorial](SQL-Tutorial). 

See [the Primavera tutorial](Primavera-ERP-Tutorial) if you want to add integration into a Primavera ERP external system to this tutorial.