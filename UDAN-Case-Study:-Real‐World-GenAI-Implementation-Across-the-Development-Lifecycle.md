# UDAN Case Study: Real-World GenAI Implementation Across the Development Lifecycle

### Note 1:
We have been using genAI in DevSecOps since mid-late 2023. While we have accumulated significant experience, we started documentation only recently. We have marked placeholders for future case-studies. We are making an effort to accelerate this to help all software teams and especially for the Open Source Community.

### Update 1:
This guide is relevant if you are using _**"Coding Assistants"**_. We are working on new guide for effective use of "Coding Agents" in Enterprise. We have run a lot of experiments and managed to get very effective output from Coding Agents. We are in the process of documenting these learnings, approaches and 'Best Practices' as templates to be applicable for any software project. We will update this link once we publish the first version. [Here are some disjointed articles for now.](https://github.com/Digital-Assistant/Digital-Assistant-Server/wiki)

## Background
We have seen significant gains from using genAI in DevSecOps for more than a year (mid-late 2023). We ran quite a few experiments in the process and had a lot of learning. We initially documented a bit to help onboard internal teams and colleagues. Given the significant benefits, we encouraged a few friends (software teams of both startups and established companies and product/software-services [Nanohealth](https://www.nanohealth.in/), [Vantagecircle](https://www.vantagecircle.com/), [CognitivZen](https://cognitivzen.com/)) to adopt this and started helping them get familiar with genAI. During this process, we realised that documenting more details will be useful to all software teams. There have been plenty of learning on how to use genAI in DevSecOps, areas where it shines and areas where it is limited. We hope to document eveything.   

## Purpose
This guide is a documentation of our journey in evolving the UDAN product to world-class quality and security. We will document our successes (and failures) and hope to give you an accelerated adoption guide to supercharge your productivity. This will benefit every Developer, Senior Developer, Engineering Managers, Product Managers, DevSecOps professional, CIO and CTO. 
One of the main objectives in making all this documentation for free is to help Open Source Software Communities. Please forward this wiki to any/all Open Source Software Community that you can manage.

1. [We evaluated some popular coding assistants.](https://github.com/Digital-Assistant/Digital_Assistant_Client/discussions/459) There are way too many new tools coming up every month but we do try and make an attempt to evaluate the ones with rapid adoption.
1. **Bullet-Proof Code:** 
    1. [How to build Prompts for repeated use for yourself and your team](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Building-Prompts-for-Repeated-Use)
    1. [Case Study: genAI assisted Error Handling](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Case-Study-and-Deep-Dive-into-genAI-assisted-Error-Handling)
    1. [Case Study: genai assisted Validations](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Case-Study:-genAI-assisted-validations)
    1. [Security focus during coding](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/genAI-for-secure-code-in-the-Enterprise)
    1. [Case Study: genAI assisted comments and documentation](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Case-Study:-Enhancing-Code-with-comments-and-documentation-using-genAI)
    1. [Case Study: genAI Unit Tests for the above method/file](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Case-Study:-Generating-Unit-Tests-to-get-to--95%25-coverage-in-under-30-mins)
    1. [Accelerating Sprint Productivity with genAI assisted Unit Tests](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Accelerate-sprint-productivity-with-genAI-assisted-Unit-Tests)
    1. [Quantitative Note on Realistic Productivity Improvements of Code Hygiene](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Quantitative-Productivity-Benefits-of-%22Code-Hygiene%22-with-genAI)
1. **Code Improvements:** [Refactoring existing code, Performance optimisations, Optimising speed, memory usage and/or IO](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Double-the-Productivity-of-Large-Developer-Teams-by-Adopting-GenAI:-A-Practical-Guide#5-phase-2-optimizations-and-code-generation-workshop-50-productivity-improvement)
1. **Code Generation:** Generate new code from scratch. Separating the hype from reality. Better prompting produces better results.
1. **Framework configuration:** Applicable to any framework like NEST, Django, Rails, springboot, quarkus etc.  
    1. [Improve "tsconfig.json" to general best practices and improved security](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Enhancing-Configuration-with-GenAI:-A-Case-Study-in-Optimizing-%22tsconfig.json%22-for-TypeScript)
    1. [Improving our "Jest" config file (jest.config.ts) to a more professional level](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Optimizing-%22Jest%22-Testing-Configuration-with-GenAI:-A-Case-Study-for-Enterprise-Teams)
    1. [Zero to Hero with "Babel" config](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/genAI-upgrade-of-babel.config)
1. **Security:** 
    1. Dockers: We used genAI to harden each docker of our solution: microservices, ngnix, mariaDB, elastic, keycloak etc.
        1. [World-class Production Grade Docker security](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Docker-Compose-Optimization-Using-GenAI:-A-Technical-Case-Study)
        1. [NGINX Configuration Improvements using genAI](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/NGINX-Configuration-Improvements-using-genAI)
    1. [List of security documentation in progress](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Pending-security-documentation)
    1. In Progress: Roadmap of going from 'security as an afterthought' to world-class security in less than a month.   
1. CI/CD: We have a very rudimentary CI/CD process but we already used genAI to improve some of our project (and build) files. We will continue to improve this using genAI to optimise CI/CD.
    1. [Improving webpack](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Using-LLMs-to-improve-Build-Process)
    1. [Needs more documentation](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Double-the-Productivity-of-Large-Developer-Teams-by-Adopting-GenAI:-A-Practical-Guide#6-phase-3-advanced-and-cutting-edge-workshop-unquantified-but-estimated-100-productivity-improvement)
1. **Here is how this will help software teams:** [Value to Enterprise and Comprehensive Guide](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Enterprise-GenAI-Adoption:-A-Comprehensive-Guide-for-Software-Teams)
1. **Architecture:** [Experimental: LLMs/genAI for creating "state of the art" Software Architecture](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Revolutionizing-Software-Architecture-with-LLMs:-A-Concept-Paper-(and-potential-my-next-Open-Source-Project)) UDAN architecture was finalised much before genAI burst onto the scene. This is just a small POC to show that genAI could have given us a great architecture in 1-2 days instead of the weeks that we spent researching and experimenting with different pieces.
1. **Advanced genAI:** [Creating specialised Bots for each aspect - Typescript-expert, Node-expert, React-expert etc.](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Bot%E2%80%90ception:-Creating-AI-Bot-That-Build-Bots)
1. **Prompting is important:** [Tips on becoming better at prompting](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Some-tips-on-prompting-to-improve-DevSecOps)
1. **More to come:** [Placeholder for future DevSecOps improvement with LLMs/genAI](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Placeholder-for-list-of-stuff-to-do-with-LLMs)
1. **Agentic Coding has matured:** [Here are our experiences](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Agentic-coding)
1. **Legacy Code upgrades:** [Here is some research.](https://www.perplexity.ai/search/i-have-been-using-sourcecode-c-scEHcK5ITgWJNDi.4HCcVw) Now we just need to test this on our Java Code Base.

## Additional Resources

- [GitHub Copilot Documentation](https://docs.github.com/en/copilot)
- https://www.coursera.org/learn/prompt-engineering
- https://www.coursera.org/specializations/generative-ai-automation
- https://www.coursera.org/specializations/prompt-engineering
- [chatGPT for coding Subreddit](https://www.reddit.com/r/ChatGPTCoding/)
- https://sourcegraph.com/docs/tutorials#cody
- https://codeium.com/chat
- [Prompt Engineering Guide](https://www.promptingguide.ai/)

[Workshop - Documentation, Unit Tests, Error Handling, Validations](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Double-the-Productivity-of-Large-Developer-Teams-by-Adopting-GenAI:-A-Practical-Guide#4-phase-1-best-practices-workshop-65-productivity-improvement)