We have been using genAI extensively since the beginning of 2024 in developing this product.
In the process we have experimented with this in trying to improve various aspects our of engineering process.  

We have documented some parts and will continue to document more as we find time. We will keep updating this document. Please visit at regular intervals (weekly or fortnightly).

Here is an overview of the journey:
1. [Code Hygiene: Documentation, Unit Tests, Error Handling, Validations](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Double-the-Productivity-of-Large-Developer-Teams-by-Adopting-GenAI:-A-Practical-Guide#4-phase-1-best-practices-workshop-65-productivity-improvement)
2. Performance optimisations: Optimising speed, memory usage and/or IO
3. Framework configuration (React, node etc but applicable to any frameworks like laravel or Rails, springboot etc): Caching, security, general best practices 
4. Docker files: We created dockerfiles and used genAI to improve security and implment general best practices
5. Security: 
5.a: We used genAI to improve security in the configurations file: ngnix, mariaDB, typescript, elastic, keycloak and so on. i.e. hardening each independent piece of the software solution. (Also hardened all our dockers.)
5.b: We do not know too much about pen-testing and other stuff. We are using genAI to set up a separate security testing stage in our CI/CD pipeline. 
5.c: Our aim is to take help from genAI to implement the full security best practices as described here: https://github.com/OWASP/wstg/tree/master/document 
6. CI/CD: We have a very rudimentary CI/CD process but we already used genAI to improve our build files. We will be using genAI to configure a CI/CD best practices.
