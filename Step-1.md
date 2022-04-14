This section will give an overview of the classic solution we will upgrade to SPFx.

### Classic Solution

![solution](/gunjandatta/spfx-upgrade/wiki/images/classic-solution.png)

The solution will utilize a content editor webpart which to load the index.html file.

#### [index.html](/gunjandatta/spfx-upgrade/blob/main/classic/index.html)

This file will load the 3rd party libraries required by the solution. It will reference the custom solution's JavaScript and CSS files, which will render a datatable to the table element with id `my-table`.

```html
<!-- JQuery v3.5.1 Dependency -->
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.min.js"></script>

<!-- Bootstrap v4.6.0 -->
<link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/css/bootstrap.min.css">
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/js/bootstrap.bundle.min.js"></script>

<!-- Datatables.net -->
<script type="text/javascript" src="https://cdn.datatables.net/1.11.5/js/jquery.dataTables.min.js"></script>

<!-- Datatables.net Bootstrap Plugin -->
<link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/1.11.5/css/dataTables.bootstrap4.min.css">
<link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/buttons/2.2.2/css/buttons.bootstrap4.min.css">
<script type="text/javascript" src="https://cdn.datatables.net/1.11.5/js/dataTables.bootstrap4.min.js"></script>

<!-- Custom Solution -->
<link rel="stylesheet" type="text/css" href="main.css">
<table id="my-table">
    <thead>
        <th>Name</th>
        <th>Position</th>
        <th>Office</th>
        <th>Age</th>
        <th>Start Date</th>
        <th>Salary</th>
    </thead>
</table>
<script type="text/javascript" src="data.js"></script>
<script type="text/javascript" src="main.js"></script>
```

#### [data.js](/gunjandatta/spfx-upgrade/blob/main/classic/data.js)

This file will contain the functions associated with getting data from SharePoint. A global variable called `DataSource` will contain a method `getData` which will return the data for the table.

```js
const DataSource = (function () {
    return {
        getData: function () {
            return [
                { "name": "Gunjan Datta", "position": "Accountant", "office": "Tokyo", "age": "33", "start-date": "2008/11/28", "salary": "162700" },
                { "name": "Dade Register", "position": "Chief Executive Officer (CEO)", "office": "London", "age": "47", "start-date": "2009/10/09", "salary": "1200000" },
                { "name": "Joe Martinez", "position": "Junior Technical Author", "office": "San Francisco", "age": "66", "start-date": "2009/01/12", "salary": "86000" },
                ...
            ];
        }
    }
})();
```

#### [main.js](/gunjandatta/spfx-upgrade/blob/main/classic/main.js)

This file will render get the data and render the datatable.

```js
// Render the datatable
$('#my-table').DataTable({
    data: DataSource.getData(),
    columns: [
        { title: "Name", data: "name" },
        { title: "Position", data: "position" },
        { title: "Office", data: "office" },
        { title: "Age", data: "age" },
        { title: "Start Date", data: "start-date" },
        { title: "Salary", data: "salary" }
    ]
});
```

#### [main.css](/gunjandatta/spfx-upgrade/blob/main/classic/main.css)

This file will contain the custom CSS to ensure it renders correctly in SharePoint.

```css
#my-table_wrapper {
    margin-top: 30px;
}
```

### [[Next Step|Step 2]]