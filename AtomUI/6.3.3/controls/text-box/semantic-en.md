# TextBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.TextBox`

- `T:AtomUI.Desktop.Controls.InputControlFrame` `PART_InputControlFrame` (internal-observable)
  - `T:AtomUI.Controls.Primitives.AdaptiveSpacingDockPanel@6.3.3` `ContentLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `InnerLeftContentPresenter` (internal-observable)
    - `T:AtomUI.Controls.InputAccessoryPanel@6.3.3`
      - `T:AtomUI.Desktop.Controls.RevealButton` `PART_RevealButton` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `FormFeedBack` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `InnerRightContentPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollViewer` `ScrollViewer` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
        - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |
