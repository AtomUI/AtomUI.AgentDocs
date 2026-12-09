# DataGrid

> A data table with editable, sortable, filterable and groupable columns, row details, selection and paging. A row source that supports range loading is read by range instead of as a whole.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls.DataGrid`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AppliedPageRequest` | `DataGridPageRequest?` |  | The PageRequest that the presented rows were loaded for, or null while no snapshot is applied. It is updated together with AppliedQuery. |  |
| `AppliedQuery` | `DataGridQuery` |  | The Query that the presented rows were loaded for. It follows Query only when a load succeeds or falls back to the previous snapshot, and it is empty while no snapshot is applied. |  |
| `AutoGenerateColumns` | `bool` |  | Gets or sets a value that indicates whether columns are created automatically from the source schema. |  |
| `BodyPadding` | `Thickness` |  | Gets or sets the fixed insets around the body viewport in device-independent pixels. The header background spans the grid width. Header cells use the horizontal insets to align with body cells. Each side must be finite and nonnegative. The default is zero on all sides. |  |
| `BottomPaginationAlign` | `PaginationAlign` | PaginationAlign.End | Alignment of the pager at the bottom edge of the grid; End by default. The extra content of that pager is placed on the opposite side: on the left at End, otherwise on the right. |  |
| `BottomPaginationExtraContent` | `object?` |  | Gets or sets the extra content shown on the opposite side of the bottom pagination. |  |
| `BottomPaginationExtraContentTemplate` | `IDataTemplate?` |  | Gets or sets the template used to render BottomPaginationExtraContent. |  |
| `CanUserFilterColumns` | `bool` | false | Gets or sets a value that indicates whether the user can filter columns by clicking the column filter indicator. |  |
| `CanUserReorderColumns` | `bool` |  | Gets or sets a value that indicates whether the user can change the column display order by dragging column headers with the mouse. |  |
| `CanUserReorderRows` | `bool` | false | Gets or sets a value that indicates whether the user can change the row order by dragging row reorder handle with the mouse. |  |
| `CanUserResizeColumns` | `bool` |  | Gets or sets a value that indicates whether the user can adjust column widths using the mouse. |  |
| `CanUserSortColumns` | `bool` | false | Gets or sets a value that indicates whether the user can sort columns by clicking the column header. |  |
| `ClipboardCopyMode` | `DataGridClipboardCopyMode` | DataGridClipboardCopyMode.ExcludeHeader | The property which determines how DataGrid content is copied to the Clipboard. |  |
| `ColumnGroups` | `ObservableCollection<IDataGridColumnGroupItem>` |  | The root nodes of the column group tree, shown in the group header row above the column headers while the collection is not empty. A node is either a group that nests columns and other groups, or a column. |  |
| `ColumnHeaderHeight` | `double` | double.NaN | Gets or sets the height of the column headers row. |  |
| `ColumnWidth` | `DataGridLength` | DataGridLength.Auto | Gets or sets the standard width or automatic sizing mode of columns in the control. |  |
| `Columns` | `ObservableCollection<DataGridColumn>` |  | Gets a collection that contains all the columns in the control. we use a backing field here because the field's type is a subclass of the property's |  |
| `CurrentColumn` | `DataGridColumn?` |  | Gets or sets the column that contains the current cell. |  |
| `CurrentRowKey` | `DataGridRowKey?` |  | The key of the current row, or null when the grid has no current row. A key whose IsValid is false throws ArgumentException. With range presentation active, a key that is in the committed data moves the current cell to its row and commits the active edit; any other value clears the current cell. |  |
| `CustomOperatingIndicator` | `object?` |  | Content that replaces the built-in loading indicator. null keeps the built-in one. |  |
| `CustomOperatingIndicatorTemplate` | `IDataTemplate?` |  | Template that builds CustomOperatingIndicator. Changing it re-evaluates that content. |  |
| `EmptyIndicator` | `object?` |  | Content shown in place of the rows while the data source is empty. The default is an Empty control of middle size with the simple preset image. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | Template that builds EmptyIndicator. Changing it re-evaluates EmptyIndicator. |  |
| `Footer` | `object?` |  | Content of the footer area below the table and above the bottom pager. The area exists only while this is not null. |  |
| `FooterTemplate` | `IDataTemplate?` |  | Template that builds Footer. Changing it re-evaluates Footer. |  |
| `GridLinesVisibility` | `DataGridGridLinesVisibility` | DataGridGridLinesVisibility.Horizontal | Gets or sets a value that indicates which grid lines separating inner cells are shown. |  |
| `GroupExpansion` | `DataGridGroupExpansion` |  | Which groups of Query are expanded; all of them by default. Assigning a value commits the active edit (the assignment is dropped when the commit fails) and reloads the rows. ExpandGroup and CollapseGroup change a single group. |  |
| `HeadersVisibility` | `DataGridHeadersVisibility` | DataGridHeadersVisibility.Column | Gets or sets a value that indicates the visibility of row and column headers. |  |
| `HorizontalScrollBarVisibility` | `ScrollBarVisibility` |  | Gets or sets a value that indicates how the horizontal scroll bar is displayed. |  |
| `IsDataStale` | `bool` |  | true while the presented rows are known to be out of date: after a mutation or an invalidation requested a reload, until that reload succeeds. |  |
| `IsFrameBorderVisible` | `bool` | false | Draws the border of the outer frame with BorderThickness and rounds all four corners with CornerRadius. When false, the frame border has no thickness, only the top corners are rounded, the separator under the title is hidden and the last row keeps its bottom grid line. The default is false. |  |
| `IsHideOnSinglePage` | `bool` |  | Hides the pager while all rows fit on one page, that is while TotalItemCount is not greater than the page size. |  |
| `IsMotionEnabled` | `bool` |  | Turns the animations of the grid and its parts on or off. The template passes the value to both pagers, and the theme's default is the EnableMotion design token. |  |
| `IsOperating` | `bool` |  | Shows the loading indicator over the grid content while true. The indicator also shows while LoadState is Loading, whatever this property is. |  |
| `IsReadOnly` | `bool` |  | Gets or sets a value that indicates whether the user can edit the values in the control. |  |
| `IsRowDetailsFrozen` | `bool` |  | Gets or sets a value that indicates whether the row details sections remain fixed at the width of the display area or can scroll horizontally. |  |
| `IsRowGroupHeadersFrozen` | `bool` | true | Gets or sets a value that indicates whether the row group header sections remain fixed at the width of the display area or can scroll horizontally. |  |
| `IsScrollInertiaEnabled` | `bool` |  | Gets or sets whether scroll gestures should include inertia in their behavior and value. |  |
| `IsShowPageSizeSelector` | `bool` | true | Gets or sets whether the pagination area includes a page-size selector. |  |
| `IsSorterTooltipVisible` | `bool` | true | If header show next sorter direction tooltip |  |
| `IsValid` | `bool` |  | Whether the grid content is valid. false adds the invalid pseudo-class. The setter is internal. |  |
| `ItemsSource` | `IDataGridSource?` |  | Gets or sets the range-based data source that supplies the grid. |  |
| `LeftFrozenColumnCount` | `int` |  | Gets or sets the number of left edge columns that the user cannot scroll horizontally. |  |
| `LoadError` | `Exception?` |  | The error of the latest failed load, set together with LoadState Error. It is cleared when the next load starts and after a load succeeds. |  |
| `LoadState` | `DataGridLoadState` |  | The state of the latest data load. It is Ready after a load succeeds and Error after one fails; Loading also shows the loading indicator. |  |
| `MaxColumnWidth` | `double` | DefaultMaxColumnWidth | Gets or sets the maximum width of columns in the DataGrid . |  |
| `MinColumnWidth` | `double` | DefaultMinColumnWidth | Gets or sets the minimum width of columns in the DataGrid. |  |
| `OperatingMsg` | `string?` |  | Text shown with the loading indicator. The theme's default is the Operating language resource. |  |
| `PageRequest` | `DataGridPageRequest?` |  | The data window that the grid asks the source for, given by its start index and its row count. null leaves the window to the grid, which derives it from the current page and PageSize. Assigning a value commits the active edit (the assignment is dropped when the commit fails), copies the row count into PageSize (0 for null) and reloads the rows. |  |
| `PageSize` | `int` |  | The number of rows per page; 0 by default. 0 hides the pager and disables paging. Assigning PageRequest overwrites this value with the row count of the request. |  |
| `PaginationVisibility` | `DataGridPaginationVisibility` | DataGridPaginationVisibility.Bottom | The edges of the grid that show a pager; the bottom edge by default. No pager is shown while the page size is 0, while there is no data or while IsHideOnSinglePage applies. |  |
| `Query` | `DataGridQuery` |  | The filters, sorts and groups that the grid applies to its data. Assigning a new value commits the active edit (the assignment is dropped when the commit fails), expands all groups when the groups changed, moves PageRequest back to the first page, raises QueryChanged and reloads the rows. |  |
| `RightFrozenColumnCount` | `int` |  | Gets or sets the number of right edge columns that the user cannot scroll horizontally. |  |
| `RowDetailsTemplate` | `IDataTemplate?` |  | Gets or sets the template that is used to display the content of the details section of rows. |  |
| `RowDetailsVisibilityMode` | `DataGridRowDetailsVisibilityMode` | DataGridRowDetailsVisibilityMode.Collapsed | Gets or sets a value that indicates when the details sections of rows are displayed. |  |
| `RowGroupTheme` | `ControlTheme` |  | Gets or sets the theme applied to all row groups. |  |
| `RowHeaderContentTemplate` | `IDataTemplate?` |  | Gets or sets the template that is used to display the content of the row header. |  |
| `RowHeaderWidth` | `double` | double.NaN | Gets or sets the width of the row header column. |  |
| `RowHeight` | `double` | double.NaN | Gets or sets the standard height of rows in the control. |  |
| `RowSpacing` | `double` |  | Gets or sets the gap between adjacent data rows in device-independent pixels. Group headers interrupt the sequence of data rows. The value must be finite and nonnegative. The default is zero. |  |
| `SelectTriggerType` | `DataGridSelectTriggerType` | DataGridSelectTriggerType.SelectIndicator | Get or trigger the type of row selection |  |
| `Selection` | `DataGridSelectionState` |  | The row selection: explicit keys, index intervals and all rows matching a query, minus the excluded keys. The default value selects nothing. An assigned value is normalized for SelectionMode before it is stored, and SelectionChanged is raised after the new state has been stored. |  |
| `SelectionMode` | `DataGridSelectionMode` | DataGridSelectionMode.None | Gets or sets the selection behavior of the data grid. |  |
| `SizeType` | `CustomizableSizeType` | CustomizableSizeType.Large | Density preset of the grid parts. The pagers, rows, row headers and column group headers take their sizes from it. |  |
| `Title` | `object?` |  | Content of the title area above the table. The area exists only while this is not null. |  |
| `TitleTemplate` | `IDataTemplate?` |  | Template that builds Title. Changing it re-evaluates Title. |  |
| `TopPaginationAlign` | `PaginationAlign` | PaginationAlign.End | Alignment of the pager at the top edge of the grid; End by default. The extra content of that pager is placed on the opposite side: on the left at End, otherwise on the right. |  |
| `TopPaginationExtraContent` | `object?` |  | Gets or sets the extra content shown on the opposite side of the top pagination. |  |
| `TopPaginationExtraContentTemplate` | `IDataTemplate?` |  | Gets or sets the template used to render TopPaginationExtraContent. |  |
| `TotalEntryCount` | `int` |  | The number of presentation entries in the applied snapshot: the rows plus the group headers. It is updated together with AppliedQuery. |  |
| `TotalItemCount` | `long` |  | The total number of data rows that the source reports for AppliedQuery, over all pages. It is updated together with AppliedQuery. |  |
| `VerticalScrollBarVisibility` | `ScrollBarVisibility` |  | Gets or sets a value that indicates how the vertical scroll bar is displayed. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `AutoGeneratingColumn` | `DataGridAutoGeneratingColumnEventArgs` | Yes | Occurs one time for each public, non-static property in the bound data type when the source schema is changed and the AutoGenerateColumns property is true. |
| `BeginningEdit` | `DataGridBeginningEditEventArgs` | Yes | Occurs before a cell or row enters editing mode. |
| `CellEditEnded` | `DataGridCellEditEndedEventArgs` | No | Occurs after cell editing has ended. |
| `CellEditEnding` | `DataGridCellEditEndingEventArgs` | Yes | Occurs immediately before cell editing has ended. |
| `CellPointerPressed` | `DataGridCellPointerPressedEventArgs` | No | Occurs when cell is mouse-pressed. |
| `ColumnDisplayIndexChanged` | `DataGridColumnEventArgs` | No | Occurs when the DisplayIndex property of a column changes. |
| `ColumnDraggingOver` | `DataGridColumnDraggingOverEventArgs` | No | This event is dispatched when the drag indicator is dragged to a specific column. |
| `ColumnReordered` | `DataGridColumnEventArgs` | No | Raised when column reordering ends, to allow subscribers to clean up. |
| `ColumnReordering` | `DataGridColumnReorderingEventArgs` | Yes | Raised when starting a column reordering action. Subscribers to this event can set tooltip and caret UIElements, constrain tooltip position, indicate that a preview should be shown, or cancel reordering. |
| `CopyingRowClipboardContent` | `DataGridRowClipboardEventArgs` | No | This event is raised by OnCopyingRowClipboardContent method after the default row content is prepared. Event listeners can modify or add to the row clipboard content. |
| `CurrentCellChanged` | `EventArgs` | No | Occurs when a different cell becomes the current cell. |
| `EditCommitFailed` | `DataGridEditCommitFailedEventArgs` | No | Occurs when an inline edit has left edit mode but the data source rejected or could not receive it. |
| `Filtering` | `DataGridColumnEventArgs` | No | Occurs when the DataGridColumn filtering request is triggered. |
| `HorizontalScroll` | `ScrollEventArgs` | No | Raised after the grid has processed a scroll of its horizontal scroll bar. The sender is the scroll bar. |
| `LoadingRow` | `DataGridRowEventArgs` | No | Occurs after a DataGridRow is instantiated, so that you can customize it before it is used. |
| `LoadingRowDetails` | `DataGridRowDetailsEventArgs` | No | Occurs when a new row details template is applied to a row, so that you can customize the details section before it is used. |
| `LoadingRowGroup` | `DataGridRowGroupHeaderEventArgs` | No | Occurs before a DataGridRowGroupHeader header is used. |
| `PageChanged` | `PageChangedEventArgs` | No | Raised when a page index change completed |
| `PageChanging` | `PageChangingEventArgs` | Yes | Raised when a page index change is requested |
| `PreparingCellForEdit` | `DataGridPreparingCellForEditEventArgs` | No | Occurs when a cell in a DataGridTemplateColumn enters editing mode. |
| `QueryChanged` | `DataGridQueryChangedEventArgs` | No | Raised after Query changed and the change was projected onto the columns, before the rows are reloaded. Also raised with the reason LoadRollback when a failed load restores the previous query. A handler that assigns Query again replaces the pending reload with its own. |
| `RowDetailsVisibilityChanged` | `DataGridRowDetailsEventArgs` | No | Occurs when the RowDetailsVisibilityMode property value changes. |
| `RowEditEnded` | `DataGridRowEditEndedEventArgs` | No | Occurs when the row has been successfully committed or canceled. |
| `RowEditEnding` | `DataGridRowEditEndingEventArgs` | Yes | Occurs immediately before the row has been successfully committed or canceled. |
| `RowReordered` | `DataGridRowEventArgs` | No | Raised when row reordering ends, to allow subscribers to clean up. |
| `RowReordering` | `DataGridRowReorderingEventArgs` | Yes | Raised when starting a row reordering action. Subscribers to this event can set tooltip and caret UIElements, constrain tooltip position, indicate that a preview should be shown, or cancel reordering. |
| `SelectionChanged` | `DataGridSelectionChangedEventArgs` | No | Occurs when the immutable declarative selection expression changes. |
| `Sorting` | `DataGridColumnEventArgs` | No | Occurs when the DataGridColumn sorting request is triggered. |
| `UnloadingRow` | `DataGridRowEventArgs` | No | Occurs when a DataGridRow object becomes available for reuse. |
| `UnloadingRowDetails` | `DataGridRowDetailsEventArgs` | No | Occurs when a row details element becomes available for reuse. |
| `UnloadingRowGroup` | `DataGridRowGroupHeaderEventArgs` | No | Occurs when the DataGridRowGroupHeader is available for reuse. |
| `VerticalScroll` | `ScrollEventArgs` | No | Raised after the grid has processed a scroll of its vertical scroll bar. The sender is the scroll bar. |

### Methods

| Signature | Summary |
| --- | --- |
| `ValueTask<bool> AddRowAsync(ImmutableDictionary<DataGridFieldId, DataGridScalar> values, CancellationToken cancellationToken = default(CancellationToken))` | Adds a row with the given values through the source and refreshes the grid. |
| `bool BeginEdit(RoutedEventArgs editingEventArgs)` | Enters editing mode for the current cell and current row (if they're not already in editing mode). |
| `bool CancelEdit(DataGridEditingUnit editingUnit = Row)` | Cancels editing mode for the specified DataGridEditingUnit and restores its original value. |
| `void ClearFilter(int columnIndex)` | Removes the filter of the column at columnIndex and leaves the filters of the other columns in place. |
| `void ClearFilters()` | Removes every filter from the query after the current row edit is committed. |
| `void ClearSort()` | Removes every sort level from the query after the current row edit is committed. |
| `void ClearSort(int columnIndex)` | Removes the sort level of the column at columnIndex and leaves the other sort levels in place. |
| `void ClearSorts()` | Removes all sorts from the current query and reports the change as a sort gesture. The side effects are those of SetSort. |
| `void CollapseGroup(DataGridGroupKey key)` | Collapses the group with the given key. An open edit is committed first, and the change is dropped when that commit fails. |
| `bool CommitEdit()` | Commits editing mode and pushes changes to the backend. |
| `bool CommitEdit(DataGridEditingUnit editingUnit, bool exitEditingMode)` | Commits editing mode for the specified DataGridEditingUnit and pushes changes to the backend. |
| `ValueTask<bool> DeleteRowAsync(DataGridRowKey rowKey, CancellationToken cancellationToken = default(CancellationToken))` | Deletes a row through the source and refreshes the grid. |
| `ValueTask<bool> EditRowAsync(DataGridRowKey rowKey, ImmutableDictionary<DataGridFieldId, DataGridScalar> values, CancellationToken cancellationToken = default(CancellationToken))` | Commits new values for one row through the source, then repopulates the cells of that row. |
| `ValueTask<bool> ExecuteBulkSelectionAsync(string operation, CancellationToken cancellationToken = default(CancellationToken))` | Runs a bulk operation on the rows that are currently selected. |
| `void ExpandGroup(DataGridGroupKey key)` | Expands the group with the given key. An open edit is committed first, and the change is dropped when that commit fails. |
| `void Filter(int columnIndex, List<object> filterValues)` | Filters by the field of the column at columnIndex using filterValues with the field's first filter operator. An empty list removes the filter of the column. |
| `ValueTask<bool> MoveRowAsync(DataGridRowKey rowKey, DataGridRowKey? beforeKey, DataGridRowKey? afterKey, CancellationToken cancellationToken = default(CancellationToken))` | Moves a row to a new position in the source and refreshes the grid with the viewport position kept. |
| `void Reload()` | Loads the rows of the current query again from the source, anchored to the first fully displayed row so that the view stays where it is. Does nothing while range presentation is not attached or no source is set. |
| `void ScrollIntoView(object? item, DataGridColumn? column)` | Scrolls the specified item or RowGroupHeader and/or column into view. If item is not null: scrolls the row representing the item into view; If column is not null: scrolls the column into view; If both item and column are null, the method returns without scrolling. |
| `ValueTask<bool> ScrollIntoViewAsync(DataGridRowKey rowKey, DataGridColumn? column = null, CancellationToken cancellationToken = default(CancellationToken))` | Scrolls the row with the given key, and with it the cell of the given column, into view under range presentation. A row inside the committed range is brought into view before the method returns; any other row is looked up in the source first, and the returned task completes when that lookup has finished. |
| `void SelectAll()` | Selects all rows of the committed data by adding an all-matching scope to Selection; keys that are already selected stay selected. Does nothing unless SelectionMode is Extended, TotalItemCount is greater than zero and a committed snapshot exists. |
| `void SetSort(DataGridFieldId field, DataGridSortDirection? direction, DataGridSortUpdateMode mode = Replace)` | Sets the sort of one field in the current query, or removes it, and reports the change as a sort gesture. Nothing happens when the resulting query equals the current one. Otherwise an open edit is committed first and the change is dropped when that commit fails, then the new query is loaded from the first page. |
| `void Sort(int columnIndex, ListSortDirection? direction = null)` | Sorts by the column at columnIndex: in direction when one is given, otherwise with the gesture of a plain click on the column header. A given direction replaces the current sort levels. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### PaginationAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | The pager sits at the left edge of the width its parent provides. This is the default of Align. |
| `Center` | 1 | The pager is centered in the width its parent provides. |
| `End` | 2 | The pager sits at the right edge of the width its parent provides. |

### DataGridClipboardCopyMode

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Disable the DataGrid's ability to copy selected items as text. |
| `ExcludeHeader` | 1 | Enable the DataGrid's ability to copy selected items as text, but do not include the column header content as the first line in the text that gets copied to the Clipboard. |
| `IncludeHeader` | 2 | Enable the DataGrid's ability to copy selected items as text, and include the column header content as the first line in the text that gets copied to the Clipboard. |

### DataGridEditingUnit

| Member | Value | Summary |
| --- | --- | --- |
| `Cell` | 0 | The edit of the current cell. |
| `Row` | 1 | The edits of the whole row that is being edited. |

### DataGridGridLinesVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Shows no grid lines between cells. |
| `Horizontal` | 1 | Shows the horizontal grid lines between the rows. |
| `Vertical` | 2 | Shows the vertical grid lines between the columns. |
| `All` | 3 | Shows the horizontal and the vertical grid lines. |

### DataGridHeadersVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `All` | 3 | Show Row, Column, and Corner Headers |
| `Column` | 1 | Show only Column Headers with top-right corner Header |
| `Row` | 2 | Show only Row Headers with bottom-left corner |
| `None` | 0 | Don’t show any Headers |

### DataGridLoadState

| Member | Value | Summary |
| --- | --- | --- |
| `Idle` | 0 | No load is in progress. This is the state before the first load. |
| `Loading` | 1 | A load is in progress and no data of an earlier load is shown; the loading indicator is shown instead. |
| `Refreshing` | 2 | A load is in progress while the data of an earlier load is still shown. |
| `Ready` | 3 | The latest load succeeded. |
| `Error` | 4 | The latest load failed. |

### DataGridPaginationVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Shows no pager. |
| `Top` | 1 | Shows the pager at the top edge of the grid. |
| `Bottom` | 2 | Shows the pager at the bottom edge of the grid; this is the default. |
| `All` | 3 | Shows a pager at the top and at the bottom edge of the grid. |

### DataGridRowDetailsVisibilityMode

| Member | Value | Summary |
| --- | --- | --- |
| `Collapsed` | 2 | The grid does not decide whether the row details are visible; the application does, so they stay hidden until it shows them. DataGridDetailExpanderColumn can be used only in this mode. |
| `Visible` | 1 | The details of every row are shown. |
| `VisibleWhenSelected` | 0 | The details of a row are shown only while the row is selected. |

### DataGridSelectTriggerType

| Member | Value | Summary |
| --- | --- | --- |
| `Cell` | 0 | A click on a cell of the row changes the selection. |
| `SelectIndicator` | 1 | Only a click on the select indicator changes the selection; this is the default. |
| `Row` | 2 | A click anywhere on the row changes the selection. |

### DataGridSelectionMode

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No row can be selected. |
| `Extended` | 1 | Several rows can be selected at the same time, for example a range with Shift or single rows with Ctrl. |
| `Single` | 2 | Only one row can be selected at a time. |

### DataGridSortDirection

| Member | Value | Summary |
| --- | --- | --- |
| `Ascending` | 0 | Orders the values from the smaller one to the larger one. |
| `Descending` | 1 | Orders the values from the larger one to the smaller one. |

### DataGridSortUpdateMode

| Member | Value | Summary |
| --- | --- | --- |
| `Replace` | 0 | Discards the other sorts: the field becomes the only sort of the query. |
| `AppendOrReplace` | 1 | Keeps the other sorts. The sort of the field is replaced when the field is already sorted, and appended otherwise. |

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

### HorizontalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the width of the parent control. |
| `Left` | 1 | The control aligns itself to the left of the parent control. |
| `Center` | 2 | The control centers itself in the parent control. |
| `Right` | 3 | The control aligns itself to the right of the parent control. |

### VerticalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the height of the parent control. |
| `Top` | 1 | The control aligns itself to the top of the parent control. |
| `Center` | 2 | The control centers itself within the parent control. |
| `Bottom` | 3 | The control aligns itself to the bottom of the parent control. |

### BackdropEffectBoundsSource

| Member | Value | Summary |
| --- | --- | --- |
| `Layout` | 0 | The layout bounds of the visual. |
| `Subtree` | 1 | The bounds of the visual's subtree. |

### BackgroundSizing

| Member | Value | Summary |
| --- | --- | --- |
| `InnerBorderEdge` | 0 | The background is drawn up to the inside edge of the border. |
| `OuterBorderEdge` | 1 | The background is drawn completely to the outside edge of the border. |
| `CenterBorder` | 2 | The background is drawn to the midpoint (center) of the border. |

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

### FontStretch

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 5 |  |
| `UltraCondensed` | 1 |  |
| `ExtraCondensed` | 2 |  |
| `Condensed` | 3 |  |
| `SemiCondensed` | 4 |  |
| `SemiExpanded` | 6 |  |
| `Expanded` | 7 |  |
| `ExtraExpanded` | 8 |  |
| `UltraExpanded` | 9 |  |

### FontStyle

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 0 | A normal font. |
| `Italic` | 1 | An italic font. |
| `Oblique` | 2 | An oblique font. |

### FontWeight

| Member | Value | Summary |
| --- | --- | --- |
| `Thin` | 100 | Specifies a "thin" font weight. |
| `ExtraLight` | 200 | Specifies an "extra light" font weight. |
| `UltraLight` | 200 | Specifies an "ultra light" font weight. |
| `Light` | 300 | Specifies a "light" font weight. |
| `SemiLight` | 350 | Specifies a "semi light" font weight. |
| `Normal` | 400 | Specifies a "normal" font weight. |
| `Regular` | 400 | Specifies a "regular" font weight. |
| `Medium` | 500 | Specifies a "medium" font weight. |
| `DemiBold` | 600 | Specifies a "demi-bold" font weight. |
| `SemiBold` | 600 | Specifies a "semi-bold" font weight. |
| `Bold` | 700 | Specifies a "bold" font weight. |
| `ExtraBold` | 800 | Specifies an "extra bold" font weight. |
| `UltraBold` | 800 | Specifies an "ultra bold" font weight. |
| `Black` | 900 | Specifies a "black" font weight. |
| `Heavy` | 900 | Specifies a "heavy" font weight. |
| `Solid` | 900 | Specifies a "solid" font weight. |
| `ExtraBlack` | 950 | Specifies an "extra black" font weight. |
| `UltraBlack` | 950 | Specifies an "ultra black" font weight. |

### ScrollBarVisibility

| Member | Value | Summary |
| --- | --- | --- |
| `Disabled` | 0 | No scrollbars and no scrolling in this dimension. |
| `Auto` | 1 | The scrollbar should be visible only if there is more content than fits in the viewport. |
| `Hidden` | 2 | The scrollbar should never be visible. No space should ever be reserved for the scrollbar. |
| `Visible` | 3 | The scrollbar should always be visible. Space should always be reserved for the scrollbar. |

### PaginationAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Start` | 0 | The pager sits at the left edge of the width its parent provides. This is the default of Align. |
| `Center` | 1 | The pager is centered in the width its parent provides. |
| `End` | 2 | The pager sits at the right edge of the width its parent provides. |

### ListSortDirection

| Member | Value | Summary |
| --- | --- | --- |
| `Ascending` | 0 | Sorts in ascending order. |
| `Descending` | 1 | Sorts in descending order. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty-columns` Set on the grid while it has no visible column.
- `:empty-rows` Set on the grid while it has no entries.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:invalid` The :invalid pseudo-class, set by DataGrid rows, cells and row headers while their IsValid is false.
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body.cell` | semantic-body-cell | T:AtomUI.Theme.Styling.DataGridBodyCellStyle | T:AtomUI.Desktop.Controls.DataGridCell | multiple |  |  | ✓ |  | `6.2.0` |
| `body.row` | semantic-body-row | T:AtomUI.Theme.Styling.DataGridBodyRowStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `body.wrapper` | semantic-body-wrapper | T:AtomUI.Theme.Styling.DataGridBodyWrapperStyle | T:AtomUI.Desktop.Controls.DataGridRowsPresenter |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DataGridContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  |  |  |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DataGridFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header.cell` | semantic-header-cell | T:AtomUI.Theme.Styling.DataGridHeaderCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `header.wrapper` | semantic-header-wrapper | T:AtomUI.Theme.Styling.DataGridHeaderWrapperStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `pagination.item` | semantic-item | T:AtomUI.Theme.Styling.DataGridPaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `pagination.root` | semantic-pagination-root | T:AtomUI.Theme.Styling.DataGridPaginationRootStyle | T:AtomUI.Desktop.Controls.Pagination@6.3.3 | multiple |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.DataGridSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DataGridTitleStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
