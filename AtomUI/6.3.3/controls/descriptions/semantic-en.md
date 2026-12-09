# Descriptions Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DescriptionsContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.DescriptionsExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DescriptionsHeaderStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.DescriptionsLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DescriptionsTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Descriptions}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `RootFrame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `ContentFrame` (internal-observable)
      - `T:Avalonia.Controls.Grid@12.2.1` `PART_GridLayout` (internal-observable)
