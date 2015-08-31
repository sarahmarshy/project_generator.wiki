#Adding a New Tool to Pgen
It may become necessary to add more tools to pgen, as needed. 
##The Essentials
At the very least, all tools must have:
* Their own class in the tools folder of pgen.
    * This class should inherit from both the Exporter and Builder classes.
    * This class should take two dictionaries when initialized : project data and settings.

* A Jinja2 compatible template, see the documentation [here](http://jinja.pocoo.org/). 
    * This template should be held in the templates folder of pgen.

* A static ```get_toolnames()``` method that returns a list of potential toolnames.
    * This will determine the potential aliases of a tool. For example, the ```get_toolnames()``` method of Eclipse returns ```['eclipse_make_gcc_arm', 'make_gcc_arm']```. This means that any project which defines 'make_gcc_arm' as its supported tool will also support eclipse. If the new tool has this inheritance property, you will need to take steps to ensure that the inheritance relationship is properly defined in the class.

* A static ```get_toolchain()``` method that returns a single string, the toolchain of a tool. Eclipse's ```get_toolchain()``` method returns 'make_gcc_arm' because exporting for eclipse will generate a makefile and uses the same macros/flags as a GCC project.

* A ```generate_project()``` method. This method will call the Exporter class's ```gen_file_jinja(template_file, data, output, dest_path)``` method. The parameters of this method are as follows: 

| Variable Name | Appropriate Data |
| ------------- | ---------------- |
| template_file | 'name_of_template_file'.tmpl, this will reference the file held in the templates folder|
| data          | The dictionary that holds information to be inserted into the template|
| output        | The name of the project file with appropriate extension, i.e. 'project_name.uvproj' for Uvision|
| dest_path     | The path where project files will be output. This information will be scraped from project yamls|

* A build_project() method
    * This method will call the Builder class's ```build_command(args, tool, tool_name, proj_name)``` method. The parameters of this method are as follows:

| Variable Name | Appropriate Data |
| ------------- | ---------------- |
| args          | A list of arguments to be called in a subprocess|
| tool          | An instance of the calling class|
| tool_name     | The name of the tool. You can use this variable to edit specific tool error handling within this method|
| proj_name     | The name of the project being build |

* A ```get_mcu_definition(project_file,mcu)``` method. This will be explained a little later.

##The Specific Steps
1. Create the tool's class with [the essentials](https://github.com/sarahmarshy/project_generator/wiki/Adding-New-Tools#the-essentials). 

2. Find the tool.py file of project_generator. 
  * You will need to decide how you want the tool to be aliased.
  * You can see how the current tools are aliased [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/tool.py#L29).
      * As you can see, a user can specify an eclipse project as simple 'eclipse', but that will resolve to its "formal" name, 'eclipse_make_gcc_arm'. 
  * You'll need to link to your tool's class in the ```TOOLS_DICT``` variable. 
      * Be sure to import the class.

3. You will need to add some settings to the current settings class. This will be the environment variable used by the tool for building, or the path to its executable for building. This will vary by tool.
    * You can see Uvision's settings [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/settings.py#L39).
    * You can use these settings when calling the build command. You can see Uvision's usage [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/tools/uvision.py#L220).

4. When generate is called, your tool is initialized. A project's data and settings will be passed to the tool in its constructor. 
   * Tool's constructor usage seen [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/project.py#L283).
   * The data passed in self.project is defined [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/project.py#L74)
       * This data will be available to be injected into your Jinja2 template.
       * I will explain this data a little more clearly in the next section.

##Project Data
This data is scraped from yaml files, where created using pgen's create command, or typed by hand.

As linked above, you can see the [structure](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/project.py#L74) of a project's dictionary.

The table below will explain the kind of data held in each key. [Internal] marks that the dictionary data is used only in project.py, and shouldn't be bothered with in a tool class.

| Dictionary Key | Data Held |
| -------------- | --------- |
| name           | A string variable that holds the name of a project. |
| linker_file    | The file location of a linker file, relative to the project file location. |
| build_dir      | The name of the folder where project build's should go, default is 'build. |
| debugger       | Debugger to be used, default 'cmsis-dap' unless otherwise defined in yaml. |
| includes       | Include paths, relative to the project file location. |
| copy_sources   | Whether we will copy our sources to output destination. |
| sources        | [Internal] Initial source info found in yaml file.|
| source_files_c | Dictionary of sources with a .c extension. The key will be the group name. Value is the path to source. |
| source_files_cpp | Sources with .cpp or .cc extension. The key will be the group name. Value is the path to source. |
| source_files_s | Sources with .s, .S, or .asm extension. The key will be the group name. Value is the path to source. |
| source_files_obj | Sources with a .o or .obj extension. The key will be the group name. Value is the path to source. |
| source_files_a | Sources with a .ar or .a extension. The key will be the group name. Value is the path to source. |
| macros         | List of macros associated with a project. |
| output_dir     | ```['output_dir']['path']``` path to the project file. ```['ouput_dir']['rel_path']``` [Internal] used to calculate relative paths from project file to source/includes.
| target |  Instance of [target class] (https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/targets.py#L25) with information like core, boolean if it has an fpu, vendor, and supported tools. |
| template | Path to a template defined in yaml, otherwise you can use pgen templates. |
| output_type | 'exe' or 'lib' |

##Creating a Template

Your template should use the syntax defined by the above Jinja2 link. It will utilize the data defined above. 

###Tips

* Create a valid project file with the desired tool
* View the template in a text editor
* Find any project specific data like source files, include paths, macros, linker files, target definitions, etc. 
    * Substitute this data with the correct variables from the above defined dictionary
    * The project data may need to be manipulated a bit in the tool class to fit the requirements of a tool
* Find any tool specific information and create your tool class's get_mcu_defition method around this
    * You can see Uvision's implementation [here](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/tools/uvision.py#L228)
    * This will allow users to call pgen's ```import``` command and define targets with the required information for this tool
    * You can use the target information later by calling the target class's [```get_tool_configuration(tool)```](https://github.com/sarahmarshy/project_generator/blob/pgen_simple/project_generator/targets.py#L35) method 
        * This will allow you to inject the correct tool specific information about a target into your Jinja2 template.
    * Make sure in the ```mcu['tool_specific'][tool_name]``` that ```tool_name``` lines up with ```get_toolnames()``` static method discussed earlier. 



    
