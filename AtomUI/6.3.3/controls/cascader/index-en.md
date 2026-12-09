# Cascader

> Cascade selection control: a drop-down select that presents a tree of ICascaderOption level by level and selects one option or, with IsMultiple, a set of options.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `DataLoader` | `ICascaderItemDataLoader?` |  | Gets or sets the loader that supplies the children of an option on demand when the option is expanded. Set it on the Cascader; the theme forwards it to the drop-down view. The default is null, which turns loading on demand off; only the children already present in the option tree are shown. |  |
| `DefaultSelectOptionPath` | `TreeNodePath?` |  | Gets or sets the option path that the drop-down expands along by default and that is shown as selected while nothing is selected in single-selection mode. Each segment names the option of one level by its ItemKey or Value. Showing the path sets only the text of the selection box: SelectedOption stays null until an option is picked or assigned. |  |
| `ExpandIcon` | `IconTemplate?` |  | Gets or sets the template of the icon that marks an option which has a next level. Set it on the Cascader; the theme forwards it to the option items. The registered default is null; the theme then supplies a right arrow. |  |
| `ExpandTrigger` | `CascaderViewExpandTrigger` | CascaderViewExpandTrigger.Click | Gets or sets what expands an option that has children into the next level: clicking it (Click, the default) or resting the pointer on it (Hover). Set it on the Cascader; the theme forwards it to the drop-down view. |  |
| `Filter` | `IValueFilter?` |  | Gets or sets the filter that decides which options stay visible while text is typed in the search box. Set it on the Cascader; the theme forwards it to the drop-down view. If the value is still null when the control is initialized, a Contains filter is set as the current value, which leaves a binding in place. A null set afterwards disables filtering. |  |
| `FilterHighlightForeground` | `IBrush?` |  | Gets or sets the brush of the highlighted match in the option paths of the filtered list. Set it on the Cascader; the theme forwards it to the drop-down view. The registered default is null; the theme then supplies the FilterHighlightColor token of the Cascader. |  |
| `FilterHighlightStrategy` | `TextBlockHighlightStrategy` | TextBlockHighlightStrategy.All | Gets or sets how the text that matched the search is emphasized in the option paths of the filtered list. It is a combination of the TextBlockHighlightStrategy flags; the default is All. Set it on the Cascader; the theme forwards it to the drop-down view. |  |
| `IsAllowSelectParent` | `bool` |  | Gets or sets whether an option that has children can be selected as a single value. When true, clicking such an option selects it and double-clicking it closes the drop-down. When false (the default), only options without children can be selected. Set it on the Cascader; the theme forwards it to the drop-down view. |  |
| `IsMultiple` | `bool` |  | Enables multiple selection: options are checked in the drop-down, the selection is held by SelectedOptions and shown as tags. When false (the default), a single option is selected and SelectedOption is shown as a path. |  |
| `LoadingIcon` | `IconTemplate?` |  | Gets or sets the template of the icon shown on an option item while its children are being loaded by the DataLoader. Set it on the Cascader; the theme forwards it to the option items. The registered default is null; the theme then supplies a spinning loading icon. |  |
| `OptionTemplate` | `IDataTemplate?` |  | Gets or sets the template that renders an option in the drop-down. Its data item is an ICascaderOption. The registered default is null; the theme then supplies a template that shows the Header of the option. |  |
| `Options` | `ItemCollection` |  | Gets the options offered in the drop-down. Declare them as XAML content of the Cascader or add them here; each item must implement ICascaderOption, and the children of an option form the next level. Setting OptionsSource replaces the items of this collection. |  |
| `OptionsSource` | `IEnumerable<ICascaderOption>?` |  | Gets or sets the source of the options offered in the drop-down: an enumerable of ICascaderOption items, where the children of an option form the next level. A new source replaces the items of Options. The selection is then resolved again by option path (ItemKey or Value), so it is kept when its path exists in the new source. |  |
| `OptionsView` | `ItemsSourceView` |  | Gets an ItemsSourceView over the Options collection, created on demand. |  |
| `SelectedOption` | `ICascaderOption?` |  | Gets or sets the option selected in single-selection mode. Assign an option of the current Options: the path shown in the selection box is built from its ParentNode chain. Setting it reports the new value to the owning FormItem and forwards the option to the drop-down view. null clears the selection, so the placeholder can show. |  |
| `SelectedOptions` | `IList<ICascaderOption>?` |  | Gets or sets the options selected in multiple-selection mode; its items are shown as tags, chosen by ShowCheckedStrategy. The default is null, which means that nothing is selected. Assign a list that implements INotifyCollectionChanged to have later changes of the list tracked. When options are checked in the drop-down, the control replaces this value with a new list. |  |
| `ShowCheckedStrategy` | `TreeSelectCheckedStrategy` | TreeSelectCheckedStrategy.All | Chooses which selected options are shown as tags in the selection box. It applies only when IsMultiple is true. With ShowParent, a selected option is shown in place of the options selected below it once all of its children are selected. With ShowChild, only selected options that have no children are shown. All (the default) shows every selected option. |  |

### Methods

| Signature | Summary |
| --- | --- |
| `void Clear()` | Clears the selection in either mode: sets SelectedOption, SelectedOptions and the path shown in the selection box to null. It does not restore a DefaultSelectOptionPath. |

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

### CascaderViewExpandTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `Click` | 0 | The option opens when the user clicks it. This is the default. |
| `Hover` | 1 | The option opens as soon as the pointer rests on it; no click is needed. |

### SelectPopupPlacement

| Member | Value | Summary |
| --- | --- | --- |
| `TopEdgeAlignedLeft` | 0 | Preferred location is above the target element, with the left edge of the popup aligned with the left edge of the target element. |
| `TopEdgeAlignedRight` | 1 | Preferred location is above the target element, with the right edge of popup aligned with right edge of the target element. |
| `BottomEdgeAlignedLeft` | 2 | Preferred location is below the target element, with the left edge of popup aligned with left edge of the target element. |
| `BottomEdgeAlignedRight` | 3 | Preferred location is below the target element, with the right edge of popup aligned with right edge of the target element. |

### TextBlockHighlightStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `HighlightedMatch` | 1 | Gives each occurrence of the highlight words in the text its own highlighted run. |
| `HighlightedWhole` | 2 | Highlights the whole text as one run when it contains the highlight words. Ignored when HighlightedMatch is also set. |
| `BoldedMatch` | 4 | Also renders the highlighted runs in bold. Has no effect unless HighlightedMatch or HighlightedWhole is set. |
| `HideUnMatched` | 8 | Has no effect: HighlightableTextBlock never reads this flag, and text that does not match is always shown. |
| `All` | 13 | Combines HighlightedMatch, BoldedMatch and HideUnMatched. This is the default of HighlightStrategy. |

### TreeSelectCheckedStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `ShowParent` | 1 | Shows a selected parent in place of the selected entries below it, once all of its children are selected. |
| `ShowChild` | 2 | Shows only selected entries that have no children. |
| `All` | 3 | Shows every selected entry, parents and children alike. This is the default. |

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
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.CascaderClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.CascaderContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.CascaderInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CascaderItemStyle | T:AtomUI.Desktop.Controls.Tag | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.CascaderItemContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `itemRemove` | semantic-item-remove | T:AtomUI.Theme.Styling.CascaderItemRemoveStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.CascaderPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.CascaderPopupListStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.CascaderPopupListItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.CascaderPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.CascaderPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.CascaderSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
