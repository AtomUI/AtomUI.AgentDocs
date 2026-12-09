# Separator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SeparatorContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.SeparatorRailStyle | T:AtomUI.Controls.Commons.SeparatorRail@6.3.3 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Separator}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Commons.SeparatorRail@6.3.3` `PART_RailStart` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TextBlock` `PART_Title` (internal-observable)
  - `T:AtomUI.Controls.Commons.SeparatorRail@6.3.3` `PART_RailEnd` (internal-observable)
