# Commands

* [About](#about)
* [First steps and guided intial setup](#first-steps-and-guided-intial-setup)
* [Start the text-based interface](#start-the-text-based-interface)
* [Courses](#courses)
* [Scaffold empty solution files](#scaffold-empty-solution-files)
* [Solutions](#solutions)
* [Path setup](#path-setup)
* [Help] (#help)

## About  
```
$ daigaku about       # About Daigaku
```

## First steps and guided intial setup
```
$ daigaku welcome              # Setup daigaku the first time and learn some important commands.
```

## Start the text-based interface
```
$ daigaku learn                # Go to daigaku to learn Ruby!
```

## Courses  
```
$ daigaku courses [COMMAND]                 #  Handle daigaku courses
  $ daigaku courses download [URL] [OPTIONS]  # Download a new daigaku course from [URL]
    Options: 
    -g, [--github=GITHUB]                     # Download Github repository
  $ daigaku courses list                      # List your available daigaku courses
  $ daigaku courses help [COMMAND]            # Describe subcommands or one specific subcommand
```

Example for downloading a course from Github: 
```
$ daigaku courses download -g daigaku-ruby/Get_started_with_Ruby
```

## Scaffold empty solution files
```
$ daigaku scaffold             # Scaffold solution files for your courses
```

## Solutions
```
$ daigaku solutions [COMMAND]  # Handle your solutions
  $ daigaku solutions help [COMMAND] # Describe subcommands or one specific subcommand
  $ daigaku solutions solutions open [COURSE NAME]  # Open the solutions folder of a course in a GUI window
```

## Path setup
```
$ daigaku setup [COMMAND]      # Change daigaku setup
  $ daigaku setup help [COMMAND]  # Describe subcommands or one specific subcommand
  $ daigaku setup init            # Initially setup daigaku paths
  $ daigaku setup list            # List the current daigaku setup
  $ daigaku setup set [OPTIONS]   # Update the settings of your daigaku environment
    Options:
    -c, [--courses-path=COURSES_PATH]      # Set courses_path directory
    -s, [--solutions-path=SOLUTIONS_PATH]  # Set solutions_path directory
    -p, [--paths=PATHS]                    # Set all daigaku paths to a certain path
```

## Help
```
$ daigaku help [COMMAND]       # Describe available commands or one specific command
```