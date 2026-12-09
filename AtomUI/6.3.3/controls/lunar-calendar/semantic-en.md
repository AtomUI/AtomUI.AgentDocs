# LunarCalendar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.LunarCalendarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.LunarCalendarContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.LunarCalendarHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `item` | semantic-cell | T:AtomUI.Theme.Styling.LunarCalendarItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-cell-content | T:AtomUI.Theme.Styling.LunarCalendarItemContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_DateViewer` | `T:AtomUI.Desktop.Controls.DateViewer` | internal-observable |
| `PART_RangeBarPanel` | `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` | internal-observable |
