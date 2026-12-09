# Tag Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `close` | semantic-close | T:AtomUI.Theme.Styling.TagCloseStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TagContentStyle | T:AtomUI.Desktop.Controls.TextBlock | single |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.TagIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | single |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.Tag`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseButton` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock` `TagTextLabel` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CloseButton` | `T:AtomUI.Controls.Commons.AbstractIconButton@6.3.3` | internal-observable |
| `PART_CloseButtonHost` | `T:Avalonia.Controls.Decorator@12.2.1` | internal-observable |
