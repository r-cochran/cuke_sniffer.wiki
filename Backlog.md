Follow our Trello board to see what we are up to!
[cuke_sniffer vms](https://trello.com/board/cuke-sniffer/51635ebc2a64e41173017526)

## Features
* Custom rules passed and executed.
* Displaying parameter usage in step definitions. ex. The name Bob is passed 30 times. The name Jim is passed 1 time.
* Big Visible charts for information delivery. 
* Color highlighting of sections to reflect its comparison to the acceptance threshold.
* Display rule set in html
* Handle tagged/multiple example tables.
* Alternating highlighting for step definition objects in html output.
* Hudson/Jenkins plugin to display results and trending (goal state).
* Handling of hooks. Rules around integrating Before/After hooks. Removing dead hooks. Suggestions of rescue blocks in hooks.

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
* Scenario with the same name as the feature.
* Number use in step.
* One word Scenario description.
* Backgrounds cannot have tags (fatal)

###Step Definition Only
* Unused step definition parameters.
* Lines of code.

###Project Only
* Empty file.
* Number of Feature files.
* Number of Step Definition Files.
* Identical Backgrounds across features.
* Folder structure
* Nested steps that go 2+ layers deep.