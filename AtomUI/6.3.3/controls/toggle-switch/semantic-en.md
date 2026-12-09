# ToggleSwitch Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ToggleSwitchContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ToggleSwitchIndicatorStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ToggleSwitch}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.SwitchTrack@6.3.3` `PART_Track` (internal-observable)
  - `T:AtomUI.Controls.ToggleSwitchContentPanel@6.3.3` `PART_MainContainer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_OnContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_OffContentPresenter` (internal-observable)
  - `T:AtomUI.Controls.SwitchKnob@6.3.3` `PART_SwitchKnob` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SwitchKnob` | `T:AtomUI.Controls.SwitchKnob@6.3.3` | internal-observable |
| `PART_Track` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
