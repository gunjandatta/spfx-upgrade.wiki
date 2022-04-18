### [[Previous Step|Step 4]]

## Create SPFx Solution

Create the project folder, by running the following command:

```
mkdir spfx
cd spfx
```

Navigate to it in your console and run the command shown below to create the project.

```
yo @microsoft/sharepoint
```

Enter the following options: _(Use default option if not displayed below)_

* Solution Name: **my-table-webpart**
* Target Baseline: **SharePoint Online only (latest)**
* Location of Files: **Use the current folder**
* Type of Solution: **WebPart**
* Name of Web Part: **MyTable**
* WebPart Description: **A sample SPFx webpart.**
* Framework: **No JavaScript Framework**

![Create SPFx Project](images/createSPFxProject.png)

## Create Clean-Up Script

The clean-up script will delete the SPFx package solution.

### [modern/clean.js](/gunjandatta/spfx-upgrade/blob/main/modern/clean.ts)

```js
const path = require("path");
const project = require("./package.json");
const fs = require("fs");

// Get the spfx package
const srcFile = path.join(__dirname, "dist/" + project.name + ".sppkg");

// See if it exists
if (fs.existsSync(srcFile)) {
    // Delete the file
    fs.unlinkSync(srcFile);

    // Log
    console.log("Deleted the SPFx package");
} else {
    // Log
    console.log("SPFx package doesn't exist");
}
```

## Update Build Process

### [modern/package.json](/gunjandatta/spfx-upgrade/blob/main/modern/package.json)

Update the main package.json build process to include the SPFx solution.

```json
{
    "scripts": {
        "all": "npm run clean && npm run build && npm run prod && npm run spfx",
        "build": "webpack --mode development",
        "clean": "node ./clean.js",
        "prod": "webpack --mode production",
        "spfx": "cd ../spfx && npm run package"
    },
}
```

### [spfx/package.json](/gunjandatta/spfx-upgrade/blob/main/spfx/package.json)

Update the SPFx package.json build process to include a package option.

```json
{
    "scripts": {
        "build": "gulp bundle",
        "clean": "gulp clean",
        "package": "gulp clean && gulp build --ship && gulp bundle --ship && gulp package-solution --ship",
        "test": "gulp test"
    },
}
```

## Update the SPFx Configuration

### [spfx/config/package-solution.json](/gunjandatta/spfx-upgrade/blob/main/spfx/config/package-solution.json)

Update the location of the package.

```
"paths": {
  "zippedPackage": "../../modern/dist/my-table.sppkg"
}
```

## Reference Classic Solution

### Reference the Library [spfx/src/webparts/myTable/MyTableWebPart.ts](/gunjandatta/spfx-upgrade/blob/main/spfx/src/webparts/myTable/MyTableWebPart.ts)

We will reference the classic solution's library.

```
// Reference the solution
import "../../../../modern/dist/my-table.min.js";
declare var MyTableSolution;
```

#### Render Method

The table element template we created in the content editor webpart will be defined here. Since we are importing the global library from our modern solution, we can simply call the render method passing the following information:

* el - The SPFx element to render the solution to.
* context - The page context information required for interacting with the REST API.

```
public render(): void {
    // Render the table element
    this.domElement.innerHTML = `
<table id="my-table">
  <thead>
    <th>Name</th>
    <th>Position</th>
    <th>Office</th>
    <th>Age</th>
    <th>Start Date</th>
    <th>Salary</th>
  </thead>
</table>`;

    // Render the application
    MyTableSolution.render(this.domElement.querySelector("#my-table"), this.context);
}
```

## Demo

### Trust Certificate

The following command may need to be run the first time you test or build the solution: ```gulp trust-dev-cert```

### Build App Package

From the modern sub-folder of the project, run the ```npm run all``` command to build all solutions.

#### Upload the App Package

![add spfx package](/gunjandatta/spfx-upgrade/wiki/images/addSPFxPackage.png)

Deploy the solution

![deploy solution](/gunjandatta/spfx-upgrade/wiki/images/deploySolution.png)

_Note - Check the box to enable the solution to be made available on all site collections. This will be required for Teams deployment. If this option isn't available, then we will update the configuration in the next step to ensure we can deploy it to Teams._

#### Add App to Site

If the app wasn't enabled in all site collections, then we will need to add it to the site collection we want to test it in. Go to the site we previously deployed the solution to access the site contents. Click on "Add" then select "App" from the menu. Select the SPFx solution we just deployed.

### Add the WebPart

Create a page to demo the solution on. In edit mode, click on the "+" button to add a webpart.

![add spfx webpart](/gunjandatta/spfx-upgrade/wiki/images/addSPFxWebPart.png)

Select the "Dashboard" and the solution will be displayed.

![view table](/gunjandatta/spfx-upgrade/wiki/images/viewSPFxWebPart.png)

### [[Next Step|Step 6]]