# ColorPicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ColorPickerBodyStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ColorPickerContentStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.ColorPickerDescriptionStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ColorPickerPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ColorPicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_TriggerContent` (internal-observable)
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ColorIndicator` (internal-observable)
      - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_ColorText` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup@6.3.3` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPopupRootFrame`
      - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox@6.3.3`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
