## Note
Read this article in the context of our [journey in adopting genAI across our project](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Practical-Guide-to-improving-Enterprise-DevSecOps-Productivity-(by--2x%E2%80%903x)-using-genAI)

## History and Overview:
UDAN had a severe shortage of budget(self funded) and manpower. We had one senior engineer and a couple of interns. We were also completely new to Chrome extensions. We had no idea of Chrome Manifest V2/V3 etc. 
In addition, when we created an 'Enterprise Ready architecture', instead of being limited by the technologies we already knew, we picked the best technologies with long term view. We realised that we did not have adequate skill sets or experience in any of these technologies. Our Senior Engineer knew javascript and general web technologies but had never worked on React or Type Script. Java for backend APIs was the only place where we had an expert but he was part time. 

### ALL the below technologies were learnt for this project:
1. Typescript
2. React (and Redux) and Node
3. Chrome Manifest v2 and v3
4. Building Extensions
5. NEST
6. Keycloak
7. Jest
8. webpack

### Stuff that we sorta used before but were not experts in
1. Node
2. Docker
3. Winstone
4. react.i18next
5. Stripe integration from NEST/Typescript.

As you can imagine, we were quite stressed out learning these technologies AND delivering a working product.

This resulted in us not having the bandwidth to implement anything beyond cursory/shaloow Best Practices. We were quite aware of this problem (and potential consequences) but went ahead on a wing and a prayer. We hoped to implement them when we could spare the budget but were always nervous(frankly petrified) of the growing tech-debt.
The only saving grace in this whole process was that we were very particular in using mature projects and frameworks to reduce the code we write. Key example is Keycloak which probably saved us thousands of hours in IAM.  

We skipped Unit Tests completely and had gone pretty light on validations and error handling too. We had some documentation but thats it.
From a Best Practices Perspective, other than Typesafety, I will rate ourselves 2/10.

## Enter the (Dra)gen AI
We started genAI sporadically for understanding error messages and diagnosing bugs. We quickly understood the power of genAI and [evaluated various tools](https://github.com/Digital-Assistant/Digital_Assistant_Client/discussions/459) and started paying for one of them (Cody). We do try and evaluate the competitors once in a while but Cody seems good enough.

## Current State
GenAI helps us implement *ALL Best Practices* with ridiculously low effort and cost. We are on a mission to rapidly implement ALL Best Practices across our project. 
 

