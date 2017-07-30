I listed some APIs of TablePlus Plugin for people want to play with it. Before official release, the APIs may changes (We are buiding the website to host the documents and blog).

## 1. Example template

Please checkout [DummiesData](https://github.com/TablePlus/DummiesData)

## 2. `context`.

The context is a variable passed from TablePlus, it holds data of workspace.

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
  func tables() -> [Table]

  // Get the crrent tables
  func selectedTable() -> Table?

  // Get present rows
  func presentedRows() -> [RowData]

  // Execute a SQL command
  func execute(_ query: String, _ callback: ((Result) -> Void)?)

  // Render a HTML page
  func renderHTML(_ html: String)

  // Bundle path
  func bundlePath() -> String?

  // Show alert
  func alert(_ title: String, _ content: String)
```
## 3. `Table`.

The Table is class represent Table data in Workspace

Instance methods
```
  // fetch table info
  func info(_ callback:(dictionary) -> Void)

  // fetch table rows
  func getRows(_ offset: Int, _ limit: Int, _ callback:([RowData]) -> Void)

  // add a new row to table
  func addEmptyRow(_ value: [String: Any]) -> RowDataProtocolExport?

  // Add to insert listing
  func addToInsert(_ row: RowDataProtocolExport)
```

## 4. RowData

The RowData class is class represent RowData data in Table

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

  // is field default
  func isDefault(_ name: String) -> Int

  // update field
  func update(_ name: String, _ value: String?)

  // set default for field
  func setDefault(_ name: String, _ isDefault: Int)
```

For more detail about `how to write and install a plugin` please checkout [DummiesData](https://github.com/TablePlus/DummiesData)
We will build a website with documents when release Plugin official.
