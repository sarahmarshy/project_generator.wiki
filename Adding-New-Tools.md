#Adding a New Tool to Pgen
It may become necessary to add more tools to pgen, as needed. 
##The Essentials
At the very least, all tools must have:
* Their own class in the tools folder of pgen.
    *This class should inherit from both the exporter and builder classes.
* A Jinja2 compatible template, see the documentation [here](http://jinja.pocoo.org/). 
    * This template should be held in the templates folder of pgen.
* A static get_toolnames() method that returns a list of potential toolnames.
    * This will determine the potential aliases of a tool. I.E. the get_toolnames() method of Eclipse returns ```['eclipse_make_gcc_arm, 'make_gcc_arm']```. This means that any project which defines make_gcc_arm as its supported tool will also support eclipse. If the new tool has this inheritance property, you will need to take steps to ensure that the inheritance relationship is properly defined in the class.
* A static get_toolchain() method that returns a single string, the toolchain of a tool. I.E. Eclipse's get_toolchain() method returns 'make_gcc_arm' because exporting for eclipse will generate a makefile, and uses the same macros/flags as a GCC project.
* A generate_project() method. This method will call the Exporter class's gen_file_jinja method. The parameters of this method are as follows: 

| Variable Name | Appropriate Data |
| ------------- | ---------------- |
| template_file | 'name_of_template_file'.tmpl, this will reference the file held in the templates folder|
| data          | The dictionary that holds information to be inserted into the template|
| output        | The name of the project file with appropriate extension, I.E. 'project_name.uvproj' for Uvision|
| dest_path     | The path where project files will be output. This information will be scraped from project yamls|