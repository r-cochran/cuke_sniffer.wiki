## Features
* Custom rules passed and executed.
* Displaying parameter usage in step definitions. ex. The name Bob is passed 30 times. The name Jim is passed 1 time.
* Threshold Acceptance with charts. Designate what an acceptable score would be for your team and see a breakdown of your project. 30% of Features are Acceptable. 70% of Features are not Acceptable. 
* Color highlighting of sections to reflect its comparison to the acceptance threshold.
* XML output for easy parsing/movement of information.
* Display rule set in html
* Handle tagged/multiple example tables.
* Alternating highlighting for step definition objects in html output.

## Rules
###Feature and Scenario
* Commented tags
* Comment following a tag
* Commas in description

###Feature Only


###Scenario Only
* Unimplemented steps.
* Unused inline table variables.
* Verifying more than one end case.
* Multiple Given/When/Then's.
* Scenario with the same name as the feature.
* Number use in step.
* One word step.
* One word Scenario description.

###Step Definition Only
* Nested steps that go 2+ layers deep.
* Unused step definition parameters.
* Lazy debugging. Puts/Print/P statements in code.
* Lines of code.

###Project Only
* Empty file.
* Number of Feature files.
* Number of Step Definition Files.
* Identical Backgrounds across features.
* Folder structure
