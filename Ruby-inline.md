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