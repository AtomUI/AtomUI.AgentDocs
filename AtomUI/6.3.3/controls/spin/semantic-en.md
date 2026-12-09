# Spin Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `container` | semantic-container | T:AtomUI.Theme.Styling.SpinContainerStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.SpinDescriptionStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.SpinIndicatorStyle | T:AtomUI.Desktop.Controls.SpinIndicator |  |  |  |  |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.SpinMaskStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.SpinSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Spin}`

- `T:Avalonia.Controls.Panel@12.2.1` `RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `MaskLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `Mask` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `IndicatorLayout` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SpinIndicator` `Indicator` (internal-observable)
      - `T:AtomUI.Desktop.Controls.TextBlock` `Tip` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
