# FlyoutHost Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.arrow` | semantic-popup-arrow | T:AtomUI.Theme.Styling.FlyoutHostPopupArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.FlyoutHostPopupContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-popup-content | T:AtomUI.Theme.Styling.FlyoutHostPopupContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.FlyoutHostPopupRootStyle | T:AtomUI.Desktop.Controls.FlyoutPresenter |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:FlyoutHost}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
