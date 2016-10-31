## Exercises

1. It is not correct to integrate documents directly into an external system without checking consistency. For example, if the integration is successful, but there is a network problem that causes the message back to the platform to never be delivered, the next time you want to approve the document, it could integrate twice.

    1.1. How would you solve this in this context? Hint: the "document" object contains several fields that identify the original document.

    1.2. Implement the change in 1.1 into the script, by adding an extra column to represent the attribute you selected, and having the script verify if that document has already been integrated. Make sure that the integration is skipped, but the message to the platform is still returned as OK.

2. We defined that integration would only happen when the document is created. What about on edits? 

  2.1. Have the script handle this case. If the document is already integrated, you can perform an UPDATE instead of an INSERT. See 1.2.

  2.2. Alternatively, this could happen if you could submit multiple documents for the same task. How would you handle it then? Hint: The task would need a unique identifier.

3. The approval system we defined depends on the submitting user to know exactly who he wants to approve this document. The platform supports better ways to solve this problem.

  3.1. Add to the company an attribute representing that company's approver. Make the approval stage use that approver instead.

  3.2. Some people are too important to need their documents approved! If the person who submitted the document is the approver, it doesn't make sense that he would have to approve the document. Use the platform's Evaluate Execution field to avoid this.

4. The message the user sees on the platform when integrating can be customized. Enrich the default "Integration Successful!" message to add some data about the task that was integrated.