# AutoCompleteSearchEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.AutoCompleteSearchEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.AutoCompleteSearchEditContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.AutoCompleteSearchEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:AutoCompleteSearchEdit}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AutoCompleteSearchEditBox` `{x:Static atom:AutoCompleteThemeConstants.TextBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `{x:Static atom:AutoCompleteThemeConstants.PopupPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `{x:Static atom:AutoCompleteThemeConstants.CandidateListPart}` (internal-observable)
