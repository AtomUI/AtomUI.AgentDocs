# Form

> A form that stacks its items in one column, or in one row while FormLayout is Inline, and wraps every item that is not a FormItem in one. Only form items take part in the values, validation and submit of the form. The layout and style settings of the form are bound to each item. A SubmitButton or ResetButton inside the form submits or resets it, and the delete button of an item removes the item from the form.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BoxShadow` | `BoxShadows?` |  | Gets or sets the shadow drawn outside the frame that surrounds the items of the form. null, the default, draws no shadow. |  |
| `CustomOptionalMark` | `object?` |  | Gets or sets the content shown as the optional mark of the items that are not required while RequiredMark is Customize. It is presented with CustomOptionalMarkTemplate. The value is set on the form and bound to every item; null, the default, shows no mark. |  |
| `CustomOptionalMarkTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the optional mark of the items that are not required while RequiredMark is Customize, with CustomOptionalMark as its data. The default is null. |  |
| `CustomRequireMark` | `object?` |  | Gets or sets the content shown as the required mark of the required items while RequiredMark is Customize. It is presented with CustomRequireMarkTemplate. The value is set on the form and bound to every item; null, the default, shows no mark. |  |
| `CustomRequireMarkTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the required mark of the required items while RequiredMark is Customize, with CustomRequireMark as its data. The default is null. |  |
| `ErrorFeedback` | `object?` |  | Gets or sets the content the validate feedback shows while an item is in the Error state and IsValidateFeedbackEnabled is set. It is presented with ErrorFeedbackTemplate. The default is null. |  |
| `ErrorFeedbackTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the validate feedback while an item is in the Error state, with ErrorFeedback as its data. The default Form theme builds an error-colored close-circle icon. |  |
| `ErrorMessageForeground` | `IBrush?` |  | Gets or sets the foreground of the validation error messages of the items. The value is bound to every item. The default comes from the ColorErrorText token of the form. |  |
| `FeedbackTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the validate feedback of the items, with the form as its data. An item uses the result only when it is a FormValidateFeedback, and hands it to its content only while IsValidateFeedbackEnabled is set. The default Form theme creates one bound to the feedback content and template properties of the form; null gives the items no feedback. |  |
| `FormLayout` | `FormLayout` |  | Gets or sets the layout every item receives: Vertical puts the label above the content, Horizontal and Inline put it beside the content. The default is Horizontal. The value is set on the form and copied to every item; a value set directly on an item takes precedence. Inline also lays the items out in one row, spaced by the inline item spacing; the other values stack them in one column. |  |
| `InitialValues` | `IFormValues?` |  | Gets or sets the values keyed by field name that Reset restores the items to. An item whose field name is not a key restores its own initial value or is cleared. The value stored for an item is written into the item when it is attached to the form with content and a field name, and not again while it stays attached; a value assigned afterwards takes effect on the next reset only. |  |
| `IsFormValid` | `bool?` |  | Gets whether every item that is a value item has the validation status Success or Warning. An item that is validating or was not validated yet makes the value false. The value is null until the first validation state update, for example a finished validation or a call to SetFieldErrors or ClearFieldErrors; Reset sets it to false. |  |
| `IsHideItemLabel` | `bool` |  | Gets or sets whether the content of every item is placed across the full width of the item instead of in the column next to the label. While it is set, FormLayout, LabelColInfo and WrapperColInfo have no effect on the grid of the item. The default is false. The value is set on the form and bound to every item. |  |
| `IsMotionEnabled` | `bool` |  | Gets or sets whether motion is enabled for the items of the form. The value is bound to every item, which relays it to a content that is motion aware. The default comes from the EnableMotion token of the form, so clearing a value restores the token. |  |
| `IsScrollToFirstErrorEnabled` | `bool` |  | Gets or sets whether Submit reveals the first visible item in error when the validation fails. The default is false. |  |
| `IsShowColon` | `bool` | true | Gets or sets whether a colon is shown after the label text of an item, which applies only in the horizontal item layout. The default is true. The value is set on the form and bound to every item. |  |
| `IsShowItemDeleteButton` | `bool` |  | Gets or sets whether the items of the form show a delete button that removes the item from the form. The default is false. The button itself is shown only on items that are value items, and only while the form holds more than MinItemCount of them. |  |
| `IsValidateFeedbackEnabled` | `bool` |  | Gets or sets whether each item attaches a validate feedback to its content, an icon that shows the success, warning, error or validating state. The default is false. The value is set on the form and copied to every item; a value set directly on an item takes precedence. |  |
| `ItemDeleteButtonIcon` | `IIconTemplate?` |  | Gets or sets the icon of the delete button of the items. The value is set on the form and bound to every item. The default Form theme uses an outlined minus-circle icon. |  |
| `LabelAlign` | `FormLabelAlign` | FormLabelAlign.Right | Gets or sets the horizontal alignment of the label text of the items. The vertical item layout left-aligns the label whatever the value is. The default is Right. The value is set on the form and copied to every item; a value set directly on an item overrides it. |  |
| `LabelColInfo` | `MediaBreakGridLength?` |  | Gets or sets the width of the label column in the grid of the items, as a MediaBreakGridLength. It applies only in the horizontal item layout. The value is set on the form and bound to every item; null, the default, gives the label column a width of 1*. |  |
| `LabelWrapping` | `TextWrapping` | TextWrapping.NoWrap | Gets or sets how the label text of the items wraps. The value is set on the form and bound to every item. The default is NoWrap. |  |
| `MinItemCount` | `int` | 1 | Gets or sets the number of value items the form must exceed for the delete button to be shown on an item while IsShowItemDeleteButton is set. The default is 1. The buttons are re-evaluated only when IsShowItemDeleteButton or the items change, so a change of this value alone takes effect after the next of those. |  |
| `RequiredMark` | `FormRequiredMark` |  | Gets or sets the mark shown with the label of an item to tell whether its value is required; the values are described by FormRequiredMark. Marks are shown only on items with IsValueItem set. The value is set on the form and bound to every item. The default is Default. |  |
| `SizeType` | `CustomizableSizeType` |  | Gets or sets the size that every item uses for its label area and delete button area and relays to a content that is size aware. The value is set on the form and bound to every item. The theme sets no value, so a cleared value falls back to the default of the shared size type property. |  |
| `StyleVariant` | `InputControlStyleVariant` |  | Gets or sets the style variant that every item relays to its content while the content implements IInputControlStyleVariantAware. The value is set on the form and bound to every item. |  |
| `SuccessFeedback` | `object?` |  | Gets or sets the content the validate feedback shows while an item is in the Success state and IsValidateFeedbackEnabled is set. It is presented with SuccessFeedbackTemplate. The default is null. |  |
| `SuccessFeedbackTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the validate feedback while an item is in the Success state, with SuccessFeedback as its data. The default Form theme builds a success-colored check-circle icon. |  |
| `ValidateTrigger` | `FormValidateTrigger` |  | Gets or sets when an item is validated on its own: OnChanged after the user changes its value, OnBlur after its content loses focus, and OnSubmit never, which leaves ValidateAsync, Submit and the item's own validation as triggers. The default is OnChanged. The value is set on the form and copied to every item; a value set directly on an item takes precedence. |  |
| `ValidatingFeedback` | `object?` |  | Gets or sets the content the validate feedback shows while an item is in the Validating state and IsValidateFeedbackEnabled is set. It is presented with ValidatingFeedbackTemplate. The default is null. |  |
| `ValidatingFeedbackTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the validate feedback while an item is in the Validating state, with ValidatingFeedback as its data. The default Form theme builds a spinning loading icon. |  |
| `Values` | `IFormValues?` |  | Gets the current values of the items keyed by field name. The property is replaced by a new snapshot whenever an item value changes or an item is added, removed or reordered. Items with a null or blank field name are left out. |  |
| `WarningFeedback` | `object?` |  | Gets or sets the content the validate feedback shows while an item is in the Warning state and IsValidateFeedbackEnabled is set. It is presented with WarningFeedbackTemplate. The default is null. |  |
| `WarningFeedbackTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the validate feedback while an item is in the Warning state, with WarningFeedback as its data. The default Form theme builds a warning-colored exclamation-circle icon. |  |
| `WarningMessageForeground` | `IBrush?` |  | Gets or sets the foreground of the validation warning messages of the items. The value is bound to every item. The default comes from the ColorWarningText token of the form. |  |
| `WrapperColInfo` | `MediaBreakGridLength?` |  | Gets or sets the width of the column that holds the content of the items, as a MediaBreakGridLength. It applies only in the horizontal item layout. The value is set on the form and bound to every item; null, the default, gives the column a width of 3*. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `AboutToValidate` | `EventArgs` | No | Occurs when a validation started by Validate, ValidateAsync or Submit begins, before any item is validated. A silent validation does not raise it. |
| `ItemValueChanged` | `FormItemValueChangedEventArgs` | No | Occurs when the content of an item reports a new value, after Values was refreshed. The event args carry the item and its new value. It is raised for any change the content reports, including the writes of SetFormValues, and does not tell a user edit from a programmatic write. |
| `ResetCompleted` | `EventArgs` | No | Occurs at the end of Reset, after the items were restored, NotifyReset was called and IsFormValid was set to false. |
| `Submitted` | `FormSubmittedEventArgs` | No | Occurs when Submit passes validation, after NotifySubmit was called. The event args carry the values that were validated. A failed validation raises SubmitFailed instead, and a submission canceled by CancelValidation, by a newer validation that is not silent or by detaching the form raises neither. |
| `Validated` | `FormValidatedEventArgs` | No | Occurs after a validation that is not silent finished and the item states were updated. Submit raises it for both results and passes the values on success. An awaited ValidateAsync raises it only for an error result, with no values and every error and warning message in the event args. |

### Methods

| Signature | Summary |
| --- | --- |
| `void DeleteFormItem(IFormItem formItem)` | Removes the form item from the items of the form. With ItemsSource set to null, the item is removed from Items. With an ItemsSource that is a writable list of variable size, the entry at the item's index is removed from that list. Nothing happens for a read-only or fixed-size list, or for an item the form does not contain. |
| `void Reset()` | Cancels the pending validations and restores every item to its initial value: the value from InitialValues when the item's field name is a key there, otherwise the item's own initial value; an item that has neither is cleared. The validation state of the items and the errors set with SetFieldErrors are cleared. Then Values is refreshed, NotifyReset is called, IsFormValid is set to false and ResetCompleted is raised. |
| `void SetFormValues(IFormValues formValues)` | Writes the values into the items whose field name is a key of formValues, then refreshes Values. Keys without an item and items without a key are left alone. The writes do not count as user input: they start no validation and keep the errors that SetFieldErrors set on the form. |
| `void Submit()` | Validates every item on the dispatcher and returns before the validation finishes. When the validation passes, Validated is raised, NotifySubmit is called and Submitted is raised with the values that were validated. When it fails, Validated and SubmitFailed are raised, and the first item in error is revealed when IsScrollToFirstErrorEnabled is enabled. A submission canceled by CancelValidation, by a newer validation that is not silent or by detaching the form raises neither Submitted nor SubmitFailed. |
| `void Validate()` | Starts a validation of every item on the dispatcher and returns before it finishes. Its result is visible through the item states, IsFormValid and Validated. A run canceled by a newer validation that is not silent, by CancelValidation or by detaching the form ends without raising an event. |
| `Task<FormValidateResult> ValidateAsync(CancellationToken cancellationToken)` | Validates every item and shows the result on the items. The task completes when the validation finished. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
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

### FormValidateTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `OnChanged` | 0 | Validates after the user changes the value of the item, waiting ValidateDebounce first. This is the default. |
| `OnBlur` | 1 | Validates when keyboard focus leaves the item. |
| `OnSubmit` | 2 | Starts no validation itself. The item is validated only when the form validates or submits, or when ValidateValueAsync is called on it. |

### InputControlStyleVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Outlined` | 0 | A border on all four edges. This is the default. |
| `Filled` | 1 | A filled background without a visible border. A transparent border keeps the control as high as Outlined. |
| `Borderless` | 2 | No border is drawn. |
| `Underlined` | 3 | A border on the bottom edge only. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:singleitem` 

### Customization boundary

[Semantic structure](./semantic-en.md)
