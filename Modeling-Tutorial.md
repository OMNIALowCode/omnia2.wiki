## Introduction

This tutorial is designed to build an application to perform order management for a company. The requirements are that employees can register purchase orders, as well as their receptions.

## Prerequisites

This tutorial assumes that you have created a tenant based on the myMIS **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

## Modeling the problem

1. Start by entering the **Modeler**, and following its prompts to create an **Agent** called **Supplier**, and a **Resource** called **Item**. You do not need to customize them for now.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/1.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/1.png)

2. Through the menu, access **Processes and Interactions**. Create a process called **PurchasesManagement**.

3. Create an interaction under the process you just created, called **PurchaseRequest**.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/3.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/3.png)

  The interaction should not have any transactional entities in Summary, but it will have one in Details:

  3.1.  Create a **Commitment** in the Details section with the code **GoodsPurchaseRequest**. It should be of Increment kind, representing a transaction of the resource Item between the Provider supplier and the receiver myCompany.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/4.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/4.png)

  Save the interaction.

4. Leave the modeler by entering the application. We will now proceed to add some data.
  
5. Create a **myCompany**, in **Configurations > myCompany**.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/5.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/5.png) 

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/6.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/6.png)

6. Follow the same process to also create an **Item** and a **Supplier**.

7. After creating the company, the **Purchase Management** section will show up in the menu. Access the **Purchase Request > Purchase Management > Create** option. See that the entities you just created are possible to select in the relevant fields (click to expand).
´
  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/7.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/7.png)

## Improving usability

1. Next, we will improve the application's usability. Go back to the modeler, and edit the **PurchaseRequest** interaction, through **Processes and Interactions** in the menu. 

  1.1. Add a new attribute to its header (the General section), named **Supplier**. This attribute should be of type **Other Entity**, with the entity kind being **Agent** and type being **Supplier**.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/8.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/8.png)

  1.2. Make the following edits to the **GoodsPurchaseRequest**'s **ProviderAgent** field:

  *  Define a formula in its **Formula** field to assign the value of the previously created Supplier attribute. You can use the selector or type in =[Document.Supplier]
 
  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/9.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/9.png)

  * Make it **not visible**.
  
  1.3. Set the ReceiverAgent field also to be **not visible**.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/10.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/10.png)

  1.4. Go back to the application and verify that it looks much more readable _(click to expand)_.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/11.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/32c5f107803363a06c06db17ff726d72198a02e8/ModelingTutorial/Images/11.png)

## Adding an approval flow

1. Go back to the modeler, and start by creating a new Agent, **Employee**, through **Entities > Agents**. Make sure this agent has the **Allow Users** parameter set to true. This will allow a user's account on the platform to be automatically mapped to an instance of this entity.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/12.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/12.png)

2. Also in **Entities > Agents**, edit the **myCompany** agent, and add a new attribute to it, of type **Other Entity** and representing an **Employee** agent. Name the attribute **Manager**.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/13.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/13.png)

3. Go back to the application, and create an Employee, in **Configurations > Employee**.

4. Edit the company you are using, and make its **Manager** the Employee you just created.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/17.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/17.png)

5. Access **Administration > Security Configurations > Users > List**, and edit your current user to be associated with the Employee (If you are using the platform's administrator account, you will need to create a new user for this step).

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/14.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/14.png)

6. Go back to the modeler, and access the **Configure Approval Stages** option for the **PurchaseRequest** interaction. 

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/15.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/15.png)

  We are going to add a flow of approvals consisting of three distinct approval stages:

  * **Pending**, the start stage. Its next stage when approved will be ManagerApprove;

  * **ManagerApprove**, the stage where the approval is performed. You need to define an approval rule here, with the Assign To being Company.Manager.User, and mark the Goods Purchase Request commitment as the commitment to approve, in the To Approve section. Its next stage when approved will be Completed, and when rejected will be Pending.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/16.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/16.png)

  * **Completed**, the end stage.

7. Go back to the application, and create a new Purchase Request. Here, the button **Submit for Approval** will appear. Submit an interaction for approval.

8. Access the **Manager Approve** option under the Purchase Request, and approve the request you just submitted.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/18.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/18.png)

## Request fulfillment
1. Access the modeler. Create a new interaction (**GoodsPurchaseReceipt**) under the PurchasesManagement process. Just like the previous interaction, have no entity in Summary, and, in the Details:

  1.1 Create an **Event** with the code **ItemReceipt**, of Increment type, between the provider agent Supplier and the receiver agent myCompany, transactioning the resource Item.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/19.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/19.png)

2. Access the **Configure Fulfillments** option for the interaction you just created. 

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/20.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/20.png)

  Select the **ItemReceipt** event, and select the commitment **GoodsPurchaseRequest** as the one you want to fulfill. The options will be filled in by default.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/21.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/21.png)

3. Go back to the application. Submit a new **Goods Purchase Receipt** interaction, and note the Import option. 

  Use it to satisfy the commitment you approved in the last section. If you create a new goods receipt afterwards and access the Import button again, the commitment will show up as fulfilled.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/7826bc12bd9144702d492595931f4e3aceb4c1af/ModelingTutorial/Images/27.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/7826bc12bd9144702d492595931f4e3aceb4c1af/ModelingTutorial/Images/27.png)

## Customizing lists 
1. Access the modeler. Select the **PurchaseRequest** interaction, and access its **Configure Views** screen. Create a new view, named **Pending Purchase Requests**, with the following settings:

  1.1. Add the **NumberSerieCode**, **Number**, **DateCreated**, **Supplier** _(Agent:#Supplier.Code)_, **CompanyCode** _(Agent:Company.Code)_ and **ApproverEmail** fields to the list. The ApproverEmail field will have to be entered manually, but the others are available from the selector. Add labels to identify these fields.

  1.2. In the **Data filtering** tab, add the condition **ApprovalStageCode='ManagerApprove'**

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/22.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/22.png)

  1.3. Access the tab **Operations**, and make all operations unavailable except for Approve.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/b8875185619d4e1116f1420b4daac859d78aa5f1/ModelingTutorial/Images/24.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/b8875185619d4e1116f1420b4daac859d78aa5f1/ModelingTutorial/Images/24.png)

2. In **Data Visualisation > Dashboards**, create a Dashboard named **Homepage**. Add a **List** type element to it, identifying the list you just created, and setting it to size 12, row 1 and column 1.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/23.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/23.png)

3. Access the application again, and submit a new **Purchase Request** for approval. Verify that it is seen in the **Dashboard** you just created.

## Security configurations
1. First, create a role named **SubmittingUser**. This role should have access to **Data Access** and **List** on every entity and interaction. For the Purchase Request and Goods Purchase Receipt interactions, they should also have access to **Create** and **Edit**, as well as the default list for those operations.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/25.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/25.png)

2. Create a new user, utilizing this role. Login with them (preferrably on a separate browser) and verify what options they have access to. Submit a **PurchaseOrder** and approve it with your modeling user.

  [![](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/26.png)](https://github.com/numbersbelieve/myMIS-Tutorials/raw/f56adb894a0454df0511cb910139b740aa917557/ModelingTutorial/Images/26.png)

## Next Steps
There are a set of exercises associated with this tutorial you can follow to improve the produced application and your knowledge of the platform. See [the exercises page](Modeling-Tutorial-Exercises).

See [the Primavera tutorial](Primavera-ERP-Tutorial) if you want to add integration into an external system to this tutorial. Otherwise, you can continue the tutorials by performing [the SQL tutorial](SQL-Tutorial). 

## Exercises

See [the exercises page](Modeling-Tutorial-Exercises) for this tutorial.

