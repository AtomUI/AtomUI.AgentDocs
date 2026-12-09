# FormItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.FormItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.FormItemExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `help` | semantic-help | T:AtomUI.Theme.Styling.FormItemHelpStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `helpItem` | semantic-help-item | T:AtomUI.Theme.Styling.FormItemHelpItemStyle | T:Avalonia.Controls.TextBlock@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.FormItemLabelStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:FormItem}`

- `T:Avalonia.Controls.DockPanel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `ItemDeleteButtonLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ItemDeleteButton` `ItemDeleteButton` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_BodyLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_LabelLayout` (internal-observable)
      - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_LabelContentLayout` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_Colon` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `OptionalMark` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `RequiredTextMark` (internal-observable)
        - `T:AtomUI.Controls.IconPresenter@6.3.3` `TooltipIconPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CustomRequiredMarkPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CustomOptionalMarkPresenter` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_DefaultRequireMark` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_Label` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ContentLayout` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `ContentFrame` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ExtraInfoLayout` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `HelpText` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraPresenter` (internal-observable)
