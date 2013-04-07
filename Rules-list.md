## Features and Scenarios
1. Feature/Scenario has too many tags.
2. Feature/Scenario has no description.
3. Feature/Scenario has numbers in the description.
4. Feature/Scenario has a long description.

## Feature Only
1. Feature has a background with no scenarios.
2. Feature has a background with one scenario.
3. Feature with no scenarios.
4. Feature with too many scenarios.
5. Feature with no content.
6. Tag appears on all scenarios: <tag>

##Scenario Only
1. Scenario with too many steps.
2. Scenario steps out of Given/When/Then order.
3. Invalid first step. Began with And/But.
4. Step includes a * instead of Given/When/Then/And/But.
5. Commented Step.
6. Commented Example.
7. Scenario Outline with no examples.
8. Scenario Outline with only one example.
9. Scenario Outline with no examples table.
10. Scenario Outline with too many examples.
11. Date used.
12. No steps in Scenario.
13. Step with one word.
14. Multiple use of Given/When/Then.
15. Same tag appears on Feature: <tag>

##Step Definition Only
1. No code in Step Definition.
2. Too many parameters in Step Definition.
3. Nested step call.
4. Recursive nested step call.
5. Commented code in Step Definition.
6. Lazy debugging through print out to the console.
7. Todo found. Resolve it.
8. Large sleeps used. Use a wait_until like method.
9. Small sleeps used. Use a wait_until like method.
10. Pending step definition. Implement or remove.


