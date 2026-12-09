# Alert Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.AlertActionsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.AlertCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.AlertDescriptionStyle | T:Avalonia.Controls.Label@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.AlertIconStyle | T:AtomUI.Controls.Icon@6.3.3 | multiple |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.AlertSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.AlertTitleStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Alert}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.DockPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Icons.AntDesign.CheckCircleFilled@6.3.3` `SuccessIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.InfoCircleFilled@6.3.3` `InfoIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.ExclamationCircleFilled@6.3.3` `WarningIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.CloseCircleFilled@6.3.3` `ErrorIcon` (internal-observable)
    - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseBtn` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraActionPresenter` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:Avalonia.Controls.Label@12.2.1` `MessageLabel` (internal-observable)
      - `T:AtomUI.Desktop.Controls.MarqueeLabel` `MarqueeLabel` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `DescriptionLabel` (internal-observable)
