I listed some APIs of TablePlus Plugin for people want to play with it. Before official release, the APIs maybe changed (We are building a website to host documents and blogs).

## 1. Example template

Please checkout [DummiesData](https://github.com/TablePlus/DummiesData)

## 2. context

The `context` is a variable passed from TablePlus, it holds data of workspace.

Instance methods
```
  // Reload views
  func reload()

  // Reload data source
  func refresh()

  // Commit the changes to server
  func commit()

  // Discard all the changes
  func discard()

  // Get list of all tables
  func tables() -> [TableExport]

  // Get the crrent tables
  func selectedTable() -> TableExport?

  // Get present rows
  func presentedRows() -> [RowDataProtocolExport]

  // Execute a SQL command
  func execute(_ query: String, _ callback: JSValue)

  // Show alert
  func alert(_ title: String, _ content: String)

  // Clicked row
  func clickedRow() -> RowDataProtocolExport?

  // Clicked row value
  func clickedRowValue() -> String?

  // Selected rows
  func selectedRows() -> [RowDataProtocolExport]

  // Clicked column
  func clickedColumnName() -> String?

  // Open URL in default browser
  func openURL(_ url: String)
```
## 3. Table

The `Table` is class represent Table data in Workspace

Instance methods
```
  // fetch table info
  func info(_ callback:(dictionary) -> Void)

  // fetch table rows
  func getRows(_ offset: Int, _ limit: Int, _ callback:([RowData]) -> Void)

  // add a new row to table
  func addEmptyRow(_ value: [String: Any]) -> RowData?

  // Add to insert listing
  func addToInsert(_ row: RowData)
```

## 4. RowData

The `RowData` class is class represent RowData data in Table

Instance methods

```
 // Get raw data
  func raw(_ name: String) -> String?

  // Get edited value
  func editedRaw(_ name: String) -> String?

  // Get last value
  func lastValue(_ name: String) -> String?

  // is field modified
  func isModified(_ name: String) -> Int

  // update field
  func update(_ name: String, _ value: String?)

  // set default for field
  func setConstant(_ name: String, _ constant: String)
```

For more detail about `how to write and install a plugin` please checkout [DummiesData](https://github.com/TablePlus/DummiesData)