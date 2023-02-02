### [[Previous Step|Step 1]]

## Project Setup

We will be using [Node Package Manage](https://www.npmjs.com/) to manage our libraries.

### Required Tools

- [NodeJS](https://nodejs.org/en/)
- [Visual Studio Code](https://code.visualstudio.com/) or equivalent

### Create the project

Create the project folder, and navigate to it in your console. Below is the command to create the project. We will use "--y" to auto-select the default options.

```
npm init --y
```

![create project](/gunjandatta/spfx-upgrade/wiki/images/createProject.png)

### Download Libraries

Open the project in VS Code. Press ctrl+` to display the terminal, which will be used to install the libraries using npm.

#### Required for Solution

Below are a list of libraries required by the solution. You can search [Node Packet Manager](https://www.npmjs.com/) for the library names. The `index.html` file has all of the references to the 3rd party libraries required by the solution.

* [jquery](https://jquery.com/)
* [bootstrap](https://github.com/datta-framework/dattatable)
* [datatables.net](https://datatables.net/)
* [datatables.net-bs5](https://datatables.net/examples/styling/bootstrap5.html)

We can specify the version # to ensure we match the version used in the classic solution.

```
npm i --save jquery@3.5.1 bootstrap@4.6.1 datatables.net datatables.net-bs5
```
_The 'i' is for "install"_
_The '--save' will update the package.json file's "dependencies" property._

![install dependencies](/gunjandatta/spfx-upgrade/wiki/images/installDependencies.png)

#### Required for Packaging Solution

We will be using [webpack](https://webpack.js.org/) and [babel](https://babeljs.io/) to compile and bundle the solution. Below are a list of libraries required to bundle and package the solutions.

* [@babel/core](https://babeljs.io)
    * [@babel/preset-env](https://babeljs.io/docs/en/babel-preset-env)
* [webpack](https://webpack.js.org/)
    * [babel-loader](https://www.npmjs.com/package/babel-loader)
    * [css-loader](https://www.npmjs.com/package/css-loader)
    * [html-loader](https://www.npmjs.com/package/html-loader)
    * [sass](https://www.npmjs.com/package/sass)
    * [sass-loader](https://www.npmjs.com/package/sass-loader)
    * [style-loader](https://www.npmjs.com/package/style-loader)
    * [ts-loader](https://www.npmjs.com/package/ts-loader)
    * [webpack-cli](https://webpack.js.org/api/cli/)

```
npm i --save-dev @babel/core @babel/preset-env webpack webpack-cli babel-loader css-loader html-loader sass sass-loader style-loader ts-loader
```
_The '--save-dev' will update the package.json file's "devDependencies" property._

![install dev dependencies](/gunjandatta/spfx-upgrade/wiki/images/installDevDependencies.png)

### [[Next Step|Step 3]]