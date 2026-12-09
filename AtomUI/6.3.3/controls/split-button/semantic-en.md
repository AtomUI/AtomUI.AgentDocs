# SplitButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SplitButtonItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.SplitButtonItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.SplitButtonItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.SplitButtonItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.SplitButtonPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ | ✓ |  | `6.2.0` |
| `primary` | semantic-primary | T:AtomUI.Theme.Styling.SplitButtonPrimaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |
| `secondary` | semantic-secondary | T:AtomUI.Theme.Styling.SplitButtonSecondaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SplitButton}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Border@12.2.1` `PART_SeparatorBackground` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_MainLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `PART_SecondaryButton` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PART_SeparatorSpace` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
    - `T:AtomUI.Desktop.Controls.Button` `PART_PrimaryButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
