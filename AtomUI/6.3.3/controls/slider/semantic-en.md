# Slider Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `handle` | semantic-handle | T:AtomUI.Theme.Styling.SliderHandleStyle | T:AtomUI.Desktop.Controls.SliderThumb | multiple |  |  | ✓ |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.SliderRailStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.SliderTrackStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `tracks` | semantic-tracks | T:AtomUI.Theme.Styling.SliderTracksStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Slider}`

- `T:AtomUI.Desktop.Controls.SliderTrack` `PART_Track` (internal-observable)
