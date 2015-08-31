<a name='Commands'/>
## Commands
### generate

Generate a project file for a specified tool.

Arguments:

- -f - Projects.yaml file path, default is the hidden .projects.yaml created using the create command.
- -p - The name of the project you want to export. If not specified, all projects within projects in the .projects.yaml are exported
- -t - The tool name (uvision, iar and so on). 
- -i - Directories to be ignored when generating project files. Provide space seperated regular expressions, for example .*build.* will ignore any variation of a directory with the name build in it.
- -defdir - The pgen target definitions directory, to overwrite the default pgen definitions. Useful when you have your own clone of pgen definitions (for example when adding new targes/mcu), pgen uses the specified [clone](https://github.com/sarahmarshy/pgen_definitions). 
- -c - Copy all files defined for a project to exported directory

### build

This command builds a project specified by a project record.

Arguments:
- -f - Projects.yaml file path
- -p - The name of the project you want to build. If not specified, all projects within projects in the projects.yaml are built
- -c - copy sources (as it exports first, this is used for exporing prior building)

### list

List targets, tools or projects.

Arguments:
- targets - list all targets pgen currently supports
- tools - list all tools pgen currently supports
- projects  - list all projects the repository supports (requires -f argument specified)
- -f - project file (projects.yaml). It's used to check projects. Not required for commands like list targets or tools (there are defined in pgen)
- -u - no unicode characters

### init

If you want pgen support for a project, this is the command to use. Init scan the repository for files and creates 2 yaml files. The main project file (projects.yaml) and a project yaml file. In the project yaml file , there are all sources/includes and other project related settings which pgen finds in the repository. This creates valid pgen project file if a folder contains one valid project. In case there are many, this command can serve at least as a guidance, the edit yaml file accrodingly to a folder structure to split projects.

Arguments:
- -name - The project name
- -tar - The target name for the project
- -dir - The directory selection for scanning (defualt is None, scan all within a directory pgen is executed)

### import

This command is used for adding a new mcu to pgen definitions, or expanding current mcu by supporting a new tool. It requires a template file (a project file)

Arguments:

- -mcu - Mcu name used for the name of the created yaml file and mcu name inside yaml file
- -t - Tool, which tool is this mcu for.
- -f - The project file to be parsed for the mcu info. For example for IAR it's .ewp file, uvision .uvproj file, .coproj for coide. Pgen exports required mcu definition to yaml.

