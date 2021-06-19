This utility was designed on interface principles laid out in [clig.dev](https://clig.dev/).

`explain principles`

Nhost's CLI is built on a structure of commands, arguments & flags.

**Commands** represent actions, **Args** are things and **Flags** are inputs for those actions.

## Suggestions on unknown commands

CLI will print automatic suggestions when "unknown command" errors happen. This allows the CLI to behave similarly to the `git` command when a typo happens. For example:

```
$ nhost vresion
Error: unknown command "vresion" for "nhost"

Did you mean this?
        version

Run 'nhost --help' for usage.
```

Suggestions are automatic based on every subcommand registered and use an implementation of [Levenshtein distance](http://en.wikipedia.org/wiki/Levenshtein_distance). Every registered command that matches a minimum distance of 2 (ignoring case) will be displayed as a suggestion.

## All-powerful `nhost` command

CLI `v1.0.0` automates everything and launches the entire development environment locally using just a single command:

    nhost

This will do the following in specific order:

1. Intialize the current working directory as an Nhost project.
2. Offer you the option of cloning pre-configured Nhost compatible frontend templates for the framework of your choice in the `web/` directory of your project root.
3. Launch the local development environment.

If you use just the `nhost` command in an already initialized project directory, then it will directly launch the development environment for that project. Same as `nhost dev` command.

## Frontend Support

The all-powerful single `nhost` command will offer you the option of cloning frontend templates for framework of your choice (NuxtJs, NextJs, ReactJs, etc.) in the `web/` directory of your project root which will be preinstalled with all the Nhost libraries and plugins required to allow you to immediately start developing your frontend project with the Nhost stack to be launched in your development environment. 

This is an **optional** choice, and you can refuse to clone these frontend templates if you wish to manually install the required Nhost plugins and libraries for your frontend project.

Should you choose to skip this prompt, and wish to clone these templates afterwards manually in your project, you can use the following command:

    nhost templates

Example with flag:

    nhost templates --framework nuxt

This will clone the Nhost compatible template for NuxtJs framework in the `web/` directory of your project root.

## Projects

Projects are the central point of the Nhost CLI. Entire utility only revolves around performing operations either directly on your projects or the environments they are contained in.

You can create blank local projects from scratch, or create projects directly on [Nhost console](https://console.nhost.io), both directly from the CLI or by manually visting the console in your browser, and then link them your local environments.

## Debugging

If you wish to trace the output and check debug logs for any command, use the global flag `--debug` or `-d`

Example:

    nhost dev -d

This will print the debug logs along with the standard information, warning and error logs while the `dev` command is under execution.