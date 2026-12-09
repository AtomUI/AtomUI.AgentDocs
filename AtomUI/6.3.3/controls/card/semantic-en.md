# Card Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.CardActionsStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CardBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.CardCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.CardExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CardHeaderStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CardTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Card}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `HeaderFrame` (internal-observable)
      - `T:Avalonia.Controls.DockPanel@12.2.1`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderExtra` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TitlePresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CardActionPanel` `PART_ActionPanel` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `CoverFrame` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CoverContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `CardContent` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1` `PART_LoadingHost` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
