### [[Previous Step|Step 2]]

### Project Configuration

We will go over the configuration files, which will be used to compile and bundle our solution into a single javascript file.

## Update the Project Configuration [modern/package.json](/gunjandatta/spfx-upgrade/blob/main/modern/package.json)

We will update the project's configuration (package.json) file, which was created in the previous step. Find the properties listed below and update them to match. They will be referenced later on by webpack. The build command will bundle the raw JS, so we can debug the code. The prod command will minify the output.

```
"name": "my-table",
"description": "A classic SharePoint solution that will display list data in a datatable.",
"main": "src/index.ts",
"scripts": {
    "all": "npm run build && npm run prod",
    "build": "webpack --mode=development",
    "prod": "webpack --mode=production"
}
```

## Create the Configuration Files

### TypeScript [modern/tsconfig.json](/gunjandatta/spfx-upgrade/blob/main/modern/tsconfig.json)

```json
{
    "compilerOptions": {
        "target": "es5",
        "lib": [
            "dom",
            "es2015"
        ]
    },
    "include": [
        "src/**/*"
    ]
}
```

### WebPack [modern/webpack.config.js](/gunjandatta/spfx-upgrade/blob/main/modern/webpack.config.js)

The webpack configuration file will reference the dev libraries we downloaded in the previous step. These libraries are used to convert and bundle everything into a single JavaScript file.

```js
var project = require("./package.json");
var path = require("path");

// Return the configuration
module.exports = (env, argv) => {
    var isDev = argv.mode !== "production";
    return {
        // Set the main source as the entry point
        entry: [
            path.resolve(__dirname, project.main)
        ],

        // Output location
        output: {
            path: path.resolve(__dirname, "dist"),
            filename: project.name + (isDev ? "" : ".min") + ".js",
            publicPath: ""
        },

        // Resolve the file names
        resolve: {
            extensions: [".js", ".css", ".scss", ".ts"]
        },

        // Loaders
        module: {
            rules: [
                // SASS to JavaScript
                {
                    // Target the sass and css files
                    test: /\.s?css$/,
                    // Define the compiler to use
                    use: [
                        // Create style nodes from the CommonJS code
                        { loader: "style-loader" },
                        // Translate css to CommonJS
                        { loader: "css-loader" },
                        // Compile sass to css
                        {
                            loader: "sass-loader",
                            options: {
                                implementation: require("sass")
                            }
                        }
                    ]
                },
                // Handle Image Files
                {
                    test: /\.(jpe?g|png|gif|svg|eot|woff|ttf)$/,
                    loader: "url-loader"
                },
                // JavaScript
                {
                    // Target JavaScript files
                    test: /\.jsx?$/,
                    use: [
                        // JavaScript (ES5) -> JavaScript (Current)
                        {
                            loader: "babel-loader",
                            options: { presets: ["@babel/preset-env"] }
                        }
                    ]
                },
                // TypeScript to JavaScript
                {
                    // Target TypeScript files
                    test: /\.tsx?$/,
                    use: [
                        // JavaScript (ES5) -> JavaScript (Current)
                        {
                            loader: "babel-loader",
                            options: { presets: ["@babel/preset-env"] }
                        },
                        // TypeScript -> JavaScript (ES5)
                        { loader: "ts-loader" }
                    ]
                }
            ]
        }
    };
}
```

### [[Next Step|Step 4]]