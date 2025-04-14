## 1. Background and Purpose
In the Fabric Shell project, to improve coverage of typical user operation flows, the team designed a series of complex scenario test cases (based on the official Fabric tutorials) to better reflect real user behaviors and verify the stability and reliability of key functionalities. Due to the complexity and inefficiency of manual execution, Playwright automation framework was adopted to implement regression testing for these scenarios.
## 2. Automated Coverage Scenarios
The following typical complex test scenarios have been automated:
1. Data Engineering Scenario (Test Case 1): Includes creating Lakehouse, Pipeline, Notebooks, executing data processing, task flow management, and folder classification.
2. Data Science Scenario (Test Case 2 & 3): Involves notebook import, data preparation, regression & classification model training, experiment result validation and saving.
3. Deployment Pipeline Scenario (Test Case 4): Involves creating workspaces for Dev/Test/Prod, configuring a pipeline, deploying content, and validating synchronization.
