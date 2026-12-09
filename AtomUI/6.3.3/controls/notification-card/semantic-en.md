# NotificationCard Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.NotificationCardActionsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.NotificationCardCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.NotificationCardDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.NotificationCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `progress` | semantic-progress | T:AtomUI.Theme.Styling.NotificationCardProgressStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.NotificationCardSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.NotificationCardTitleStyle | T:AtomUI.Desktop.Controls.SelectableTextBlock |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.NotificationCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:NotificationCard}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.FeedbackStackTransitionSnapshotHost` `PART_StackTransitionSnapshotHost` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1` `PART_Layout` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `ContentBox` (internal-observable)
        - `T:Avalonia.Controls.StackPanel@12.2.1`
          - `T:Avalonia.Controls.DockPanel@12.2.1` `Wrapper` (internal-observable)
            - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
            - `T:Avalonia.Controls.StackPanel@12.2.1` `Section` (internal-observable)
              - `T:AtomUI.Desktop.Controls.SelectableTextBlock` `HeaderTitle` (internal-observable)
              - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ActionsContainer` (internal-observable)
      - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
