While automation significantly improves test efficiency and repeatability, it is not intended to fully replace manual testing—especially in exploratory scenarios or where nuanced UI/UX interactions require human judgment.

In our current implementation, the automated test cases are designed with flexibility in mind:
- Full Automation Mode: Executes the entire workflow including setup, execution, and validation.
- Preparation-Only Mode: Only sets up the workspace and artifacts (Lakehouses, Pipelines, etc.), leaving the Shell-specific validation steps for manual testing.

This approach allows us to:
- Accelerate repetitive test setup
- Retain human insight for critical Shell behaviors (navigation, UI interaction, task flow)
- Achieve balanced coverage between automation and manual testing

By decoupling environment preparation from validation, we can maximize efficiency while preserving the accuracy and adaptability of manual testing.
