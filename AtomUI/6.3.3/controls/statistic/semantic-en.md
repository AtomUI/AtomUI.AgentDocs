# Statistic Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.StatisticContentStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.StatisticHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.StatisticPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.StatisticSuffixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.StatisticTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `value` | semantic-value | T:AtomUI.Theme.Styling.StatisticValueStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Statistic}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `HeaderLayout` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Skeleton`
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ContentLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValuePrefixAddOn` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValueSuffixAddOn` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
