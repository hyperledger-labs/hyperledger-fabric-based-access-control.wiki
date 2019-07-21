Invoke.js records a new attribute in JSON format on the ledger. 
By default, invoke.js records subject attributes on the ledger by calling the 'recordAttribute' transaction on line 46. It can update attribute, record policy, update policy by calling related transactions.  
    node invoke.js
It asks for a key to use as an attributeKey and the attribute in the JSON format.

One can use https://www.browserling.com/tools/remove-all-whitespace to remove the spaces for entering the json data, as in: {user:{department:computer,supervisor:john,dob:'1997-11-12',lab:HCI}}
