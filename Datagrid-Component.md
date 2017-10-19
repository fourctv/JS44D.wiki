This Component provides Data Grid functionality, to display and interact with a list of records from a 4D Database.

[![https://gyazo.com/d75381f5cdbea2f9be82ce05bea845e4](https://i.gyazo.com/d75381f5cdbea2f9be82ce05bea845e4.png)](https://gyazo.com/d75381f5cdbea2f9be82ce05bea845e4)

The component is based on a KendoUI Grid widget, and displays contents of _JSFourDModel_ instances, from a _JSFourDCollection_.

### Inputs
The component's -selector- is **datagrid**, and it has the following inputs:
- **model**:
- **columns**: the grid's column configuration
- **selectionMode**: 
- **editable**:
- **filterable**:
- **sortable**:
- **columnMenu**:
- **height**:
- **excelFilename**:
- **useLazyLoading**:
- **optimizeGridLoading**:
- **pageSize**:
- **pageableRefresh**:
- **pageableSizes**:
- **pageableButtonCount**:
- **pageableMessage**:

### Events
The **Datagrid** Component dispatches the following events:
- **loadDataComplete**:
- **recordSelected**:

### Properties
**Datagrid** instances have the following properties:
- **dataProvider**:
- **recordCount**:
- **currentRecord**:
- **queryString**:
- **filterQuery**:
- **orderBy**:


## Functions
The **Datagrid** class provides the following functions:

### loadData()

### setOptions()

### refresh()

### selectedRow()

### selectedRowIndex()

### selectedRows()

### exportGridToExcel()

