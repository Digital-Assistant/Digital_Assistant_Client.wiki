In this follow-up article, we'll examine effect of a simpler prompt to refactor webpack configuration for the Digital Assistant Client. This iteration was prompted by a simpler request: 

"_****Refactor webpack.config.js file to follow best practices. You may create new files as required.****_"

Part 1 here: https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Draft:-Experiment:-Improving-webpack-Configuration-with-openDevin-and-Sonnet-3.5-200k 

## Key Differences

1. **Simplified Process**: The AI assistant took a more direct approach, creating the necessary files without as much back-and-forth communication.

2. **File Creation**: The assistant created three main files:
   - `webpack.common.js`
   - `webpack.dev.js`
   - `webpack.prod.js`

3. **Configuration Content**: The content of these files closely matched the best practices for webpack configuration, separating common, development, and production settings.

4. **Error Handling**: The assistant demonstrated better error handling when dealing with file operations, showing adaptability when faced with non-existent files.

5. **Conciseness**: The overall process was more concise, with fewer steps and explanations needed to complete the task.

## Observed Improvements

1. The refactored configuration successfully separated concerns between common, development, and production environments.
2. The use of `webpack-merge` for combining configurations was implemented correctly.
3. Environment-specific plugins and optimizations were appropriately placed in their respective files.

## Missing Best-Practices

1. Missed caching
2. Missed multi-threading
3. Missed bundle-analyser

Did not do a more in-depth comparison but this illustrates that prompting can make a big difference even with Agentic Software.

## Cost

 - Both cost and tokes were in the same range as earlier. I noticed that the cost was around $1.30 or so.

## Next Steps
 
 - Will run more iterations with more sophisticated prompts.
 - Will also 'npm install' before launching the openDevin task and ask openDevin to keep trying to build intermittently to ensure sanity. 

## Section for openDevin Developers

Based on the observations and suggestions in the conversation file, here are some key points for the openDevin development team:
(Disclaimer: Sonnet generated most of below, I edited some stuff but I agree with all of the below.)
1. **File System Awareness**: Improve the AI's awareness of the current file system state. This could prevent attempts to read non-existent files or unnecessary file creation steps.

2. **Context Retention**: Enhance the AI's ability to retain context from previous interactions within the same conversation. This would reduce redundant explanations and actions.

3. **Error Recovery**: While the AI showed good error handling, further improvements in recovery strategies could streamline the process even more.

4. **Command Execution**: Implement a more robust system for executing shell commands and handling their output. This would allow for better interaction with the file system and project structure.

5. **Code Generation**: Refine the code generation capabilities to produce more accurate and complete code snippets, reducing the need for multiple iterations.

6. **Task Chunking**: Develop better strategies for breaking down complex tasks into manageable chunks, especially for large refactoring projects.

7. **User Interaction**: Improve the AI's ability to ask for clarification or additional information when needed, rather than making assumptions.

8. **Documentation**: Enhance the AI's capability to generate inline comments and documentation for the created configuration files.

9. **Consistency Checks**: Implement mechanisms to ensure consistency across generated files, especially when creating related configurations.

Bugs.etc:
1. In openDevin terminal 'cd' command has issues when we give single space gap to Directory name. I needed to give a couple of more paces for it to work.
1.a. Also not accepting trailing slash after Directory name
2. Tried npm install in openDevin terminal in browser and it timed out. I went to the working directory in system terminal to run 'npm install' and then came back to openDevin panel to continue.

## Appendix:
[20240717_2030.zip](https://github.com/user-attachments/files/16348620/20240717_2030.zip)

