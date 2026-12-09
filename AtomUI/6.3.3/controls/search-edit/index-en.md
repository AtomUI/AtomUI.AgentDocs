# SearchEdit

> A LineEdit with a search button attached to the end of the input. Clicking the button raises SearchRequested; pressing Enter raises it as well while IsSearchOnEnterEnabled is true.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `IsOperating` | `bool` |  | Set to true while a search runs: the search button then shows its loading state and SearchRequested is not raised. The default is false. |  |
| `IsSearchOnEnterEnabled` | `bool` | true | true raises SearchRequested when the user presses Enter in the input and the key press is not handled earlier; false leaves the search button as the only trigger. The default is true. |  |
| `SearchButtonStyle` | `SearchButtonType` |  | The look of the search button at the end of the input: Default or Primary. The value is passed to the inner search box. The default is Default. |  |
| `SearchButtonText` | `string` |  | The caption of the search button, shown next to its search icon. The value is passed to the inner search box, which shows it as the content of the button. When it is null, the button shows only the icon. |  |
| `SearchButtonTheme` | `ControlTheme?` |  | The theme of the search button at the end of the input. The value is passed to the inner search box. When the property is not set, the control theme supplies its own search button theme. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `SearchRequested` | `SearchRequestedEventArgs` | No | Raised when the user clicks the search button, or presses Enter in the input while IsSearchOnEnterEnabled is true and the key press is neither handled nor suppressed. The event bubbles up the element tree. It is not raised while IsOperating is true. |

### Inherited members

- Inherited from `AbstractTextInput 6.3.3`: `IsClearButtonOnlyWhenFocused`, `IsComposing`, `IsPlaceholderTextVisible`, `TextLengthMode`, `Cleared`, `EnterPressed`
- Inherited from `AbstractTextInput`: `ClearIcon`, `IsAllowClear`, `IsCustomFontSize`, `IsEnableRevealButton`, `IsMotionEnabled`, `IsShowCount`, `SizeType`, `Status`, `StyleVariant`
- Inherited from [LineEdit](../line-edit/index-en.md): `InnerLeftContentTemplate`, `InnerRightContentTemplate`, `LeftAddOn`, `LeftAddOnTemplate`, `RightAddOn`, `RightAddOnTemplate`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `TextBox 12.2.1`: `AcceptsReturn`, `AcceptsTab`, `CanCopy`, `CanCut`, `CanPaste`, `CanRedo`, `CanUndo`, `CaretBlinkInterval`, `CaretBrush`, `CaretIndex`, `ClearSelectionOnLostFocus`, `HorizontalContentAlignment`, `InnerLeftContent`, `InnerRightContent`, `IsInactiveSelectionHighlightEnabled`, `IsReadOnly`, `IsUndoEnabled`, `LineHeight`, `MaxLength`, `MaxLines`, `MinLines`, `NewLine`, `PasswordChar`, `PlaceholderForeground`, `PlaceholderText`, `RevealPassword`, `SelectionBrush`, `SelectionEnd`, `SelectionForegroundBrush`, `SelectionStart`, `Text`, `TextAlignment`, `TextWrapping`, `UndoLimit`, `UseFloatingPlaceholder`, `UseFloatingWatermark`, `VerticalContentAlignment`, `Watermark`, `WatermarkForeground`, `CopyingToClipboard`, `CuttingToClipboard`, `PastingFromClipboard`, `TextChanged`, `TextChanging`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### SearchButtonType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The search button has the look of a default button. |
| `Primary` | 1 | The search button has the look of a primary button. |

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

### TextAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | The text is left-aligned. |
| `Center` | 1 | The text is centered. |
| `Right` | 2 | The text is right-aligned. |
| `Start` | 3 | The beginning of the text is aligned to the edge of the available space. |
| `End` | 4 | The end of the text is aligned to the edge of the available space. |
| `DetectFromContent` | 5 | Text alignment is inferred from the text content. |
| `Justify` | 6 | Text is justified within the available space. |

### TextWrapping

| Member | Value | Summary |
| --- | --- | --- |
| `NoWrap` | 0 | Text should not wrap. |
| `Wrap` | 1 | Text can wrap. |
| `WrapWithOverflow` | 2 | Line-breaking occurs if the line overflows the available block width. However, a line may overflow the block width if the line breaking algorithm cannot determine a break opportunity, as in the case of a very long word. |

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

### TextLengthMode

| Member | Value | Summary |
| --- | --- | --- |
| `Utf16` | 0 | The length is counted in UTF-16 code units, the unit of the Avalonia text box. |
| `TextElement` | 1 | The length is counted in text elements, so a combining sequence or an emoji counts as one. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:touch-mode` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `button` | semantic-button | T:AtomUI.Theme.Styling.SearchEditButtonStyle | T:AtomUI.Desktop.Controls.Button |  |  |  | ✓ |  | `6.2.0` |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.SearchEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.SearchEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.SearchEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.SearchEditSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
