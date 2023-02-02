### [[Previous Step|Step 3]]

### Migrate Code

This section will go over the conversion of the classic code to this modern solution.

#### index.html -> [modern/src/index.ts](/gunjandatta/spfx-upgrade/blob/main/modern/src/index.ts)

The `index.html` file contains the order of which the libraries are imported. We will do this first in the main TypeScript file.

```ts
// Import jQuery
import "jquery";

// Bootstrap
import "bootstrap";

// DataTables.net
import "datatables.net";
import "datatables.net-bs4";

// Custom Styling
import "./styles.scss";
```

#### data.js -> [modern/src/ds.ts](/gunjandatta/spfx-upgrade/blob/main/modern/src/ds.ts)

##### Intellisense

TypeScript brings the ability for 3rd party libraries to include intellisense, as well as having the ability to create our own. For this solution, we will define the item metadata that is loaded into the datatable.

```ts
// Item Interface
export interface IItem {
    "age": string;
    "name": string;
    "office": string;
    "position": string;
    "salary": string;
    "start-date": string;
}
```

##### [Sample Data](/gunjandatta/spfx-upgrade/blob/main/classic/data.js)

This solution uses sample data, so we will define a constant at the bottom of this file. This will help us understand the main class code. Copy the sample data from `data.js` to the array shown below.

```ts
// Sample Data
const SampleData = [
    { "name": "Gunjan Datta", "position": "Accountant", "office": "Tokyo", "age": "33", "start-date": "2008/11/28", "salary": "162700" },
    { "name": "Dade Register", "position": "Chief Executive Officer (CEO)", "office": "London", "age": "47", "start-date": "2009/10/09", "salary": "1200000" },
    { "name": "Joe Martinez", "position": "Junior Technical Author", "office": "San Francisco", "age": "66", "start-date": "2009/01/12", "salary": "86000" },
    ...
];
```

##### DataSource Class

The `data.js` file contains the code related to getting the data from SharePoint. We will create a new file to contain a class. It's important to note that the _spPageContextInfo global variable no longer exists on modern pages. This information comes from the context information within SPFx solutions. Our solution will no longer need us to define an element, due to SPFx passing this information to us. The data source must take this in as a reference, in order to use it in our custom JavaScript or utilizing 3rd party libraries like [gd-sprest](https://www.npmjs.com/package/gd-sprest) or PnP-JS(https://www.npmjs.com/package/@pnp/sp).

```ts
/**
 * DataSource
 */
export class DataSource {
    // Context Information
    private static _context: any = null;
    static get Context() { return this._context; }
    static set Context(value: any) { this._context = value; }

    // Loads the data
    static load(): PromiseLike<Array<IItem>> {
        // Return a promise
        return new Promise((resolve, reject) => {
            // Code to access SP List Data

            // Return sample data for this solution
            resolve(SampleData);
        });
    }
}
```

#### main.js -> [modern/src/dashboard.ts](/gunjandatta/spfx-upgrade/blob/main/modern/src/dashboard.ts)

The dashboard solution will render the datatables.net table. We will create a class that takes in the element to render to, and reference the DataSource to load the data. Since we have already loaded the libraries in the main project file, we only need to reference jQuery to render the datatable. The dashboard will reference the data source class to load the data, and render the datatable.

```ts
import * as $ from "jquery";
import { DataSource, IItem } from "./ds";

export class Dashboard {
    private _el: HTMLElement = null;

    // Constructor
    constructor(el: HTMLElement) {
        // Save the reference to the element
        this._el = el;

        // Load the data
        DataSource.load().then(items => {
            // Render the datatable
            this.render(items);
        });
    }

    // Renders the datatable
    private render(items: Array<IItem>) {
        // Renders the datatable
        $(this._el).DataTable({
            data: items,
            columns: [
                { title: "Name", data: "name" },
                { title: "Position", data: "position" },
                { title: "Office", data: "office" },
                { title: "Age", data: "age" },
                { title: "Start Date", data: "start-date" },
                { title: "Salary", data: "salary" }
            ]
        });
    }
}
```

#### main.js -> index.ts [modern/src/index.ts](/gunjandatta/spfx-upgrade/blob/main/modern/src/index.ts)

The classic solution will render to an element. Since this solution will imported by the SPFx solution, we will create a global variable for this solution that contains a render method.

```ts
// Solution References
import { DataSource } from "./ds";
import { Dashboard } from "./dashboard";

// Global Variable
const GlobalVariable = {
    render: (el: HTMLElement, context?) => {
        // See if the context exists
        if (context) {
            // Set the context information
            DataSource.Context = context;
        }

        // Render the dashboard
        new Dashboard(el);
    }
}

// Set the global variable
window["MyTableSolution"] = GlobalVariable;
```

#### main.css -> [modern/src/styles.scss](/gunjandatta/spfx-upgrade/blob/main/modern/src/styles.scss)

```scss
@import "~bootstrap/dist/css/bootstrap.min.css";
@import "~datatables.net-bs4/css/dataTables.bootstrap5.min.css";

#my-table_wrapper {
    margin-top: 30px;
}
```

### Test Solution

#### Build Solution

![Build the Solution](images/buildSolution.png)

From the command prompt, run `npm run all` to build the solution. The `dist` folder will contain the JS bundled files (dev and prod).

##### Could not load TypeScript Error

If you receive an error saying TypeScript is not available, you can either install it globally or within the solution.

**Global Installation**
```js
npm i -g typescript
```

**Local Installation**
```js
npm i --save-dev typescript
```

##### Can't resolve `popper.js` Error

If you receive an error stating the `popper.js` could not be found, then you will need to include the `popper.js` library. Run the following command to install the library.

```js
npm i --save popper.js
```

##### Other Issues Building

[Please submit an issue](/gunjandatta/spfx-upgrade/issues) if you are still having problems building the solution.

#### Create Test Page

Access your SharePoint Online tenant and perform the following steps:

1. Upload the `dist/my-table.js` to the SiteAssets library in the folder of your selection
2. Create a classic webpart page
3. Add a Content Editor or Script Editor webpart
4. Set the webpart content to the following:

```html
<script type="text/javascript" src="/sites/dev/SiteAssets/spfx-upgrade/my-table.js"></script> 
<table id="my-table" class="dataTable">
    <thead>
        <th>Name</th>
        <th>Position</th>
        <th>Office</th>
        <th>Age</th>
        <th>Start Date</th>
        <th>Salary</th>
    </thead>
</table> 
<script type="text/javascript">
    MyTableSolution.render(document.querySelector("#my-table"));
</script>
```
5. Save the page and view the datatable

![Test the Solution](images/testSolution.png)

### [[Next Step|Step 5]]