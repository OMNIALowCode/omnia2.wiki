1. Add additional logic to the IBAN script so that it validates more cases - a valid IBAN number may not always include a BBAN number (from the fifth to the last character) that is actually valid according to that specific country's rules.

  1.1. The Portuguese case (IBAN begins with "PT50") is described in pages 5 and onwards of [this document](http://www.bportugal.pt/en-US/pagamentos/InstrumentosdePagamento/IBAN/Documents/International%20Bank%20Account%20Number_en.pdf).

  1.2. Regular expressions for other countries can be found at [this URL](http://ht5ifv.serprest.pt/extensions/tools/IBAN/)