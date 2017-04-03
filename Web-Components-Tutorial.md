## Introduction

This tutorial is designed to add an IBAN (International Bank Account Number) field to an Agent entity on the platform, and provide a different way for the input of that number than what the platform natively supports, as well as performing validation on that IBAN, all using a HTML/JavaScript Web Component.

This tutorial will drive you to explore the possibilities in the OMNIA platform to extend the default behavior of the user interface.

## Prerequisites

This tutorial assumes that you have created a tenant based on the OMNIA **Modeling Template**, and are using a user with modeling privileges (preferably not the subscription's master account) to access this tenant. See [this page](Creating-A-Tenant) to assist in tenant creation.

This tutorial also requires an understanding of the concepts driving the platform, which are described in [this page](Platform-Introduction).

_If you are performing this tutorial on top of a tenant that was already used to execute a previous tutorial, when there is an instruction to create an Entity and then perform further operations on that entity, if you already created one with the given name, you can reuse the one that already exists._

Download the JavaScript files that can be found in this tutorial's folder:

1. [Validate IBAN](https://raw.githubusercontent.com/numbersbelieve/omnia/master/media/WebComponentsTutorial/WebComponents/IBANValidator.js) that will be used to validate the input data provided by the user, and compose a differently-styled form.

## Adding an IBAN

1. Start by accessing the Modeler.

   1.1. Open the left-side context menu (click in arrow next to the name of the tenant you are currently on)

   1.2. Choose the option Modeler

2. Through the top navigation menu, access **Entities > Agents**. Create an **Agent** Type (**Add new** button), and set its Code and Name to **"Customer"**.

3. Add an **Attribute** to **Customer**, under **General**, with the Code and Name of **IBAN**, of type **Text**.

   3.1. In the **Behavior** tab, remove the **Required** checkbox.

   3.2. In the **Interface** tab, remove the **Visible** checkbox.

4. **Save** the **Customer** **Agent**.

5. Access **Other > Web Components** in the menu. Create a Web Component with the name **IBANValidator**, and upload IBANValidator.js that you downloaded at the start of this tutorial.

6. Access **Entities > Agents** again, and edit the **Customer** agent.

    6.1. In the **General** tab, add a **UIElement** with the Code and Name **PaymentType**, of type **WebComponent**. Identify **IBANValidator** when selecting the Component.

    6.2. Make sure that the **PaymentType** element, in **Interface**, is set to a Size of 10, so that it has its own row.

7. **Save** the **Customer** **Agent**.

8. Access the application. Go to **Configurations > Customer > Create** and access the customer creation form.

9. Input an invalid IBAN. Verify the form displays an error.

10. Input a valid IBAN (for example, you can try one of the following: PT50123443211234567890172, GB29NWBK60161331926819, ES9121000418450200051332, FR1420041010050500013M02606). The platform lets you save as normal.

## Next Steps
This is the last tutorial in our current proposed order. If you skipped any of the others, now is a good time to go back and check them out! Otherwise, just start developing in the platform - there is no better way to learn than to start working on that project you've just gotten proposed.

If you haven't done the [Cloud Extensibility Tutorial](Cloud-Extensibility-Tutorial), you should take the opportunity to do so, as its example case is similar to the one shown in this tutorial, but the validation is performed in a C# script instead of in a JS web component.