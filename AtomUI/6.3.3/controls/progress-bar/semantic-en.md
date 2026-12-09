# ProgressBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ProgressBarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ProgressBarIndicatorStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.ProgressBarRailStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.ProgressBarTrackStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ProgressBar}`

- `T:AtomUI.Controls.Commons.LineProgressPanel@6.3.3` `PART_ProgressBody` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressRail` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressTrack` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressSuccess` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1` `PART_ProgressIndicator` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_LayoutTransformControl` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `PART_PercentageLabel` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ExceptionCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_SuccessCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.Commons.ProgressInfoPresenter@6.3.3` `PART_ProgressInfoContentPresenter` (internal-observable)
