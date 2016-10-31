1. Create a script that exports an Interaction instead of an entity. Here you will not need to customize anything in the auxiliary script, as Interactions have a Company field by default.

2. Edit the script to add a CSS stylesheet to the XSLT transform. You can use XsltArgumentList.

3. The script is only being executed once. If the customer's address changes, for example, the files will become outdated. Make the necessary changes so that this does not happen.

4. The message being returned to the platform does not give very good feedback. Improve it by providing some details about the file produced, for example, the full file path.