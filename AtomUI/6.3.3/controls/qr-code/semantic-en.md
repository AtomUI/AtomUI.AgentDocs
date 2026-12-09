# QRCode Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.QRCodeCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:QRCode}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `ContentFrame` (internal-observable)
      - `T:Avalonia.Controls.Viewbox@12.2.1` `QRCodeSurfaceScaler` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1`
          - `T:Avalonia.Controls.Image@12.2.1`
          - `T:Avalonia.Controls.Border@12.2.1` `ImageFrame` (internal-observable)
            - `T:Avalonia.Controls.Image@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `Cover` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `LoadingLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Spin`
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `ExpiredLayout` (internal-observable)
          - `T:Avalonia.Controls.StackPanel@12.2.1`
            - `T:AtomUI.Desktop.Controls.TextBlock`
            - `T:AtomUI.Desktop.Controls.Button` `PART_RefreshButton` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `ScannedLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TextBlock`
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_RefreshButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |
