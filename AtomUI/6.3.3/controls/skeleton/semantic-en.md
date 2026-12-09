# Skeleton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `avatar` | semantic-avatar | T:AtomUI.Theme.Styling.SkeletonAvatarStyle | T:AtomUI.Desktop.Controls.SkeletonAvatar |  |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.SkeletonHeaderStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `paragraph` | semantic-paragraph | T:AtomUI.Theme.Styling.SkeletonParagraphStyle | T:AtomUI.Desktop.Controls.SkeletonParagraph |  |  |  | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.SkeletonSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.SkeletonTitleStyle | T:AtomUI.Desktop.Controls.SkeletonTitle |  |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Skeleton}`

- `T:Avalonia.Controls.Border@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_PlaceholderHost` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
