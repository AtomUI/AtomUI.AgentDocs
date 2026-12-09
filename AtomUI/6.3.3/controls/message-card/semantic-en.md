# MessageCard Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.MessageCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.MessageCardTitleStyle | T:Avalonia.Controls.SelectableTextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.MessageCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:MessageCard}`

- `T:Avalonia.Controls.Border@12.2.1` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_HeaderContainer` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_IconContent` (internal-observable)
    - `T:Avalonia.Controls.SelectableTextBlock@12.2.1` `PART_Message` (internal-observable)
