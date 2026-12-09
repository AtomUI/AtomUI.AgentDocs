# CardMetaContent Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `avatar` | semantic-avatar | T:AtomUI.Theme.Styling.CardMetaContentAvatarStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.CardMetaContentDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.CardMetaContentSectionStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CardMetaContentTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:CardMetaContent}`

- `T:Avalonia.Controls.DockPanel@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `AvatarContentPresenter` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TitleContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `DescriptionContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
