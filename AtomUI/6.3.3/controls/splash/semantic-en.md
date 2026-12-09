# Splash Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Splash}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `Shadow` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `Card` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:Avalonia.Controls.Image@12.2.1` `BackgroundImage` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `Content` (internal-observable)
        - `T:Avalonia.Controls.Image@12.2.1` `Logo` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `Title` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `Message` (internal-observable)
        - `T:AtomUI.Controls.SplashProgressBar` `Progress` (internal-observable)
      - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_CloseButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CloseButton` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
