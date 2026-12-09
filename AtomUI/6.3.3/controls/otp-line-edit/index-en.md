# OtpLineEdit

> One-time password input for the desktop. It presents the code one character per cell, with an optional separator between the cells and an optional clear button beside them; AbstractOtpInput owns the text and the editing.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CellBorderBrush` | `IBrush?` |  | Border of every character cell. The cell theme applies it over the border brush of every state, and it wins over the BorderBrush of the control. When both are null, the default, the theme paints the border of each cell by its state. |  |
| `CellWidth` | `double?` |  | Width of every character cell, in device-independent pixels. null, the default, takes the width of the SizeType: the CellWidthLG token for Large, CellWidthSM for Small and the CellWidth token for Middle and Custom. |  |
| `ClearIcon` | `PathIcon?` |  | Icon of the clear button. When it is still null when the control is initialized, a CloseCircleFilled icon is set as the value instead. |  |
| `Formatter` | `Func<string, string>?` |  | Function that transforms text before it is stored in Text, when Text is assigned and when the user types or pastes. Its result is still filtered by InputMode and cut to Length. null, the default, stores text unchanged. |  |
| `InputMode` | `OtpLineEditInputMode` |  | Character set that Text is restricted to. Changing it normalizes the current text, so characters that are no longer allowed are removed. |  |
| `IsAllowClear` | `bool` |  | true shows a clear button beside the cells while Text is not null or empty. The button stays hidden while IsReadOnly is true. Clicking it calls Clear. |  |
| `IsMasked` | `bool` |  | true to show MaskChar in every filled cell instead of the character. |  |
| `IsMotionEnabled` | `bool` |  | Whether the cells and the clear button play their motion. The theme sets it from the EnableMotion token; false turns the motion off. |  |
| `IsReadOnly` | `bool` |  | true stops keyboard editing: typing, Backspace and Delete are ignored, and the clear button is not shown, while Text can still be assigned. |  |
| `Length` | `int` |  | Number of character cells. An assigned value below 1 becomes 1, where the base class would use 6. Text longer than the new value is cut, and shortening the value to the length of the text raises Completed. |  |
| `MaskChar` | `char` |  | Character shown in filled cells while IsMasked is true. The default is a bullet (U+2022). |  |
| `PlaceholderText` | `string?` |  | Hint shown in the cells that hold no character. A string with exactly Length characters puts one character in each cell; any other non-empty string is shown in every empty cell. null or an empty string shows no hint. |  |
| `Separator` | `object?` |  | Content shown between two adjacent cells, or null, the default, to show no separator. It is shown after every cell except the last. Without a separator the theme joins the cells without a gap when the JoinCells token is on; with one the cells are spaced by the CellGap token. With a SeparatorTemplate the content is wrapped in a separator context for the template. |  |
| `SeparatorTemplate` | `IDataTemplate?` |  | Template that presents the Separator content of every separator, or null, the default, to present the content itself. Its data context is an OtpLineEditSeparatorContext that holds the content and the zero-based indexes of the cells before and after the separator. |  |
| `SizeType` | `CustomizableSizeType` |  | Size of the character cells. Every cell takes its width, height and font size from it. With Custom the cells keep the size of Middle unless CellWidth is set. |  |
| `Status` | `InputControlStatus` |  | Validation state painted on the cells: Warning or Error colors them accordingly, and Default leaves them neutral. Data validation errors and an error reported by the form take precedence and force the error state; a warning reported by the form forces the warning state. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Frame style of the character cells: outlined, filled, borderless or underlined. Every cell follows it. |  |
| `Text` | `string?` |  | The code as a single string, one character per cell. An assigned value passes through Formatter, loses the characters that InputMode does not allow and is cut to Length characters. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Completed` | `OtpLineEditCompletedEventArgs` | No | Raised after Text reaches Length characters while it was not complete before. It is not raised again until the text is shorter once more. For the same change it is raised before the TextChanged event. |

### Methods

| Signature | Summary |
| --- | --- |
| `void Clear()` | Sets Text to null, which empties every cell and hides the clear button. |

### Inherited members

- Inherited from `AbstractOtpInput 6.3.3`: `TextChanged`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### CustomizableSizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset. |
| `Small` | 2 | The small preset. |
| `Custom` | 3 | No preset. The control uses the sizes the application sets on it. A size that the application does not set falls back to the middle preset or stays unchanged, depending on the control. |

### HorizontalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the width of the parent control. |
| `Left` | 1 | The control aligns itself to the left of the parent control. |
| `Center` | 2 | The control centers itself in the parent control. |
| `Right` | 3 | The control aligns itself to the right of the parent control. |

### VerticalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the height of the parent control. |
| `Top` | 1 | The control aligns itself to the top of the parent control. |
| `Center` | 2 | The control centers itself within the parent control. |
| `Bottom` | 3 | The control aligns itself to the bottom of the parent control. |

### BackdropEffectBoundsSource

| Member | Value | Summary |
| --- | --- | --- |
| `Layout` | 0 | The layout bounds of the visual. |
| `Subtree` | 1 | The bounds of the visual's subtree. |

### BackgroundSizing

| Member | Value | Summary |
| --- | --- | --- |
| `InnerBorderEdge` | 0 | The background is drawn up to the inside edge of the border. |
| `OuterBorderEdge` | 1 | The background is drawn completely to the outside edge of the border. |
| `CenterBorder` | 2 | The background is drawn to the midpoint (center) of the border. |

### FlowDirection

| Member | Value | Summary |
| --- | --- | --- |
| `LeftToRight` | 0 |  |
| `RightToLeft` | 1 |  |

### FontStretch

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 5 |  |
| `UltraCondensed` | 1 |  |
| `ExtraCondensed` | 2 |  |
| `Condensed` | 3 |  |
| `SemiCondensed` | 4 |  |
| `SemiExpanded` | 6 |  |
| `Expanded` | 7 |  |
| `ExtraExpanded` | 8 |  |
| `UltraExpanded` | 9 |  |

### FontStyle

| Member | Value | Summary |
| --- | --- | --- |
| `Normal` | 0 | A normal font. |
| `Italic` | 1 | An italic font. |
| `Oblique` | 2 | An oblique font. |

### FontWeight

| Member | Value | Summary |
| --- | --- | --- |
| `Thin` | 100 | Specifies a "thin" font weight. |
| `ExtraLight` | 200 | Specifies an "extra light" font weight. |
| `UltraLight` | 200 | Specifies an "ultra light" font weight. |
| `Light` | 300 | Specifies a "light" font weight. |
| `SemiLight` | 350 | Specifies a "semi light" font weight. |
| `Normal` | 400 | Specifies a "normal" font weight. |
| `Regular` | 400 | Specifies a "regular" font weight. |
| `Medium` | 500 | Specifies a "medium" font weight. |
| `DemiBold` | 600 | Specifies a "demi-bold" font weight. |
| `SemiBold` | 600 | Specifies a "semi-bold" font weight. |
| `Bold` | 700 | Specifies a "bold" font weight. |
| `ExtraBold` | 800 | Specifies an "extra bold" font weight. |
| `UltraBold` | 800 | Specifies an "ultra bold" font weight. |
| `Black` | 900 | Specifies a "black" font weight. |
| `Heavy` | 900 | Specifies a "heavy" font weight. |
| `Solid` | 900 | Specifies a "solid" font weight. |
| `ExtraBlack` | 950 | Specifies an "extra black" font weight. |
| `UltraBlack` | 950 | Specifies an "ultra black" font weight. |

### InputControlStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The frame is painted without a validation state. |
| `Warning` | 1 | The frame is painted in the warning colors. |
| `Error` | 2 | The frame is painted in the error colors. |

### InputControlStyleVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | A border on all four edges. This is the default. |
| `Filled` | 1 | A filled background without a visible border. A transparent border keeps the control as high as Outlined. |
| `Borderless` | 2 | No border is drawn. |
| `Underlined` | 3 | A border on the bottom edge only. |

### OtpLineEditInputMode

| Member | Value | Summary |
| --- | --- | --- |
| `Text` | 0 | Every character is kept. |
| `Numeric` | 1 | Only digits are kept. |
| `AlphaNumeric` | 2 | Only letters and digits are kept. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.OtpLineEditCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `cellList` | semantic-cell-list | T:AtomUI.Theme.Styling.OtpLineEditCellListStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.OtpLineEditSeparatorStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
