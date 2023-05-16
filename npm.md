## Symbol conventions in programming documentation

The following symbols are examples of common notation used in programming and command syntax to represent specific meanings or indicate placeholders.<br>
Their usage helps to clarify the structure of the command and distinguish between required and optional elements.

-   `<>` (*angle brackets* or *chevrons*) typically represent a required placeholder. It indicates that you need to replace the placeholder with an appropriate value or argument. For example, `<command>` represents the actual command you want to run.
-   `<>` (*angle brackets* or *chevrons*) are often used to represent placeholders or variables that need to be replaced with actual values. For example, in a function signature, you might see `<parameter>` indicating that you should provide the name of a parameter.
-   `[]` (*square brackets*) usually represent optional placeholders. It indicates that the enclosed value or argument is optional and can be omitted if not needed. For example, `[options]` and `[arguments]` are optional parts of the command that you can include based on your specific requirements.
-   `[]` (*square brackets*) are sometimes used in documentation to denote optional items or parameters. For example, `[options]` might indicate that certain options can be included but are not required.

-   `|` (*pipe symbol*) is occasionally used in documentation to represent a choice or alternative. It signifies that you can select one option from multiple possibilities. For instance, `command1 | command2` might indicate that you can use either `command1` *or* `command2`.
-   `...` (*ellipsis*) is often used to indicate that there can be additional items or parameters in a given context. For example, `[arguments...]` might indicate that you can provide multiple arguments, and the ellipsis suggests that you can have any number of them.


## Structure

When writing a CLI command, the order of the options and arguments can be important, and it follows a specific syntax. The general structure of a CLI command is:

```
<command> [options] [arguments]
<command> [<package-spec>]
<command> <@scope>`
```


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