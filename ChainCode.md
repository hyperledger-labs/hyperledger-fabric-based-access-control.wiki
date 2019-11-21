## System ChainCode!

AttributeBased is a chainCode written in javascript for our access control application. It includes a couple of transactions for storing subjects (recordSubject) and resources (recordResource) attributes, policies (recordPolicy), update attributes and policies (updateSUbject, updateResource, updatePolicy), policy decision point transaction (PDP), and query data from the ledger. 

PDP is a transaction that is responsible to decide on requested access permission based on recorded attributes and related policy using an attribute-based access control nodejs library (abac). 
