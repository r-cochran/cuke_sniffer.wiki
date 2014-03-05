Remember to require any gem you wish to use.

    require 'cuke_sniffer'

Currently you will create the driving object CLI. If no arguments are supplied CLI will run against the directory in which you are invoking the script.

    cuke_sniffer = CukeSniffer::CLI.new
    
If you wish to target another directory you must pass a hash of arguments to CLI. You can choose to supply all or none of the arguments. Setting the :no_catalog option will prevent cataloging of step definitions and have impact on the html output/data gathered.

    cuke_sniffer = CukeSniffer::CLI.new(
		{	
			:features_location => <your_features_folder>, 
			:step_definitions_location => <your_step_definitions_folder>, 
			:hooks_location => <your_hooks_directory>,
			:no_catalog => <boolean>
		})

Alternatively, you can choose to supply a :project_location argument; doing so will set :features_location, :step_definitions_location, and :hooks_location to one root folder.

    cuke_sniffer = CukeSniffer::CLI.new(
		{	
			:project_location => <your_project_folder>, 
			:no_catalog => <boolean>
		})

---
###Output

Just like in the command line options there are multiple methods to deal with output. Current formats and their calling methods. Note: all methods have an optional parameter for file_name, if one is not supplied it will use the name 'cuke_sniffer_results'. If you do supply a file name and no extension is supplied for that output type one will be added.

html = output_html

    cuke_sniffer.output_html
    cuke_sniffer.output_html('my_file.html')

min_html = output_min_html

	cuke_sniffer.output_min_html
	cuke_sniffer.output_min_html('my_file.html')


xml = output_xml
	
	cuke_sniffer.output_xml
	cuke_sniffer.output_xml('my_file.xml')

---
###Customizing  Rules

Currently rules can only be customized through inline use of cuke_sniffer. 

Rules are identified by the RULES hash build up at run time from the rules_config file and are identified by a symbol name for the rule. If you want to do anything to a rule you must first identify this symbol.

Rules have various components and all can be changed with enough knowledge. All rules will have the following keys that can be altered: `:enabled`, `:phrase`, `:score`, `:targets`, and `:reason`. It is best to leave targets alone at this time.

#####Turning off a rule
If you want to turn off a rule you can either delete the rule from the hash or set its `:enabled` status to false. 

	CukeSniffer::RuleConfig::RULES[:numbers_in_description][:enabled] = false

#####Changing a phrase

    CukeSniffer::RuleConfig::RULES[:background_with_no_scenarios][:phrase] = "Found a bad feature, background with no scenarios"
    
#####Changing a score (custom)

    CukeSniffer::RuleConfig::RULES[:asterisk_step][:score] = 3000
    
#####Changing a score (stock)

    CukeSniffer::RuleConfig::RULES[:asterisk_step][:score] = CukeSniffer::RuleConfig::FATAL

#####Changing a reason
Sometimes it might be necessary to change the reason for a rule to better suit your particular needs.

Ex: Original rule is too generic for the sake of number in the description. I want to target story card numbers specifically.

    :numbers_in_description => {

            :enabled => true,

            :phrase => "{class} has numbers in the description.",

            :score => WARNING,

            :targets => ["Feature", "Scenario", "Background"],

            :reason => "!(object.name =~ /\\d+/).nil?"

        }

    rule[:reason] = lambda {|object, rule, type| object.name =~ /\Story\-\d+/}
    rule[:phrase] = "{class} has a reference to a story card in the description"

You can also edit your source or use a gem extension to add/use your own rules! If you do let us know so we can consider putting it in the gem!