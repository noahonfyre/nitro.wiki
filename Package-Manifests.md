Package Manifest files (NPKG) are files, you can add to your repository to let Nitro know stuff like where the main file is located or what type of package your repository is.

# Package Types
Packages can have lots of different types. You can see a table below.
| Package Type | What does it do?                                          |
|--------------|-----------------------------------------------------------|
| "package"    | The default package. Python project with a .py file.      |
| "mvn"        | A maven project, that has to be compiled after fetching.  |
| "gradle"     | A gradle project, that has to be compiled after fetching. |