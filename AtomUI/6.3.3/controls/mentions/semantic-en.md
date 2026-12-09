# Mentions Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.MentionsClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.MentionsContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-textarea | T:AtomUI.Theme.Styling.MentionsInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.MentionsPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.MentionsPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.MentionsPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.MentionsPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.MentionsPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Mentions}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.MentionTextArea` `PART_TextArea` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.Spin` `LoadingIndicator` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `PART_CandidateList` (internal-observable)
