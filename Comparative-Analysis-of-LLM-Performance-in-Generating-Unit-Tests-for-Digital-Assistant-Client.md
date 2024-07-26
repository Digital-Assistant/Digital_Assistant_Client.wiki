## 1. Introduction

In the rapidly evolving landscape of artificial intelligence and software development, the ability to automatically generate unit tests has become increasingly valuable. This study aims to evaluate and compare the performance of various Large Language Models (LLMs) in generating unit tests for the Digital Assistant Client project. We tested ten different LLMs, including popular models like GPT-3.5 Turbo, GPT-4 Turbo, and Gemini Pro, to assess their capabilities in creating effective and comprehensive unit tests.
[Yuresh](https://github.com/yureshwar) led the team of [Ganesh](https://github.com/DharavathGaneshChandu) and [Navya](https://github.com/navyasri2221) on this evaluation.

Note: _We generated the data manually but just uploaded the data to Sonnet 3.5 and asked it to create this article. The data file is linked at the bottom. While we reviewed and concurred with sonnet, the insights and conclusion are auto-generated too :-)_ 

## 2. Methodology

Our experiment focused on generating unit tests for five key methods in the Digital Assistant Client:

1. recordservice.test.ts
2. searchservice.test.ts
3. translateservice.test.ts
4. userService.test.ts
5. userVote.test.ts

For each method, we used the following LLMs:

- GPT-3.5 Turbo
- GPT-4 Turbo
- GPT-4o
- Opus
- Sonnet
- Haiku
- Mixtral
- Gemini Pro
- Gemini Flash
- GPT-3.5 Sonnet

We measured three key metrics for each LLM:

1. Number of Generated Unit Tests: The initial number of tests produced by the LLM.
2. Number of Unit Tests with Extra Prompting: Additional tests generated after providing more context or requests.
3. Number of Test Cases Common Among All LLMs: Tests that were consistently generated across different models.

## 3. Results Overview

![overall_performance_chart](https://github.com/user-attachments/assets/c43d1337-1f08-4119-8cde-4676eff5a33c)

(Note to self: I think we need to double check the labels i.e. it looks like prompting reduced unit-tests. That can't be right )

The chart above provides an overview of LLM performance across all tested methods. Key observations include:

- Mixtral consistently generated the highest number of initial tests and additional tests with extra prompting.
- GPT-4o and Sonnet showed strong performance in generating additional tests with extra prompting.
- GPT-3.5 Turbo generally produced the fewest initial tests but showed improvement with extra prompting.

## 4. Detailed Analysis by Method

### 4.1 recordservice.test.ts

![stacked-bar-recordservice test ts](https://github.com/user-attachments/assets/958cb086-6de6-4ff2-a2b1-26a6b3c90b3f)
![filled-net-recordservice test ts](https://github.com/user-attachments/assets/63a6c2e5-9215-4ebc-85aa-1ce25504f9dd)


For recordservice.test.ts, Sonnet generated the most initial tests (25), while Mixtral produced the most additional tests with extra prompting (20). 

### 4.2 searchservice.test.ts

![stacked-bar-searchservice test ts](https://github.com/user-attachments/assets/37cdd39b-c6e5-4223-9e25-139234dbb3b8)
![filled-net-searchservice test ts](https://github.com/user-attachments/assets/9e5d9285-e9f3-4427-a4be-b548eaacf5b0)

For searchservice.test.ts, Mixtral generated the most initial tests (20) and additional tests with extra prompting (22). GPT-4o showed a significant increase in test generation with extra prompting, producing 33 additional tests.

### 4.3 translateservice.test.ts

![stacked-bar-translateservice test ts](https://github.com/user-attachments/assets/9e0b99de-5b2b-4f12-be2c-0056c19beb06)
![filled-net-translateservice test ts](https://github.com/user-attachments/assets/5026c910-ab7e-440b-ad8f-05cd7153b8ee)

For translateservice.test.ts, Mixtral again led in both initial test generation (20) and additional tests with extra prompting (20). GPT-4o showed strong performance with extra prompting, generating 22 additional tests.

### 4.4 userService.test.ts and 4.5 userVote.test.ts

[User Services Chart]

For both userService.test.ts and userVote.test.ts, Mixtral consistently generated the highest number of initial tests. GPT-4o showed strong performance in generating additional tests with extra prompting for both methods.

## 5. LLM Performance Comparison

[LLM Comparison Chart]

## 6. Key Observations and Insights

- Mixtral consistently outperformed other LLMs in terms of the number of tests generated, both initially and with extra prompting.
- GPT-4o showed remarkable improvement with extra prompting, often generating significantly more tests when given additional context.
- Gemini Pro and Gemini Flash demonstrated consistent performance across different methods, with quick generation times noted by developers.
- GPT-3.5 Turbo, while generating fewer tests initially, showed good improvement with extra prompting and was noted for its speed.
- Some LLMs, particularly Mixtral, had issues with generating import statements correctly, requiring additional developer intervention.

## 7. Conclusion

Based on our analysis, we can conclude that:

1. Mixtral is the top performer for generating a high volume of unit tests, making it suitable for projects requiring extensive test coverage.
2. GPT-4o is particularly effective when extra context or prompting is provided, making it valuable for more complex testing scenarios.
3. Gemini Pro and Gemini Flash offer a good balance of performance and speed, making them suitable for projects with time constraints.
4. While GPT-3.5 Turbo generates fewer tests, its speed and improvement with prompting make it a good choice for rapid prototyping or initial test suite creation.

When selecting an LLM for unit test generation, developers should consider their specific needs, balancing factors such as test quantity, quality, generation speed, and the model's responsiveness to additional prompting.

Todo:
1. Try and get the pricing for each of the LLMS - this may help with getting a feel for the ROI
2. Put up the charts/graphs for the rest of the data.
3. Update the conclusions and insights.

The data file: 
[unit test generation.csv](https://github.com/user-attachments/files/16335156/unit.test.generation.csv) (We had a larger file with more raw data but we cleaned it up for sonnet 3.5).

