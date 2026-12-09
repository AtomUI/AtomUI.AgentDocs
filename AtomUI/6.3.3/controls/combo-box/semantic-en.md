# ComboBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.ComboBoxClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.14` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ComboBoxContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `frame` | semantic-frame | T:AtomUI.Theme.Styling.ComboBoxFrameStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ComboBoxIndicatorStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.ComboBoxInputStyle | T:Avalonia.Controls.TextBox@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.ComboBoxPlaceholderStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.empty` | semantic-popup-empty | T:AtomUI.Theme.Styling.ComboBoxPopupEmptyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.ComboBoxPopupListStyle | T:Avalonia.Controls.ScrollViewer@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.ComboBoxPopupListItemStyle | T:AtomUI.Desktop.Controls.ComboBoxItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ComboBoxPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.ComboBoxPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.ComboBoxSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ComboBox}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `PlaceholderText` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SelectedContentPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.ComboBoxTextBox` `PART_EditableTextBox` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.ScrollViewer`
          - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
        - `T:Avalonia.Controls.Border@12.2.1` `PART_EmptyIndicator` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1`
            - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
            - `T:AtomUI.Desktop.Controls.Empty`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_EditableTextBox` | `T:Avalonia.Controls.TextBox@12.2.1` | internal-observable |
| `PART_Popup` | `T:Avalonia.Controls.Primitives.Popup@12.2.1` | internal-observable |
