# WindowMessageManager Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `listContent` | semantic-list-content | T:AtomUI.Theme.Styling.WindowMessageManagerListContentStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:WindowMessageManager}`

- `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` `PART_SurfaceHost` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_StackHost` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1` `PART_SecondBackplate` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `PART_FirstBackplate` (internal-observable)
    - `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` `PART_Items` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Items` | `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` | internal-observable |
