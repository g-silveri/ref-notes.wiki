# Creating a *React* app

## Make a boilerplate using some of the most currently relevant technologies (*TypeScript*, *Sass*, *Tailwind CSS*, *ESLint*, *React*, *Next.js*, and *Redux Toolkit*)

### Complete command

```
npx create-next-app@latest --ts --tailwind --eslint --no-src-dir --app --import-alias --use-npm portfolio &&
cd portfolio &&
npm install -D prettier eslint-config-prettier &&
npm install @reduxjs/toolkit react-redux
```

```
npx create-next-app@latest --ts --tailwind --eslint --no-src-dir --app --import-alias --use-npm <my-app> &&
npm i -D typescript@latest &&
npm i -D @types/react@latest @types/react-dom@latest @types/node@latest &&
npx tsc@latest &&
npm i -D tailwindcss@latest &&
npx tailwindcss@latest init &&
npm i -D eslint@latest eslint-config-eslint@latest prettier@latest eslint-config-prettier@latest &&
npm i @reduxjs/toolkit@latest react-redux@latest &&
npm i -g sass@latest
```

***

### Table of contents

- [Node.js](./#1)
- [Base dependencies](./#2)
- [Redux](./#3)
- [Features](./#4)
- [Folder structure](./#5)
- [Component](./#6)
- [State management](./#7)
- [Sass](./#8)

### Steps

1.  Download and install the *latest* version of **Node.js** from the [official website](https://nodejs.org/en/).

2.  Create a new app using the full-stack **[Create Next App](https://nextjs.org/docs/api-reference/create-next-app)** [**React**](https://react.dev/) framework. [#](https://dev.to/rakumairu/next-js-typescript-tailwindcss-boilerplate-leo)
-   `npx create-next-app@latest --ts --tailwind --eslint --no-src-dir --app --import-alias --use-npm <my-app>` [#](https://nextjs.org/docs/app/api-reference/create-next-app#non-interactive) · [#](https://sentry.io/answers/difference-between-npm-and-npx-in-javascript/)

3.  Install base dependencies:
    1.  [**TypeScript**](https://github.com/vercel/next.js/tree/canary/examples/with-typescript#notes)
        -   `npm i -D typescript@latest`
        -   `npm i -D @types/react@latest @types/react-dom@latest @types/node@latest`
        -   `npx tsc@latest` [#](https://stackoverflow.com/a/54053816/11104449)
    1.  [**Tailwind CSS**](https://tailwindcss.com/docs/guides/create-react-app)
        -   `npm i -D tailwindcss@latest`
        -   `npx tailwindcss@latest init` (not needed as **Next.js** ships with a **Tailwind CSS** config file by default)
    1.  [**ESLint**](https://eslint.org/) & [**Prettier**](https://prettier.io/)
        -   `npm i -D eslint@latest eslint-config-eslint@latest prettier@latest eslint-config-prettier@latest` [#](https://stackoverflow.com/questions/66694306/any-downsides-to-installing-eslint-globally#comment117897594_66694306) · [#](https://stackoverflow.com/questions/66694306/any-downsides-to-installing-eslint-globally#comment117897952_66694306) · [#](https://prettier.io/docs/en/install.html#eslint-and-other-linters) · [#](https://www.imaginarycloud.com/blog/how-to-configure-eslint-prettier-in-react/) · [#](https://github.com/eslint/eslint/tree/main/packages/eslint-config-eslint#installation) · [#](https://github.com/prettier/eslint-config-prettier#eslint-config-prettier)

        **NOTE¹**: *Neither* the `npx eslint --init` initializer command *nor* the `npm init @eslint/config` quick start one that allows you to install and configure **ESLint** should be used in this context as **Next.js** already ships with its own **ESLint** config file by default.<br>
        **NOTE²**: The [**eslint-config-prettier**](https://github.com/prettier/eslint-config-prettier) lets you use your favorite shareable config without letting its stylistic choices get in the way when using **Prettier**. Notice that this config *only* turns rules *off*, so it only makes sense using it together with some other config.

4.  Consider using [**Redux Toolkit**](https://redux-toolkit.js.org/) over [**Redux**](https://redux.js.org/) (core library) for simplified and standardized setup:
-   In the terminal, navigate to the project folder (`cd <my-app>`).
-   `npm i @reduxjs/toolkit@latest react-redux@latest` [#](https://redux-toolkit.js.org/tutorials/quick-start#install-redux-toolkit-and-react-redux)

    **NOTE**: "When working with **Redux** and **React**, you *will want* to install and use [**React Redux**](https://react-redux.js.org/) (`react-redux`) to get it working better with **React**." [#](https://stackoverflow.com/a/67451143/11104449)

5.  Install **[Sass](https://sass-lang.com/)** support for **Create Next App**:
-   `npm i -g sass@latest` ([installation methods list](https://sass-lang.com/install))

6.  Create a basic folder structure:
-   In the `src` folder of your project, create a new folder named components.
-   Inside the components folder, create a new folder for each component you want to create (e.g., `Header`, `Footer`, `Portfolio`).

7.  Create your first [component](https://react.dev/reference/react-dom/components):
-   Inside one of your component folders (e.g., `Header`), create a new file named `Header.js`.
-   Add the necessary **React** and **Redux** imports at the top of the file.
-   Create a functional component that returns some JSX (e.g., a header element).
-   Export the component using export default `Header`.

8.  Add **Redux** state management:
-   In the `src` folder, create a new folder named `redux`.
-   Inside the `redux` folder, create a new file named `store.js`.
-   Import the `createStore` function from **Redux** and create a new store object.
-   Add a reducer function to handle state changes (this can be a simple function that returns an initial state).
-   Wrap your app component with the `Provider` component from **React-Redux**, passing in the **Redux** store as a prop.

9.  Add **Sass** styling:
-   Inside a component folder (e.g., `Header`), create a new file named `Header.scss`.
-   Write your **Sass** styling rules in this file.
-   Import the **Sass** file into your component file using import `./Header.scss`.
-   The **Sass** styles will be automatically compiled into CSS by `Create Next App`.


***


### Related topics:
-   [ESLint](https://github.com/g-silveri/ref-notes/wiki/ESLint)
-   [Markdown](https://github.com/g-silveri/ref-notes/wiki/Markdown)
-   [npm](https://github.com/g-silveri/ref-notes/wiki/npm)
-   [React](https://github.com/g-silveri/ref-notes/wiki/React)
-   [Redux](https://github.com/g-silveri/ref-notes/wiki/Redux)