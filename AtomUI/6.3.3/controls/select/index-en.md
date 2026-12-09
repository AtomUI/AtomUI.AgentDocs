# Select

> A drop-down list that selects one option, several options or tags from a set of ISelectOption items, as chosen by Mode. The options are declared in Options or supplied by OptionsSource, and can be loaded asynchronously through OptionsLoader.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AsyncLoadTimeout` | `TimeSpan` | TimeSpan.FromSeconds(10) | How long one options load may take. It is read when the load starts. When it elapses, the load is abandoned and OptionsLoaded reports a timed out result. The default is 10 seconds. |  |
| `AutoScrollToSelectedOptions` | `bool` | false | Whether the dropdown list scrolls the selected option into view when its template is applied. The value is passed to AutoScrollToSelectedItem of that list. The default is false, which switches the scroll off. |  |
| `DefaultValueCompareFn` | `Func<object, ISelectOption, bool>?` |  | The comparison that decides whether an entry of DefaultValues and an option are the same. It receives the entry and the option. When it is null, the text of the entry is compared with the text of the option's content. |  |
| `DefaultValues` | `IList<object>?` |  | The values that are selected while the selection is empty, or null to select nothing. They are applied when the select is loaded and again when OptionsSource changes, and only while nothing is selected. In Single mode only the first entry is used and selects the first option that matches; in the other modes every entry selects every option that matches. |  |
| `Filter` | `IValueFilter?` |  | The filter that decides which options the dropdown shows for the filter text. It receives the value that FilterValueSelector returns for an option. The value is passed to the list view of the dropdown. The default is null, which leaves the filtering to that list. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | The function that returns the value of an option that Filter receives. The value is passed to the list view of the dropdown. When it is null when the select is initialized, HeaderFilterPropertySelector is set as the current value. |  |
| `GroupPropertySelector` | `DefaultFilterValueSelector?` |  | The function that returns the group key of an option while IsGroupEnabled is true; options with the same key form one group. The value is passed to the list view of the dropdown. When it is null, that list groups by the Group of an IGroupHeader item. |  |
| `IsDefaultActiveFirstOption` | `bool` |  | Has no effect: the select registers the property, but nothing reads it. The default is false. |  |
| `IsGroupEnabled` | `bool` | false | Whether the dropdown groups its options under a header row. The group key comes from GroupPropertySelector. The value is passed to the list view of the dropdown and defaults to false. |  |
| `IsHideSelectedOptions` | `bool` |  | Whether the dropdown hides the options that are already selected. The value is passed to the list view of the dropdown and to its option items. A selected option then disappears from the list, and the empty indicator also shows when the list has options but all of them are hidden. The default is false. |  |
| `Mode` | `SelectMode` |  | The kind of selection: one option, several options or tags. It decides whether the selection is kept in SelectedOption or in SelectedOptions, and is the mode that SelectionChanged reports. The default is Single. Leaving Tags mode discards the tags that were created from the filter text. |  |
| `OptionFontSize` | `double` |  | Font size of the options. The theme sets it from the FontSize token, but the select does not read it: the option items of the dropdown and the tags take their font size from the OptionFontSize token directly, the tags through the attached SelectTag.OptionFontSize. The registered default is 0. |  |
| `OptionTemplate` | `IDataTemplate?` |  | The template that renders each option in the dropdown. It is passed to the list view of the dropdown as its item template. When it is not set, the theme of the select supplies a default. |  |
| `Options` | `ItemCollection` |  | The options offered in the dropdown. It is the XAML content property, so options can be declared inline; only items that are ISelectOption are used. After OptionsSource is assigned, the declared items are cleared and this collection is a read-only view of the source until the source is set to null again. Tags created from the filter text in Tags mode are kept apart from it. |  |
| `OptionsAsyncLoadContext` | `object?` |  | The value that tells OptionsLoader what to load. It is passed to LoadAsync when a load starts and is carried by the OptionsLoading and OptionsLoaded events. The default is null. |  |
| `OptionsLoader` | `ISelectOptionsAsyncLoader?` |  | The loader that supplies the options asynchronously, or null to load nothing. A click that requests the dropdown while no load has succeeded yet makes the select call LoadAsync with OptionsAsyncLoadContext, switch IsLoading on and, on success, take the returned data as the OptionsSource. The dropdown then opens only when the data has at least one option. |  |
| `OptionsSource` | `IEnumerable<ISelectOption>?` |  | The options offered in the dropdown, or null to use only the options declared in Options. Assigning a source clears those options and makes Options a read-only view of it. The selection is then kept only for the options that the new source also contains, matched by ItemKey or content; the rest is cleared and DefaultValues fills the empty selection. |  |
| `SelectedOption` | `ISelectOption?` |  | The selected option in Single mode, or null when nothing is selected. Replacing it raises SelectionChanged. Bindings are two-way by default and report their validation errors on the select. |  |
| `SelectedOptions` | `IList<ISelectOption>?` |  | The selected options in Multiple and Tags mode, or null when nothing is selected. Replacing the list, or adding an option to it or removing one from it, raises SelectionChanged. Bindings are two-way by default and report their validation errors on the select. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `OptionsLoaded` | `SelectOptionsLoadedEventArgs` | No | Raised when an options load has finished. On success the loaded data has already become the OptionsSource, and the dropdown opens after the event when the data has at least one option. When the loader threw or the AsyncLoadTimeout elapsed, the event carries a failed result, the dropdown stays closed and the next click loads again. The result is null when no OptionsLoader was set. |
| `OptionsLoading` | `SelectOptionsLoadingEventArgs` | Yes | Raised when an options load starts without an OptionsLoader; a load that a loader performs does not raise it. Cancelling the event skips the OptionsLoaded event that ends the load. |
| `SelectionChanged` | `SelectSelectionChangedEventArgs` | No | Raised after a selection change is committed: when SelectedOption or SelectedOptions was replaced, when the selection of the dropdown list changed, or when an option was added to or removed from the SelectedOptions list. |

### Methods

| Signature | Summary |
| --- | --- |
| `void ClearValue()` | Clears the selection by setting SelectedOptions and SelectedOption to null. The select calls it when its handle requests a clear. |

### Inherited members

- Inherited from `AbstractSelect`: `ClearIcon`, `CloseMotion`, `ContentLeftAddOn`, `ContentLeftAddOnTemplate`, `ContentRightAddOn`, `ContentRightAddOnTemplate`, `DisplayPageSize`, `EmptyIndicator`, `EmptyIndicatorPadding`, `EmptyIndicatorTemplate`, `FilterValue`, `IsAllowClear`, `IsAutoClearSearchValue`, `IsDefaultOpen`, `IsDropDownOpen`, `IsFilterEnabled`, `IsLoading`, `IsMotionEnabled`, `IsPopupMatchSelectWidth`, `IsPopupPinnedOpen`, `IsResponsiveTagMode`, `IsShowEmptyIndicator`, `IsShowMaxCountIndicator`, `IsShowOverflowTip`, `LeftAddOn`, `LeftAddOnTemplate`, `MaxCount`, `MaxTagCount`, `MaxTagPlaceholder`, `OpenMotion`, `OverflowTipDelay`, `OverflowTipPlacement`, `PlaceholderForeground`, `PlaceholderText`, `Placement`, `RightAddOn`, `RightAddOnTemplate`, `ShouldUseOverlayPopup`, `SizeType`, `Status`, `StyleVariant`, `SuffixIcon`, `SuffixLoadingIcon`, `DropDownClosed`, `DropDownClosing`, `DropDownOpened`, `DropDownOpening`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### SelectMode

| Member | Value | Summary |
| --- | --- | --- |
| `Single` | 0 | One option is selected at a time. The selection is SelectedOption. |
| `Multiple` | 1 | Several options can be selected at a time. The selection is SelectedOptions. |
| `Tags` | 2 | Several options can be selected, and the filter text can be turned into a new tag. The selection is SelectedOptions. |

### SelectPopupPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `TopEdgeAlignedLeft` | 0 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 1 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 2 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 3 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |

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

### PlacementMode

| Member | Value | Summary |
| --- | --- | --- |
| `Pointer` | 0 | The popup is placed at the pointer position. |
| `Bottom` | 1 | Preferred location is below the target element. |
| `Right` | 2 | Preferred location is to the right of the target element. |
| `Left` | 3 | Preferred location is to the left of the target element. |
| `Top` | 4 | Preferred location is above the target element. |
| `Center` | 5 | Preferred location is centered over the target element. |
| `AnchorAndGravity` | 6 | The popup is placed according to PlacementAnchor and PlacementGravity rules. |
| `TopEdgeAlignedLeft` | 7 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 8 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 9 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 10 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |
| `LeftEdgeAlignedTop` | 11 | Preferred location is to the left of the target element, with the top edge of popup aligned with top edge of the target element. |
| `LeftEdgeAlignedBottom` | 12 | Preferred location is to the left of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `RightEdgeAlignedTop` | 13 | Preferred location is to the right of the target element, with the top edge of popup aligned with top edge of the target element. |
| `RightEdgeAlignedBottom` | 14 | Preferred location is to the right of the target element, with the bottom edge of popup aligned with bottom edge of the target element. |
| `Custom` | 15 | A position and repositioning behavior that is defined by the CustomPopupPlacementCallback property. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:dropdownopen` Set on the select while its dropdown is open.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.SelectClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SelectContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.SelectInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SelectItemStyle | T:AtomUI.Desktop.Controls.Tag | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.SelectItemContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `itemRemove` | semantic-item-remove | T:AtomUI.Theme.Styling.SelectItemRemoveStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.SelectPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.SelectPopupListStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.SelectPopupListItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.SelectPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.SelectPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.SelectSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
