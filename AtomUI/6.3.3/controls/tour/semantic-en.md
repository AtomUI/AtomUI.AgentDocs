# Tour Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.TourPopupActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.close` | semantic-popup-close | T:AtomUI.Theme.Styling.TourPopupCloseStyle | T:Avalonia.Controls.Button@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cover` | semantic-popup-cover | T:AtomUI.Theme.Styling.TourPopupCoverStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.description` | semantic-popup-description | T:AtomUI.Theme.Styling.TourPopupDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.TourPopupFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-popup-header | T:AtomUI.Theme.Styling.TourPopupHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicator` | semantic-popup-indicator | T:AtomUI.Theme.Styling.TourPopupIndicatorStyle | T:Avalonia.Controls.Shapes.Ellipse@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicators` | semantic-popup-indicators | T:AtomUI.Theme.Styling.TourPopupIndicatorsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.TourPopupMaskStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TourPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `popup.section` | semantic-container | T:AtomUI.Theme.Styling.TourPopupSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.title` | semantic-popup-title | T:AtomUI.Theme.Styling.TourPopupTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Tour}`

- `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:AbstractArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TourStepsView` `StepsView` (internal-observable)
