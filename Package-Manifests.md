Package Manifest files (NPKG) are files, you can add to your repository to let Nitro know stuff like where the main file is located or what type of package your repository is.

# The "package" key
The value of the "package" key has to be the repository name of your project. e.g. NoahOnFyre/Nitro.

# The "manifest_version" key
The version of your manifest file, to determine which values can be used.

# The "type" key
Determines the type of your project. You can see a list of types [here.](#package-types)

# The ""

# Package Types
Packages can have lots of different types. You can see a table below.
| Package Type | What does it do?                                          |
|--------------|-----------------------------------------------------------|
| "package"    | The default package. Python project with a .py file.      |
| "mvn"        | A maven project, that has to be compiled after fetching.  |
| "gradle"     | A gradle project, that has to be compiled after fetching. |

# Does my repository need a manifest file?
If your project is compatible with the default values, you do not need one. But if your main file isn't called `main.py`, you definitely need one. Also, it's way better if your repository has one, because it offers you way more features with nitro, like building maven or gradle projects on the client side.