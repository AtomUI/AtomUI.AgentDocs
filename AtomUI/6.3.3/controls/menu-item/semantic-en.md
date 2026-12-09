# MenuItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.MenuItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:Avalonia.Controls.Panel@12.2.1` `ToggleItemsLayout` (internal-observable)
        - `T:AtomUI.Desktop.Controls.CheckBox` `PART_ToggleCheckbox` (internal-observable)
        - `T:AtomUI.Desktop.Controls.RadioButton` `PART_ToggleRadio` (internal-observable)
      - `T:AtomUI.Controls.IconPresenter@6.3.3` `ItemIconPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ItemTextPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.TextBlock` `InputGestureText` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.RightOutlined@6.3.3` `MenuIndicatorIcon` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.MenuPopupScrollHost`
        - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Popup` | `T:Avalonia.Controls.Primitives.Popup@12.2.1` | internal-observable |
