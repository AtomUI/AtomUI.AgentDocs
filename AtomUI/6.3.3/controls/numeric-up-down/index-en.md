# NumericUpDown

> The numeric up-down control: a text box in a frame with an optional clear button, add-on segments outside the frame and content slots inside it, with - and + handles while ShowButtonSpinner is true. Parsing, range checks and validation come from AbstractNumericUpDown.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.NumericUpDown`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ClearIcon` | `PathIcon?` |  | Icon of the clear button. When it is null when the control is initialized, a CloseCircleFilled icon is set as the current value in its place. |  |
| `InnerLeftContentTemplate` | `IDataTemplate?` |  | The data template used to present the inner left content, a prefix inside the frame before the text; in the Spinner layout it sits between the two handles. |  |
| `InnerRightContentTemplate` | `IDataTemplate?` |  | The data template used to present the inner right content, which sits inside the frame after the text and the clear button. |  |
| `IsAllowClear` | `bool` |  | true shows a clear button inside the frame. It is visible only while the control is not read-only and its text is not empty; clicking it sets the value to null and moves focus back to the text box. |  |
| `IsCustomFontSize` | `bool` |  | true keeps the font size set on the control or inherited by it, so that the size presets no longer change the text size. |  |
| `IsKeyboardEnabled` | `bool` | true | Controls whether the Up, Down, PageUp and PageDown keys change the value. With false those keys are marked handled on the control and on its text box; typing is not affected. |  |
| `IsMotionEnabled` | `bool` |  | Controls the motion of the template's parts. The value is passed to the spinner and to the clear button. The theme sets it from the EnableMotion token when no value is set on the control. |  |
| `IsStringMode` | `bool` |  | true keeps the text as entered in StringValue, next to the parsed value. The contract is that of IsStringMode. |  |
| `LeftAddOn` | `object?` |  | Content of the add-on segment attached before the input frame. It is presented with LeftAddOnTemplate when that is set. |  |
| `LeftAddOnTemplate` | `IDataTemplate?` |  | The data template used to present LeftAddOn. |  |
| `Mode` | `NumericUpDownMode` | NumericUpDownMode.Input | Layout of the text area; Input when not set. The Spinner layout is used only while ShowButtonSpinner is true. |  |
| `RightAddOn` | `object?` |  | Content of the add-on segment attached after the input frame. It is presented with RightAddOnTemplate when that is set. |  |
| `RightAddOnTemplate` | `IDataTemplate?` |  | The data template used to present RightAddOn. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the control. It is passed to the spinner of the template, which sizes the frame from it, and it selects the font size of the text while IsCustomFontSize is false. |  |
| `Status` | `InputControlStatus` |  | Validation state painted on the input frame. The contract is that of Status. |  |
| `StringValue` | `string?` |  | The text as it was entered, used only while IsStringMode is true. The contract is that of StringValue. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Style variant of the input frame. It is passed to the spinner of the template, which paints the frame in that variant. |  |

### Inherited members

- Inherited from `AbstractNumericUpDown 6.3.3`: `Digits`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `NumericUpDown 12.2.1`: `AllowSpin`, `ButtonSpinnerLocation`, `ClipValueToMinMax`, `FormatString`, `HorizontalContentAlignment`, `Increment`, `InnerLeftContent`, `InnerRightContent`, `IsReadOnly`, `Maximum`, `Minimum`, `NumberFormat`, `ParsingNumberStyle`, `PlaceholderForeground`, `PlaceholderText`, `ShowButtonSpinner`, `Text`, `TextAlignment`, `TextConverter`, `Value`, `VerticalContentAlignment`, `Watermark`, `WatermarkForeground`, `ValueChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### NumericUpDownMode

| Member | Value | Summary |
| --- | --- | --- |
| `Input` | 0 | Left-aligned text. The - and + handles stay hidden until the pointer is over the control and then slide in, pushing the content aside. |
| `Spinner` | 1 | Centered text between the - and + handles, which stay in view and keep their own space. The layout is used only while ShowButtonSpinner is true; otherwise the control uses the Input layout. |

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

### Location

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 |  |
| `Right` | 1 |  |

### NumberStyles

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Indicates that no style elements, such as leading or trailing white space, thousands separators, or a decimal separator, can be present in the parsed string. The string to be parsed must consist of integral decimal digits only. |
| `AllowLeadingWhite` | 1 | Indicates that leading white-space characters can be present in the parsed string. Valid white-space characters have the Unicode values U+0009, U+000A, U+000B, U+000C, U+000D, and U+0020. Note that this is a subset of the characters for which the IsWhiteSpace method returns true. |
| `AllowTrailingWhite` | 2 | Indicates that trailing white-space characters can be present in the parsed string. Valid white-space characters have the Unicode values U+0009, U+000A, U+000B, U+000C, U+000D, and U+0020. Note that this is a subset of the characters for which the IsWhiteSpace method returns true. |
| `AllowLeadingSign` | 4 | Indicates that the numeric string can have a leading sign. Valid leading sign characters are determined by the PositiveSign and NegativeSign properties. |
| `Integer` | 7 | Indicates that the AllowLeadingWhite, AllowTrailingWhite, and AllowLeadingSign styles are used. This is a composite number style. |
| `AllowTrailingSign` | 8 | Indicates that the numeric string can have a trailing sign. Valid trailing sign characters are determined by the PositiveSign and NegativeSign properties. |
| `AllowParentheses` | 16 | Indicates that the numeric string can have one pair of parentheses enclosing the number. The parentheses indicate that the string to be parsed represents a negative number. |
| `AllowDecimalPoint` | 32 | Indicates that the numeric string can have a decimal point. If the NumberStyles value includes the AllowCurrencySymbol flag and the parsed string includes a currency symbol, the decimal separator character is determined by the CurrencyDecimalSeparator property. Otherwise, the decimal separator character is determined by the NumberDecimalSeparator property. |
| `AllowThousands` | 64 | Indicates that the numeric string can have group separators, such as symbols that separate hundreds from thousands. If the NumberStyles value includes the AllowCurrencySymbol flag and the string to be parsed includes a currency symbol, the valid group separator character is determined by the CurrencyGroupSeparator property, and the number of digits in each group is determined by the CurrencyGroupSizes property. Otherwise, the valid group separator character is determined by the NumberGroupSeparator property, and the number of digits in each group is determined by the NumberGroupSizes property. |
| `Number` | 111 | Indicates that the AllowLeadingWhite, AllowTrailingWhite, AllowLeadingSign, AllowTrailingSign, AllowDecimalPoint, and AllowThousands styles are used. This is a composite number style. |
| `AllowExponent` | 128 | Indicates that the numeric string can be in exponential notation. The AllowExponent flag allows the parsed string to contain an exponent that begins with the "E" or "e" character and that is followed by an optional positive or negative sign and an integer. In other words, it successfully parses strings in the form nnnExx, nnnE+xx, and nnnE-xx. It does not allow a decimal separator or sign in the significand or mantissa; to allow these elements in the string to be parsed, use the AllowDecimalPoint and AllowLeadingSign flags, or use a composite style that includes these individual flags. |
| `Float` | 167 | Indicates that the AllowLeadingWhite, AllowTrailingWhite, AllowLeadingSign, AllowDecimalPoint, and AllowExponent styles are used. This is a composite number style. |
| `AllowCurrencySymbol` | 256 | Indicates that the numeric string can contain a currency symbol. Valid currency symbols are determined by the CurrencySymbol property. |
| `Currency` | 383 | Indicates that all styles except AllowExponent and AllowHexSpecifier are used. This is a composite number style. |
| `Any` | 511 | Indicates that all styles except AllowHexSpecifier and AllowBinarySpecifier are used. This is a composite number style. |
| `AllowHexSpecifier` | 512 | Indicates that the numeric string represents a hexadecimal value. Valid hexadecimal values include the numeric digits 0-9 and the hexadecimal digits A-F and a-f. Strings that are parsed using this style cannot be prefixed with "0x" or "&h". A string that is parsed with the AllowHexSpecifier style will always be interpreted as a hexadecimal value. The only flags that can be combined with AllowHexSpecifier are AllowLeadingWhite and AllowTrailingWhite. The NumberStyles enumeration includes a composite style, HexNumber, that consists of these three flags. |
| `HexNumber` | 515 | Indicates that the AllowLeadingWhite, AllowTrailingWhite, and AllowHexSpecifier styles are used. This is a composite number style. |
| `AllowBinarySpecifier` | 1024 | Indicates that the numeric string represents a binary value. Valid binary values include the numeric digits 0 and 1. Strings that are parsed using this style do not employ a prefix; 0b cannot be used. A string that is parsed with the AllowBinarySpecifier style will always be interpreted as a binary value. The only flags that can be combined with AllowBinarySpecifier are AllowLeadingWhite and AllowTrailingWhite. The NumberStyles enumeration includes a composite style, BinaryNumber, that consists of these three flags. |
| `BinaryNumber` | 1027 | Indicates that the AllowLeadingWhite, AllowTrailingWhite, and AllowBinarySpecifier styles are used. This is a composite number style. |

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
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.NumericUpDownClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.NumericUpDownInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.NumericUpDownPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.NumericUpDownSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
