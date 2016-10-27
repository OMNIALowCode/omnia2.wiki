1. Imagine that instead of defining a single supplier per document, we changed the purchase order's logic to allow users to define a supplier per line. How would you change the script to work this way?

 Here is a code excerpt that can help.

        var groupedData = document.Commitments.GoodsPurchaseRequest.GroupBy(b => new { b.Attributes.Provider }).Select(c => c);

2. Add an integration to the GoodsReceipt that generates a document in the ERP too.

3. Parametrize the document type in the PurchaseOrder.cs script: 

  3.1. Add a field to the Company that represents this, and perform an API request to obtain its value.

  3.2. Define it in the External System, and use context["#FieldName"] to obtain its value.