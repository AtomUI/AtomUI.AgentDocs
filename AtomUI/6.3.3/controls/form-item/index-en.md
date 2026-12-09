# FormItem

> A row of a Form. It shows a label, the value control given as Content, an optional tooltip icon, extra content, and the help text and validation messages of the item, and it runs the validators of the item for the form.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `ChildrenSpacing` | `double` |  | Spacing between the children of the item. The default is 0. Nothing reads this property at present, so setting it has no effect. |  |
| `Content` | `Control?` |  | The control that holds the value of the item. It is the XAML content of the element. The control must implement IFormItemAware so that the item can read and write its value; other content is rejected when it is set, unless IsValidateContentType is false. While it is null, the default, GetItemValue returns null and SetItemValue does nothing. |  |
| `Extra` | `object?` |  | Extra content of the item, shown under the input. It is shown only while this value is not null, the default. |  |
| `ExtraTemplate` | `IDataTemplate?` |  | The template used to present Extra. When it is null, the default, the content is presented without a template. |  |
| `FieldName` | `string?` |  | The name of the field that the item edits. It is the key of the value of the item in the owner form, the name passed to Validators, and the field name in the validation report. The item is a field only while the name is neither null nor blank and LabelText is set as well. |  |
| `FormLayout` | `FormLayout` |  | Layout of the owner form as this item sees it. While it is Inline, the item reports no width limit for its content presenter; in the other layouts the limit is the width of the content layout, updated on every layout pass. A value set on the item overrides the value taken over from the form. |  |
| `Help` | `string?` |  | The help text of the item, shown in every validation state. When it is null, the default, no help text is shown. |  |
| `InitialValue` | `object?` |  | The value written to Content when a content control is set and when ResetItemValue restores the item. While it is not set, the default, a new content control keeps its own value and resetting clears the value. An initial value that the owner form holds for FieldName takes precedence over this value. |  |
| `IsHideItemLabel` | `bool` |  | Places Content across the full width of the item instead of in the column next to the label. While it is true, Layout, LabelColInfo and WrapperColInfo have no effect on the grid of the item. |  |
| `IsRequired` | `bool` |  | Whether the field of the item is required. Whether the label shows a mark for that follows RequiredMark, and marks are shown only on items that are value items. |  |
| `IsValidateContentType` | `bool` |  | Requires Content to implement IFormItemAware. While it is true, the default, setting other content throws an InvalidOperationException. When it is false, any control is accepted, but the item cannot read or write the value of a control that does not implement IFormItemAware. FormActionsItem defaults to false. |  |
| `IsValidateFeedbackEnabled` | `bool` |  | Whether the item hands Content a feedback control that visualizes the validation state. It applies only to content that implements IFormItemFeedbackAware, and the feedback control is built from the feedback template of the owner form. The default is false. The owner form sets this value on the item, and a value set directly on the item overrides it. |  |
| `LabelAlign` | `FormLabelAlign` | FormLabelAlign.Right | Alignment of the label in the horizontal layout; a vertical layout is styled like Left. Right is the default. The owner form sets this value on the item, and a value set directly on the item overrides it. |  |
| `LabelColInfo` | `MediaBreakGridLength?` |  | Width of the label column of the item, as a grid length per media breakpoint. It applies only in the horizontal layout. The item uses the length of the current breakpoint of the owning media query host, or the Large length when it has none. When it is null, the default, the column is one star unit wide. |  |
| `LabelText` | `string?` |  | The text of the label at the start of the item. No label is shown while the value is null, the default. Default validation messages name the field by this text and fall back to FieldName. In the horizontal layout a colon follows the text while IsShowColon is set. |  |
| `LabelWrapping` | `TextWrapping` | TextWrapping.NoWrap | How the label text wraps. NoWrap, the default, keeps it on one line. |  |
| `Layout` | `FormItemLayout` |  | Arranges the label beside the value control (Horizontal, the default) or above it (Vertical). LabelColInfo, WrapperColInfo and the label colon apply only in the horizontal layout. The owner form sets this value on the item from its own FormLayout, and a value set directly on the item overrides it. |  |
| `Tooltip` | `string?` |  | Text of the tooltip that opens over TooltipIcon. The icon is hidden while this value is null, the default, so an item without a tooltip shows no icon. |  |
| `TooltipIcon` | `PathIcon?` |  | Icon that shows the Tooltip text in a tooltip. When it is null while the item is initialized, a question-circle icon is set instead. The icon is shown only while Tooltip is not null. |  |
| `ValidateDebounce` | `TimeSpan` |  | How long the item waits after a value change before it validates. It applies only with OnChanged. Zero, the default, validates without waiting, and every further value change restarts the wait. |  |
| `ValidateResult` | `FormValidateResult` |  | Gets the validation result derived from ValidateStatus. Error and Warning follow the status, and every other status, including Validating, is reported as Success. |  |
| `ValidateStatus` | `FormValidateStatus` |  | Gets or sets the validation status of the item. The theme selects the status style of the item by this value, and the validation feedback control follows it. While a validation runs the status is Validating. Otherwise it is Error while error messages exist, or else the status that the last finished validation produced; before the first one and after a reset it is Default. A value set from outside lasts only until the next refresh of the validation state. |  |
| `ValidateStrategy` | `FormValidateStrategy` |  | How the item runs Validators. StopWhenFirstFailed, the default, runs them one after another and stops at the first one that fails. Sequential runs all of them one after another, and Parallel starts them all at once. |  |
| `ValidateTrigger` | `FormValidateTrigger` |  | When the item starts a validation on its own. OnChanged, the default, validates after the value changes, waiting ValidateDebounce first. OnBlur validates when keyboard focus leaves the item, and OnSubmit starts no validation itself. OnChanged and OnBlur need an owner form and are suppressed while a value is written through SetItemValue or by the owner form. A value set on the item overrides the value of the owner form. |  |
| `Validators` | `IList<IFormValidator>?` |  | The validators that the item runs on the value of Content. When it is null or empty, the default, a validation reports success. |  |
| `WrapperColInfo` | `MediaBreakGridLength?` |  | Width of the column that holds Content next to the label, as a grid length per media breakpoint. It applies only in the horizontal layout. The item uses the length of the current breakpoint of the owning media query host, or the Large length when it has none. When it is null, the default, the column is three star units wide. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ValidateChanged` | `FormItemValidateChangedEventArgs` | No | Occurs when a validation of the item has finished and updated its validation state. It is raised after ValidateStatus, ValidateResult and the messages are committed, and it carries the new status. It is not raised for a validation that was canceled or replaced by a newer one. |

### Methods

| Signature | Summary |
| --- | --- |
| `object? GetItemValue()` | Returns the value that Content reports through IFormItemAware, or null while Content is null or does not implement IFormItemAware. |
| `void ResetItemValue()` | Resets the item to its initial state. It writes InitialValue to Content, or clears the value while no initial value is set, and it clears the validation state, the messages and the touched flag. An initial value that the owner form holds for FieldName takes precedence. |
| `void SetItemValue(object? value)` | Writes the value to Content through IFormItemAware. It does nothing while Content is null. The write is not a user change: it does not mark the item as touched and does not start the automatic validation of the item. |
| `Task ValidateValueAsync(CancellationToken cancellationToken)` | Validates the current value of the item and updates the validation state with the outcome. |

### Inherited members

- Inherited from `AbstractFormItem 6.3.3`: `Dependencies`, `IsTouched`, `IsValidating`, `IsValueItem`, `RequiredMark`, `ValidateErrorMessages`, `ValidateWarningMessages`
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

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.FormItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.FormItemExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `help` | semantic-help | T:AtomUI.Theme.Styling.FormItemHelpStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `helpItem` | semantic-help-item | T:AtomUI.Theme.Styling.FormItemHelpItemStyle | T:Avalonia.Controls.TextBlock@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.FormItemLabelStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
