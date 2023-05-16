## Symbol conventions in programming documentation

The following symbols are examples of recurring notation used in programming and command syntax to convey specific meanings or indicate placeholders.<br>
Their usage helps to clarify the structure of the command and distinguish between required and optional elements.

-   `< >` (*angle brackets* or *chevrons*) typically stand for required placeholders or variables. They signify the need to replace the placeholder with an appropriate value or argument. For example, `<command>` refers to the actual command you want to run, and in a function signature, you might encounter `<parameter>` indicating that you must provide the name of a parameter.
-   `[ ]` (*square brackets*) usually denote optional items or parameters. For instance, `[options]` and `[arguments]` represent parts of the command that can be omitted if not necessary.
-   `|` (*pipe symbol*) is occasionally used in documentation to depict alternatives. It allows you to select one option from multiple possibilities. For example, `command1 | command2` provides the option to use either `command1` *or* `command2`.
-   `...` (*ellipsis*) often indicates the possibility of having additional items or parameters in a given context. For instance, `[arguments...]` allows for multiple arguments, and the ellipsis suggests that any number of those can be provided.


## Structure

When writing a CLI command, the order of the options and arguments can be important, and it follows a specific syntax.<br>
The general structure of a CLI command is:

```
<command> [options] [arguments]
<command> [<package-spec>]
<command> <@scope>
<command> [flags] [package-spec] [project-name]
```

Where:
<command> stands for the CLI command
[flags] are parameters
[package-spec] is the package name specifier [#](https://docs.npmjs.com/cli/v8/using-npm/package-spec)
[project-name] can optionally quickly define a custom installation name


## npm vs npx

The command `npm` is used to download **JavaScript** packages from [Node Package Manager](https://www.npmjs.com/), and `npx` is used to execute **JavaScript** packages downloaded this way.

The command `npm i` is used to install **JavaScript** packages as project dependencies while `npx` is suitable for running one-time commands or scripts. [#](https://sentry.io/answers/difference-between-npm-and-npx-in-javascript/) · [#](https://www.freecodecamp.org/news/npm-vs-npx-whats-the-difference/)


## `npm init` vs `npx`

Using `npx`, you can directly run a package's executable without the need for a global installation. On the other hand, `npm init` is used to initialize a new **Node.js** project and generate a `package.json` file.

The `create-` prefix is specific to certain packages or templates, such as `create-react-app` or `create-next-app`, which provide a streamlined way to initialize new projects. [#](https://docs.npmjs.com/cli/v9/commands/npm-init) · [#](https://stackoverflow.com/a/74382277/11104449)


## Command Line Flags

[List](https://docs.npmjs.com/cli/v9/using-npm/config)
[#](https://stackoverflow.com/questions/22891211/what-is-the-difference-between-save-and-save-dev/31358981#31358981) · [#](https://stackoverflow.com/questions/22891211/what-is-the-difference-between-save-and-save-dev/31358981#comment73145201_31358981)

[@latest](https://stackoverflow.com/a/74855146/11104449)