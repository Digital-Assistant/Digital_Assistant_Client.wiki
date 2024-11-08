## Introduction
LLMs and genAI tools are very sensitive to prompting. The right prompt will solve a vexing problem in an instant while a wrong prompt can take you off on a wild goose chase and waste hours before you give up in frustrations.
While we listed some prompting tips below, we strongly recommend a formal course like https://www.coursera.org/specializations/prompt-engineering . While there are other tutorials available, we found this one to be the most structured and comprehensive.

## Importance of context
1. Give a lot of context. This is especially useful in complex scenarios. Try to give as much context as possible.
    - Example for ngnix: If we want to investigate an ngnix log file, You can give it your ngnix config file in addition to the error message that you see in the logs. genAi can find connections between the configuration and the log files.


## Guidelines for improving config files
1. Try to go through a multi step process. This is very similar to 'chain of thought' prompting techniques. Let's take an example of trying to improve a tsconfig.json file . Upload the file and 
    1. Prompt 1 (Analysis): "Analyse the uploaded tsconfig file and list all the ways to improve this file to implement all best practices of modularity, performance optimisations and security. Do not generate a file yet. Just list the possible improvements and explain in detail. Remember that we are using Typescript version x.y.z" <You will get a list of improvements.>
        1. Follow up prompt: "Is this an exhaustive list? Can you suggest some more improvements?" <You will see some additional suggestions.>
        1. Finally: "Please re-write the uploaded tsconfig file to include all above suggestions. Explain each improvement in detail. Assess this for completeness and provide a summary comparison of the uploaded file and the new file." <You should have the final improved file which you can use in your project.>
1. Remember to thoroughly read up the official documentation of the package relating to the suggestions from genAI. i.e. Typescript official documentation in this case.
1. Try and make incremental changes to help you debug. Try to avoid bulk updates. If genAI gave you 5 improvements, first implement just the first suggestion and compile the project. Then, implement the second and compile the project and so on... This approach will help you accurately diagnose errors, irrelevant changes and genAI hallucinations.
 
## References:
- [Better Prompting for DevSecOps](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Double-the-Productivity-of-Large-Developer-Teams-by-Adopting-GenAI:-A-Practical-Guide#12-additional-resources)

## TODO: 
Tips when generating unit tests, performance optimisations for code etc.