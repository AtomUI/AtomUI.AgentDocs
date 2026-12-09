# SkeletonNode Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonNodeContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SkeletonNode}`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_ContentLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
