## Introduction

This tutorial is designed to model a very simple interaction in the myMIS platform, and use the myMIS Connector to register the documents created in that interaction into an external system (an SQL database).

## Prerequisites 

Prepare your database by executing both _.sql_ files found in this tutorial's folder:

1. [TutorialDatabase.sql](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/SQLTutorial/Scripts/TutorialDatabase.sql)
2. [TutorialDatabase - Sample Data.sql](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/SQLTutorial/Scripts/TutorialDatabase%20-%20Sample%20Data.sql)

## Modeling Entities

1. Start by accessing the Modeler.

   1.1. Open the user menu (click in the user name, placed in the top-right corner)

   1.2. Choose the option Modeler

2. Create an **Agent** Type (**Create now** button under the Agent tile) with the Code and Name **"Employee"** 

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/15.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/15.png)

3. Create a **Resource** Type with the Code and Name **"Hours"**

4. Through the top navigation menu, access to **Processes and Interactions**, click the **Add new Process** button and create a process with the code **"TaskManagement"** and the name **"Task Management"**. 

5. When the process is created, create an interaction under the process you just created using the option **Add Interaction**

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/22.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/22.png)

6. Set the code and name to **"Task"**. 

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/16.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/16.png)
  
7. Add an attribute (*option Add Attribute* in the Attributes section) to this interaction, with the Code and Name **"Description"**, of **Text** type.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/17.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/17.png)

8. Add an attribute, with code and name equal to **"Completed"**, of **True/False** (boolean) type.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/1.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/1.png)

9. Save the interaction.

## Model the SQL Server system

1. Access **External > Systems** in the  top menu

2. Create an external system (*option Add New*) with the Code **"SqlDatabase"** and the name **"Sql Database"**. This entity will represent the server containing our external database.

3. Edit the **"SystemVersion"** attribute.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/23.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/23.png)

4. Set the Default Value in the **Behaviour** Tab to *1*.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/2.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/2.png)

5. Hide the **"SystemVersion"** attribute unchecking the **Visible** flag in the **Interface** tab.
  
    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/18.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/18.png)

6. Confirm the changes to the attribute using the **Accept** button.

7. Add an attribute to this system, with the Code and Name **"SqlDb"**, of **Text** type. 

8. You can set its default value to *TutorialDatabase*, if you didn't change the database name in the scripts from the prerequisites.

9. Confirm the changes to the attribute using the **Accept** button.

10. Add an attribute to this system, with code and name equal to **"SqlServer"**, of **Text** type.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/3.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/3.png)

11. Save the External System and it will be created. 

## Connect to the SQL Server

1. Access to the Application clicking at your username at the navigation bar and then option **Application**.

2. Create a Company, in **Configurations > myCompany > Create**.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/19.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/19.png)

3. Set the **Code** and **Name** to **"myCompany"**

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/20.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/20.png)

7. Create a connector, in **Administration > Connectors > Create**. 

8. Set a name to your connector (for example: *SqlTutorialConnector*) 

9. Configure your myMIS Connector to use its endpoint and license file.
    
    *You can find more information about configuring the connector at [this tutorial](https://github.com/numbersbelieve/myMIS-Tutorials/wiki/myMIS-Platform-Deployment-and-Configuration).*

10. Ensure your SQL Database has a user with read and write privileges, for the platform to use.

11. Create a SqlDatabase external system mapping, in **Configurations > Sql Database > Create**, connecting the company you created to your SQL Database. 

  *The default Username and Password fields identify the user you want to login with, and the SqlDb and SqlServer represent the C# SQLConnection InitialCatalog and DataSource attributes, respectively.*

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/4.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/4.png)

## Reading data from the SQL Server

Now that we have a connection to the SQL Database ready, we can test the connector.

1. Go back to the Modeler using the side bar accessible when you click in your username, and select the option **Modeler**.

2. In the tenant list, edit the Tenant where you are working.

3. In the navigation bar click the **External > Entities** options 

4. With the **Add new** option create an external entity with code **"ExternalProject"** and name **"External Project"**.

5. Set the **Query** field:

          SELECT [Code]
                ,[Name]
                ,[BeginDate]
          FROM [dbo].[Project]
          WHERE [EndDate] IS NULL

 6. Identitfy the **Query Key Parameter** with: **Code**

 7. In the **Script file**, upload the *[SQLRemoteQuery_V2.cs](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/SQLTutorial/Scripts/SqlRemoteQuery_V2.cs)* file found in this tutorial's folder.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/5.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/5.png)

 8. Save the External Entity.
 
    *If the connection to the database fails (for example, you did not connect the connector yet), you will see a Warning (yellow) notification (at the navigation bar), informing you that the default view for this external entity was not created.* 

    *Even after correcting the problem that caused the connection failure, creation of the list is necessary, otherwise the application will not reflect all the data in the SELECT. To create this view, access the Configure Views option on the external entity, and add the Code, Name and BeginDate fields to the list you create. It should end up looking like the (default) list below.*

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/6.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/6.png)

11. In order to test the Sql Query and the Connection, go back to the Application and access the list of the ExternalProject, through **Configurations > External Project > List**. 

12. Verify the projects that show up are those you created in the initial setup.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/7.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/7.png)

## Configure Interaction to Write data to the SQL Server

1. Access to the account Modeler page.

2. Go to the **Processes and Interactions** option.

3. Edit the **Task Management** Interaction.
 
4. Add an attribute to the interaction with the Code **"TaskApprover"** and Name **"Task Approver"**

5. Set the Type to **Other Entity** and select the Entity Kind **Agent** and the Entity Type **Employee**.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/8.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/8.png)

6. Use the **Accept** button to confirm the changes.

7. Add a second **Other Entity** attribute, with Code and Name **Project**, of kind **External Entity** and type **ExternalProject**.

8. Save the changes to the Interaction.

9. Access to the Agents through **Entities > Agents**. 

10. Edit the **Employee** Agent. 

11. Prepare it for approvals, by marking the **Allow Users** checkbox at the **Other configurations** tab. 

    *This will allow a user's account on the platform to be automatically mapped to an instance of this entity.*

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/9.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/9.png)

12. **Save** the Employee entity.

13. Go to **Processes and Interactions**, and access the **Configure Approval Stages** option for the **Task** interaction.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/21.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/21.png)

    We are going to add a flow of approvals consisting of three distinct approval stages.

14. Add an Approval Stage with Code and Name **"Initial"** and click in the option **Add**

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/24.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/24.png)

15. Add an Approval Stage with Code and Name **"Approve"** and click in the option **Add**

16. Add an Approval Stage with Code and Name **"Completed"** and click in the option **Add**

17. Set the "Initial" Approval Stage:

    - As **Start Stage**
    
    - Set the Next Stage, when Approved to **Approve**.
    
18. Set the "Approve" Approval Stage:

    - Define an approval rule here, with the **Assign To** being *TaskApprover.User*
    
    - Its next stage when approved will be **Completed**

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/10.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/10.png)

19. Set the "Completed" Approval Stage as **End Stage**.

20. **Save** the approval stages.

21. Go back to the Application. Assign to an Employee the document's approver responsibility.

22. Create an Employee, in **Configurations > Employee > Create**.

23. Access **Administration > Security Configurations > Users > List**, and edit your current user to be associated with the **Employee** (If you are using the platform's administrator account, you will need to create a new user for this step).

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/12.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/12.png)

## Writing data to the SQL Server

After adding the approvals, we are going to add the script that integrates the Task in the SQL database, when the approver approves it. 

1. Access **Scripting** in the menu and create an **ExtensibilityScript** called **IntegrateTask**.

2. Set the Entity Kind to **Interaction** and select the Entity Type **Task**.

3. Set the **Moment** to **"After"**.

4. Set to execute on **State Transition** between **Approval** and **Completed**. 

5. It should have the [*SQLIntegrateTask_V2.cs*](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/SQLTutorial/Scripts/SqlIntegrateTask_V2.cs) file as its only script, set to execute on **Remote**.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/11.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/11.png)

6. **Save** the script. 

7. Go back to the application. 

8. Submit a new Task for Approval by accessing **Task Management > Task > Create**.

9. Fill the form and **Submit for Approval**.

10. Login with the user that you define as the Approver.

11. Approve the task, by accessing **Task Management > Task > Approve**.

12. Select the task and save it to Approve.

13. Click in the **Submit for Approval** option.

14. In your SQL database, verify if it is integrated successfully.

    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/13.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/13.png)

15. So that it is not necessary to manually access the SQL Server to see what tasks were integrated, access the modeler again, and, in **External > Entities**, create a new external entity named **ExternalTask**.

16. Set the **Query** field:

          SELECT [ID]
                ,[ProjectID]
                ,[Description]
                ,[Completed]
          FROM [dbo].[Task]

17. Identitfy the **Query Key Parameter** with: **ID**.
 
18. In the **Script file**, upload the  *[SQLRemoteQuery_V2.cs](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/SQLTutorial/Scripts/SqlRemoteQuery_V2.cs)* file found in this tutorial's folder.
    [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/5.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/SQLTutorial/Images/5.png)

19. Save the External Entity.

20. Go back to the application, and access the new list, through **Configurations > ExternalTask > List**, and see the task you just integrated.


## Next Steps
There are a set of exercises associated with this tutorial you can follow to improve the produced application and your knowledge of the platform. 
See [the exercises page](SQL-Tutorial-Exercises).

You can continue the tutorials by performing [the PDF tutorial](PDF-Tutorial). 