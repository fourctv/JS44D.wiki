This Component provides Data Grid functionality, to display and interact with a list of records from a 4D Database.

[![https://gyazo.com/d75381f5cdbea2f9be82ce05bea845e4](https://i.gyazo.com/d75381f5cdbea2f9be82ce05bea845e4.png)](https://gyazo.com/d75381f5cdbea2f9be82ce05bea845e4)

The component is based on a [KendoUI Grid widget](https://docs.telerik.com/kendo-ui/controls/data-management/grid/overview), and displays contents of [_FourDModel_](https://github.com/fourctv/JS44D/wiki/FourDModel-Class) instances, from a [_FourDCollection_](https://github.com/fourctv/JS44D/wiki/FourDCollection-Class).

### Inputs
The component's _selector_ is **"datagrid"**, and it has the following inputs:
- **model**: the **FourDModel** class representing the 4D Database records displayed on the Grid
- **columns**: the Grid's column configuration
- **selectionMode**: defines how grid selection should work (defaults to single, row)
- **filterable**: flag to indicate if grid is filterable, individual columns can have their own setting (defaults to true)
- **sortable**: flag to indicate if grid is sortable, individual columns can have their own setting (defaults to true)
- **columnMenu**: flag to indicate if the column menu should be active for all columns on the grid (defaults to true)
- **height**: the Grid height on the page, can take any of the valid css height values, including calculated height
- **excelFilename**: Filename to use when exporting grid contents to Excel
- **useLazyLoading**: option to use lazyloading, leaving paging to be done on server side (defaults to true)
- **optimizeGridLoading**: if using a FourDModel, this flag will optimize the loading of data, by bringing only the columns used on the grid, instead to retrieve entire records
- **pageSize**: if using lazyloading, define the max # of records to retrieve from 4D
- **pageableRefresh**: enable refresh button on the paging bar (default true)
- **pageableSizes**: to display page sizes drop down on the paging toolbar (default true)
- **pageableButtonCount**: defines max number of buttons to display on the paging toolbar (default 5) 
- **pageableMessage**: defines message pattern to display on the paging toolbar, the default is `'{0} - {1} of {2} items'`

### Events
The **Datagrid** Component dispatches the following events:
- **loadDataComplete**: emitted when grid data has been completely loaded; event's payload is the # of records received
- **recordSelected**: emitted when a record is double-clicked; event's payload is the selected record instance

### Class Properties
**Datagrid** instances have the following properties:
- **dataProvider**: the Grid's **FourDCollection** instance
- **recordCount**: total record count on the current selection
- **currentRecord**: currently selected record instance
- **queryString**: 
- **filterQuery**:
- **orderBy**:


## Functions
The **Datagrid** class provides the following functions:

### loadData()
This function populates the grid with the result of a 4D query

The function takes 3 arguments:
- **query**: the [_Query String_](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String) setting the criteria for the record set to retrieve from 4D
- **filter**: an additional [_Query String_](https://github.com/fourctv/FourDRESTApi/wiki/The-JS44D-Query-String), to further reduce the resulting record selection; optional, if set, the resulting record selection will have to meet both the _query_ and the _filter_ criteria
- **orderby**: optional Order By clause to retrieve records in a desired sort order.
  - _&gt;table.field_ : to sort records by table.field in ascending order
  - _&lt;table.field_ : to sort records by table.field in descending order

When the record set has been received from 4D, this function will emit the ***loadDataComplete** event.

### setOptions()
Changes and set new [kendo-ui options](https://docs.telerik.com/kendo-ui/api/javascript/ui/grid#methods-setOptions).

### refresh()
Refresh DataGrid data. Resends the query to 4D and refreshes displayed data.

### selectedRow()
Returns currently selected grid row. Method returns the *FourDModel* for the currently selected row.

### selectedRowIndex()
Method returns the index of the currently selected row.

### selectedRows()
This method returns currently selected rows indices, if multiple selection enabled.

### exportGridToExcel()
Exports grid data to Excel.