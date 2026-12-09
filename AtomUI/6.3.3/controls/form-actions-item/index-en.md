# FormActionsItem

> A FormItem that holds the action buttons of a form, such as submit and reset. It accepts any content without an IFormItemAware implementation, and it is no value item by default, so the owner form does not judge its validity.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Inherited members

- Inherited from `AbstractFormItem 6.3.3`: `Dependencies`, `IsTouched`, `IsValidating`, `IsValueItem`, `RequiredMark`, `ValidateErrorMessages`, `ValidateWarningMessages`
- Inherited from [FormItem](../form-item/index-en.md): `ChildrenSpacing`, `Content`, `Extra`, `ExtraTemplate`, `FieldName`, `FormLayout`, `Help`, `InitialValue`, `IsHideItemLabel`, `IsRequired`, `IsValidateContentType`, `IsValidateFeedbackEnabled`, `LabelAlign`, `LabelColInfo`, `LabelText`, `LabelWrapping`, `Layout`, `Tooltip`, `TooltipIcon`, `ValidateDebounce`, `ValidateResult`, `ValidateStatus`, `ValidateStrategy`, `ValidateTrigger`, `Validators`, `WrapperColInfo`, `ValidateChanged`, `GetItemValue`, `ResetItemValue`, `SetItemValue`, `ValidateValueAsync`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### FormValidateStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The item has not been validated yet, or its validation state has been reset. |
| `Success` | 1 | The last validation found no error and no warning. |
| `Warning` | 2 | The last validation found warnings but no error. The item still counts as valid for the form. |
| `Error` | 3 | The item has error messages. The item does not count as valid for the form. |
| `Validating` | 4 | A validation of the item is running. It lasts until that validation has finished. |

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

### TextWrapping

| Member | Value | Summary |
| --- | --- | --- |
| `NoWrap` | 0 | Text should not wrap. |
| `Wrap` | 1 | Text can wrap. |
| `WrapWithOverflow` | 2 | Line-breaking occurs if the line overflows the available block width. However, a line may overflow the block width if the line breaking algorithm cannot determine a break opportunity, as in the case of a very long word. |

### FormLabelAlign

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 | Left-aligns the label text. |
| `Right` | 1 | Right-aligns the label text. This is the default. The vertical item layout left-aligns the label whatever this value is. |

### FormLayout

| Member | Value | Summary |
| --- | --- | --- |
| `Horizontal` | 0 | Places the label beside the content. This is the default. |
| `Vertical` | 1 | Places the label above the content. |
| `Inline` | 2 | Places the label beside the content, as Horizontal does. The spacing between items is the inline item spacing, and the content of an item gets no maximum width. |

### FormRequiredMark

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Shows an asterisk on the items that are required. This is the default. |
| `Hidden` | 1 | Shows no mark. |
| `Optional` | 2 | Shows the localized "optional" text on the items that are not required. |
| `Customize` | 3 | Shows the custom required mark of an item that is required and the custom optional mark of an item that is not. An item without the matching custom mark shows none. |
| `RequiredText` | 4 | Shows the localized "required" text on the items that are required. |

### FormValidateResult

| Member | Value | Summary |
| --- | --- | --- |
| `Success` | 0 | The value passed the validation. |
| `Error` | 1 | The value failed the validation. Its message is shown as an error and the item does not count as valid. |
| `Warning` | 2 | The value passed with a warning. Its message is shown as a warning and the item still counts as valid. |

### FormValidateStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The item has not been validated yet, or its validation state has been reset. |
| `Success` | 1 | The last validation found no error and no warning. |
| `Warning` | 2 | The last validation found warnings but no error. The item still counts as valid for the form. |
| `Error` | 3 | The item has error messages. The item does not count as valid for the form. |
| `Validating` | 4 | A validation of the item is running. It lasts until that validation has finished. |

### FormValidateStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `StopWhenFirstFailed` | 0 | Runs the validators one after another and stops at the first one that returns Error. This is the default. |
| `Sequential` | 1 | Runs every validator one after another, whatever the results, and reports the messages of all of them. |
| `Parallel` | 2 | Starts all validators at once and waits for all of them. The messages are reported in the order of the validators. |

### FormValidateTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `OnChanged` | 0 | Validates after the user changes the value of the item, waiting ValidateDebounce first. This is the default. |
| `OnBlur` | 1 | Validates when keyboard focus leaves the item. |
| `OnSubmit` | 2 | Starts no validation itself. The item is validated only when the form validates or submits, or when ValidateValueAsync is called on it. |

### FormItemLayout

| Member | Value | Summary |
| --- | --- | --- |
| `Horizontal` | 0 | Places the label beside the content. This is the default. |
| `Vertical` | 1 | Places the label above the content. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover`
