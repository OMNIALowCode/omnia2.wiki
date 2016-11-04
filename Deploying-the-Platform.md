## Introduction

If you would like to try out the **myMIS Platform**, we have developed an **Azure Resource Manager** template that allows you to deploy to your own Azure subscription a version of our platform for you to use.

## Prerequisites
A **Microsoft Azure** subscription.

In case you do not have access to an Azure subscription, you can utilize a **[Free Trial](https://azure.microsoft.com/en-us/free/free-account-faq/)**, or one of Microsoft's credit offers (such as for having a [Visual Studio subscription](https://azure.microsoft.com/en-us/pricing/member-offers/msdn-benefits-details/)).

Optionally, a **SendGrid** account. The platform can use this account to send emails, and we recommend this configuration, as there are a number of platform features that only work with it configured (notification emails, password recovery, creating users without passwords...). 

We do not deploy SendGrid automatically, follow [this tutorial](Configuring-SendGrid) to assist you in creating a (free) SendGrid account in your Azure subscription.

## Steps

1. Access the [deployment page](http://www.numbersbelieve.com/mymis) on the NumbersBelieve website.

  This page describes what will happen throughout the deployment, such as the resources which will be created and points of interest the user should pay attention to.

2. Click the Deploy to Azure button. This button will open the Azure Portal. 

  Make sure you are already in the **directory** you want to deploy the platform onto - the resource groups and subscription can be selected, but directory changes will require going back and pressing the button again.

3. Here, you can see the Template Deployment page Microsoft provides for the Azure Portal. You can select an existing resource group for the platform to be installed into, or create a new one. In this page, you need to fill the parameters with valid data:

  * The **SQL Server Admin Password** will be used for creating the SQL server the platform uses. It will also be used as the default password of any SQL users created. Ensure it is compliant with [SQL Server Guidelines](https://support.microsoft.com/en-us/kb/965823).

  * The **SendGrid** Email, User and Password are related to the platform's email configurations. See [this tutorial](Configuring-SendGrid) for help configuring.

    _A limitation of the Azure Portal is that you cannot leave these fields empty. If you choose not to use SendGrid, you can fill these with any text._

  * The **Administration Email** is the email that is used to log onto the platform. The default email is master@mymis.biz. 

    If you submit a different email, the new administration user will be automatically created and have 'master' privileges over all the subscription - please ensure, in this case, you deactivate the old master user, or at least change their password. 

    _New administration users are always created with the default password 'adminadmin'._

  * The **Customer ID** and **License Key** are sent to the email you provide when you click the Deploy to Azure button on the platform, and uniquely identify you.

4. Please read the **Azure Marketplace** Terms and Conditions and, if you agree with them, move on through the "Purchase" button. At this step, the deployment of the platform's resources will begin.

5. In five to ten minutes, the deployment will finish. You can follow its progress through accessing the Resource Group and clicking the "Last Deployment" option, or through the notification feature on the Azure Portal.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/4.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/4.png)

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/6.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/6.png)

6. When the deployment finishes, the progress may not be updated automatically. To verify it is done, even if the notification does not yet say "deployment was successful", the Operation Details when you click through to the deployment will show all the steps as completed, with a green checkmark.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/8.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/8.png)
 
7. Now, you can access the deployed website. Select the resource group and verify that it informs you the deployment was successful. Open the website (it is named wsmymis followed by a random string). Click the Browse button to open it, and you should be ready to start using the platform!

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/9.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/DeploymentTutorial/9.png)
  
## Next Steps
Begin by [creating a tenant](Creating-A-Tenant). After you complete that process, you can start modeling. We recommend you begin with [the modeling tutorial](Modeling-Tutorial).