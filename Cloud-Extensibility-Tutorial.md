## Introduction

This tutorial is designed to add an IBAN (International Bank Account Number) field to an Agent entity on the platform, and add a script written in C# that validates that number, as a sample of what the cloud-side extensibility can be used for.

This tutorial will drive you to explore the Extensibility possibilities from myMIS.biz besides the on-premises scripts.

## Prerequisites

This tutorial assumes that you have created a tenant based on the myMIS **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

_If you are performing this tutorial on top of a tenant that was already used to execute a previous tutorial, when there is an instruction to create an Entity and then perform further operations on that entity, if you already created one with the given name, you can reuse the one that already exists._

Download the C# Scripts files that can be found in this tutorial's folder:

1. [Validate IBAN](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/ExtensibilityTutorial/Scripts/Validate_IBAN.cs) that will be used to validate the input data provided by the user.

_We would like to invite you to open the C# Scripts and see that this is simple C#, that you can adjust to meet your needs. If you want to know more about myMIS Scripting Extensibility and how you can use Visual Studio to script development, please take a look at **External system integration scripts** chapter from the [Modeling Manual](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/Manuals/Modeling Manual.pdf)._


## Validating an IBAN

1. Start by accessing the Modeler.

   1.1. Open the user menu (click in the user name, placed in the top-right corner)

   1.2. Choose the option Modeler

2.  Through the top navigation menu, access **Entities > Agents**. Create an **Agent** Type (**Add new** button), and set its Code and Name to **"Customer"**.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/1.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/1.png)

3. Add an attribute to **Customer** with the Code and Name of **IBAN**, of type **Text**.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/2.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/2.png)

4. **Save** the **Customer** **Agent**.

5.  Access **External > Systems** in the menu, and create an external system called **ExternalSystem**. This will not be used directly, but is necessary for script creation.

6.  Access **Scripting** in the menu, and create an **Extensibility Script** named **Validate IBAN** with the following configuration:
    * **External System:** *ExternalSystem*

    * **Entity Kind:** *Agent*

    * **Entity Type:** *Customer*

    * **Action:** *UI Trigger*

    * **Files:** Upload the [ValidateIBAN.cs](https://raw.githubusercontent.com/numbersbelieve/myMIS.biz/master/media/ExtensibilityTutorial/Scripts/Validate_IBAN.cs) file, set to Local execution.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/3.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/3.png)

7. Save the Extensibility Script

8. Access **Entities > Agents**, and edit the agent Customer. Edit the **IBAN** attribute, and add to it a Triggered Action with the following configuration:
  * **Type:** *Execute a blocking script*

  * **Script:** *ValidateIBAN*

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/4.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/4.png)

9. Confirm the changes to the attribute using the Accept button

10. Save the changes.

11. Access the application. Go to **Configurations > Customer > Create** and access the customer creation form.

12. Place an invalid IBAN. Verify the platform gives you a warning.
 
  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/5.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/5.png)

13. Place a valid IBAN (for example, you can try one of the following: PT50123443211234567890172, GB29NWBK60161331926819, ES9121000418450200051332, FR1420041010050500013M02606). The platform lets you save as normal.

  [![](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/6.png)](https://github.com/numbersbelieve/myMIS.biz/raw/master/media/ExtensibilityTutorial/Images/6.png)

## Next Steps
This is the last tutorial in our current proposed order. If you skipped any of the others, now is a good time to go back and check them out! Otherwise, just start developing in the platform - there is no better way to learn than to start working on that project you've just gotten proposed.

