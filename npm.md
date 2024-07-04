## Symbol conventions in programming documentation

The following recurring notations are commonly employed in programming and command syntax to convey precise meanings or exemplify placeholders.<br>
Their usage helps to clarify the structure of the command and distinguish between required and optional elements.

-   `<>` (*angle brackets* or *chevrons*) — typically represent *required* placeholders or variables, indicating the need to replace them with appropriate values or arguments. For example, `<command>` refers to the actual command you want to run.
-   `[]` (*square brackets*) — usually denote optional items or parameters. For instance, `[options]` and `[arguments]` represent parts of the command that can be omitted if not necessary.
-   `|` (*pipe symbol*) — is occasionally used in documentation to show alternatives. It allows you to choose one option from multiple possibilities. For example, `command1 | command2` provides the choice to use either `command1` *or* `command2`.
-   `...` (*ellipsis*) — often indicates the possibility of additional items or parameters in a given context. For instance, `[arguments...]` allows for multiple arguments, and the ellipsis suggests that any number of those can be provided.


## Structure

When writing a CLI command, the order of the components can be important and should follow a determined format.<br>
The general structure of a CLI command is:

`npm/npx <command> [options] [arguments]`

Where:
-   `<command>` stands for the main command to be executed (e.g., `install`, `run`, `test` and `start`) [#](https://docs.npmjs.com/cli/v9/commands)
-   `[options]` are flags or parameters that modify its behavior and usually start with a hyphen (-) or double hyphen (--). [#](https://docs.npmjs.com/cli/v9/using-npm/config#shorthands-and-other-cli-niceties)
-   `[arguments]` represent additional values required by the command (`npm install --global [package-spec] [project-name]`). [#](https://docs.npmjs.com/cli/v9/using-npm/package-spec#description) · [#](https://docs.npmjs.com/cli/v9/using-npm/package-spec#package-name) · [#](https://docs.npmjs.com/cli/v9/using-npm/scope#description)


## `npm` vs `npx`

The command `npm` is used to *download* **JavaScript** packages from [Node Package Manager](https://www.npmjs.com/), and `npx` is used to execute **JavaScript** packages downloaded this way.

The command `npm i` is used to *install* **JavaScript** packages as project dependencies while `npx` is suitable for running one-time commands or scripts. [#](https://sentry.io/answers/difference-between-npm-and-npx-in-javascript/) · [#](https://www.freecodecamp.org/news/npm-vs-npx-whats-the-difference/)


## `npm init` vs `npx`

Using `npx`, you can directly run a package's executable without the need for a global installation. On the other hand, `npm init` is used to initialize a new **Node.js** project and generate a `package.json` file.

The `create-` prefix is specific to certain packages or templates, such as `create-react-app` or `create-next-app`, which provide a streamlined way to initialize new projects. [#](https://docs.npmjs.com/cli/v9/commands/npm-init) · [#](https://stackoverflow.com/a/74382277/11104449)


## Command Line Flags

`npm install npm@latest -g` - updates npm [#](https://www.geeksforgeeks.org/how-to-update-npm/)
`npm update -g` - update all globally installed packages

[List](https://docs.npmjs.com/cli/v9/using-npm/config)
[#](https://stackoverflow.com/questions/22891211/what-is-the-difference-between-save-and-save-dev/31358981#31358981) · [#](https://stackoverflow.com/questions/22891211/what-is-the-difference-between-save-and-save-dev/31358981#comment73145201_31358981)

[@latest](https://stackoverflow.com/a/74855146/11104449)