Two concerns:
- Access to data held by PDP systems
- Enabling access to PAWS's Salseforce instance

***


1. Who would be in a position to detect a breach?

***
2. How would one detect a breach - what would it look like?

***
3. What are the ways to access the system/data?_   
_- Log into website (Password leak, brute-forcing, exploit login process)_   
_- Via CfP k8s administrative access_  
_- Via PAWS Salesforce instance_  
***
4. Which access methods are easiest to allow access by an unauthorized person?   
_- PDP website has only password protection (no TOTP, 2FA,  IP whitelists)_    
***
5. What data could be collected? What would the value be?  
_- PDP: Names, addresses, email addresses_   
_- PAWS SF: ?_  

***
6. How can we minimize the data available within PDP to unauthorized users?  
_- We could truncate all tables (except volgistics) after match and push process_    
***
7. Assuming a detected breach, who at PAWS should be contacted?

***
8. What actions should be taken if a breach is detected?