# Calendar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CalendarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.CalendarContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CalendarHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `item` | semantic-cell | T:AtomUI.Theme.Styling.CalendarItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-cell-content | T:AtomUI.Theme.Styling.CalendarItemContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.Calendar`

- `T:Avalonia.Controls.Border@12.2.1` `PART_Root` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.ContentControl@12.2.1` `PART_HeaderPresenter` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarHeader` `PART_DefaultHeader` (internal-observable)
        - `T:Avalonia.Controls.ContentControl@12.2.1` `PART_CustomHeader` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_BodyPresenter` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Grid@12.2.1`
        - `T:AtomUI.Desktop.Controls.DateViewer` `PART_DateViewer` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` `PART_RangeBarPanel` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_DateViewer` | `T:AtomUI.Desktop.Controls.DateViewer` | internal-observable |
| `PART_RangeBarPanel` | `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` | internal-observable |
