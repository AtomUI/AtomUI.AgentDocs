# GradientColorPickerView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:GradientColorPickerView}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_LayoutRoot` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPaletteGroup` `PART_PaletteGroup` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Separator` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ClearColor` (internal-observable)
      - `T:AtomUI.Desktop.Controls.GradientColorSlider` `PART_GradientColorSlider` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ColorPickerContainer` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorSpectrum` `ColorSpectrum` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1`
          - `T:AtomUI.Desktop.Controls.ColorBlock` `ColorPreview` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1` `SliderContainer` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumThirdComponentSlider` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumAlphaSlider` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorPickerInput` `PART_ColorInput` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ConfirmationFooter` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_CancelButton` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_ConfirmButton` (internal-observable)
