# CascaderView

> Lists options level by level: opening an option with children adds its children as a further list beside the earlier levels. One option is selected through SelectedOption, or several are checked through SelectedOptions while IsCheckable is set. While a filter is active, the lists are replaced by the matching option paths.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `AsyncLoadTimeout` | `TimeSpan` | TimeSpan.FromSeconds(30) | Maximum time to wait for DataLoader to load the children of an option that is being expanded. The default is 30 seconds. When the time elapses, the token passed to the loader is canceled and ItemAsyncLoaded is raised for the item with a failed result whose StatusCode is RpcStatusCode.Timeout. |  |
| `DataLoader` | `ICascaderItemDataLoader?` |  | Loads the children of an option on demand when the option is being expanded, has no children and is not a leaf. null (the default) turns loading off, so such an option stays without children. A load is bounded by AsyncLoadTimeout, and ItemAsyncLoaded reports its outcome. |  |
| `DefaultExpandedPath` | `TreeNodePath?` |  | The option that is expanded, together with its ancestors, the first time the view loads; the option is not selected. Each segment of the path matches an option by its ItemKey or by the string form of its value. null (the default) expands nothing. The path is applied again after OptionsSource changes while the view is loaded; a later change of the path alone has no effect. |  |
| `EmptyIndicator` | `object?` |  | The content shown in place of the level lists when the view has no options. It is presented with EmptyIndicatorTemplate, or by the default presenter when that is null. While this and the template are both null, the built-in empty indicator is shown instead. |  |
| `EmptyIndicatorPadding` | `Thickness` |  | The padding around the custom empty indicator content, and the margin around the built-in indicator. When left unset, it takes the Padding token of the view. |  |
| `EmptyIndicatorTemplate` | `IDataTemplate?` |  | The template that presents EmptyIndicator. While it and EmptyIndicator are both null, the built-in empty indicator is shown instead. |  |
| `ExpandIcon` | `IconTemplate?` |  | The expand icon shown by options that have children, in every level; the value is forwarded to every option item. When left unset, the theme default is used, a right arrow. |  |
| `ExpandTrigger` | `CascaderViewExpandTrigger` | CascaderViewExpandTrigger.Click | How an option with children is opened: by clicking it (Click, the default) or by resting the pointer on it (Hover). |  |
| `Filter` | `IValueFilter?` |  | The filter that decides whether an option path matches FilterValue while a filter is active. Changing it runs the filter again. When it is null when the view initializes, a Contains filter is set as the current value. |  |
| `FilterHighlightForeground` | `IBrush?` |  | The foreground brush of the matched text in the filter result list. When left unset, it takes the FilterHighlightColor token. |  |
| `FilterHighlightStrategy` | `TextBlockHighlightStrategy` | TextBlockHighlightStrategy.All | A combination of the TextBlockHighlightStrategy flags that selects how matched text is emphasized in a filter result. The default is All. The theme of the view does not apply this value to its result list, so changing it only runs the filter again. |  |
| `FilterResultCount` | `int` |  | The number of option paths in the current filter result, or 0 when no filter is active. The view writes it after every filter run; a value set from outside only feeds the empty indicator state. |  |
| `FilterValue` | `object?` |  | The value the options are matched against. Any value other than null or a blank string activates the filter, which replaces the level lists with the matching option paths; clearing it shows the level lists again. The value also highlights the matched text in the result list. |  |
| `FilterValueSelector` | `DefaultFilterValueSelector?` |  | Maps each candidate option path to the value that Filter matches against. When it is null when the view initializes, the default selector is set as the current value; the default returns the path text, i.e. the headers from the root option down to the option joined with "/". |  |
| `IsAllowSelectParent` | `bool` |  | Controls whether an option with children can be selected. When false (the default), only a leaf option can be picked: OptionSelected is raised and SelectedOption changes only for a leaf, and clicking an option with children only opens it. When true, an option with children can be picked as well. |  |
| `IsCheckable` | `bool` |  | Switches to a multiple selection: the option items get check boxes, and the checked options are reported through SelectedOptions instead of the single SelectedOption. The default is false, which selects one option at a time. |  |
| `IsMotionEnabled` | `bool` |  | Controls whether state changes of the option items are animated, such as the color change of a selection highlight; the value is forwarded to every item. When left unset, it takes the EnableMotion token. |  |
| `IsShowEmptyIndicator` | `bool` | true | Controls whether an empty indicator is shown at all when the view has no options, the custom one or the built-in one. The default is true; false leaves the view blank. |  |
| `LoadingIcon` | `IconTemplate?` |  | The icon an option item shows while DataLoader loads its children. When left unset, the theme default is used, a spinning loading icon. |  |
| `OptionTemplate` | `IDataTemplate?` |  | The template that presents one option in every level. Its DataType is taken from the items of OptionsSource. When left unset, the theme default is used, which shows the header of the option as text. |  |
| `Options` | `ItemCollection` |  | The root options of the view, which the XAML content of the view is added to. Assigning OptionsSource replaces these items; OptionsView wraps the same collection. |  |
| `OptionsSource` | `IEnumerable<ICascaderOption>?` |  | The root options; each option provides the next level through its children. Assigning it replaces the items of Options, closes the open levels and, once the view is loaded, applies a set DefaultExpandedPath again. null or an empty source leaves the view without options. |  |
| `OptionsView` | `ItemsSourceView` |  | Gets an ItemsSourceView over the Options collection, created on demand. |  |
| `SelectedOption` | `ICascaderOption?` |  | The option selected in the view, or null when none is. After an option is assigned, the view expands the option's path and selects the option in its level without raising OptionSelected; this happens on a later dispatcher pass, and again when the view loads. Assigning null collapses every level. |  |
| `SelectedOptions` | `IList<ICascaderOption>?` |  | The options that are checked while IsCheckable is true. Assigning a list makes the view check and uncheck its items to match it; assigning null clears the selection. The view replaces the list with a new instance after each check or uncheck made through the UI, so read the property again instead of keeping a reference to the list. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `ItemAsyncLoaded` | `CascaderViewItemLoadedEventArgs` | No | Raised when a load started through DataLoader for an expanded option has ended. The event data carries the item of the option and a CascaderItemLoadResult that states the outcome: the loaded children, a failure, or a timeout after AsyncLoadTimeout. |
| `ItemClicked` | `CascaderItemClickedEventArgs` | No | Raised when the user clicks an option item, before the view reacts to the click; a checkable leaf item is toggled afterwards. The event data carries the clicked item. |
| `ItemCollapsed` | `CascaderItemCollapsedEventArgs` | No | Raised after the view collapsed an option, which also closes the levels below it. The event data carries the item of the option. CollapseAll closes every level without raising it. |
| `ItemDoubleClicked` | `CascaderItemDoubleClickedEventArgs` | No | Raised when the user double-taps inside an option item. The event data carries that item. |
| `ItemExpanded` | `CascaderItemExpandedEventArgs` | No | Raised after the view expanded an option together with its ancestors and the option's item exists. This happens when SelectedOption or DefaultExpandedPath is presented, when an option becomes the keyboard candidate, and when the pointer opens an option with Hover. The event data carries the item of the expanded option. |
| `OptionSelected` | `CascaderOptionSelectedEventArgs` | No | Raised when an option is picked through the view, after the pick was stored in SelectedOption: when clicking an option item selects it, or when Enter commits the keyboard candidate while IsCheckable is false. Assigning SelectedOption from code does not raise it. |
| `SelectedOptionsChanged` | `CascaderOptionsSelectedChangedEventArgs` | No | Raised after SelectedOptions was replaced with a different list, both when the property was assigned and when the view replaced the list after a check or uncheck made through the UI. The event data carries the previous and the new list. For an assignment from outside, the items are updated to match the new list after the event. Modifying the current list in place raises nothing. |

### Methods

| Signature | Summary |
| --- | --- |
| `void CheckedSubTree(CascaderViewItem item)` | Checks the option attached to item with its subtree and adds the checked options to SelectedOptions. Does nothing when the item is not checkable or has no attached option. |
| `void CheckedSubTree(ICascaderOption viewOption)` | Checks the option, its checkable descendants and every ancestor whose children are then all checked, and adds those options to SelectedOptions. |
| `void ClearFilter()` | Ends filtering and clears the filter: sets FilterValue to null, FilterResultCount to 0, and drops the result list and the collected option paths. |
| `void CollapseAll()` | Collapses every expanded option: clears the expanded state of all options and removes every level list except the root list. |
| `ISet<ICascaderOption> DoUnCheckedSubTree(ICascaderOption viewOption)` | Unchecks the option and its checkable descendants, updates the check state of their ancestors on the option data and on the realized item containers, and returns those options without changing SelectedOptions. |
| `void FilterItems()` | Runs the candidate option paths through Filter with the current FilterValue and sets the matching paths as the filter result, with FilterResultCount as their number. Calls ClearFilter instead when Filter is null, when the value is null or blank, or when the view is not loaded. |
| `void HandleKeyDown(KeyEventArgs e)` | Handles the keyboard navigation of the view and marks each consumed event as handled: Enter commits the candidate (selects it, toggles its check state while IsCheckable is set, and requests that the view be closed after a selection), Up and Down move the candidate, Right moves to the first child and Left to the parent (the two are swapped for right-to-left flow), Back moves to the parent, and Escape requests that the view be closed. While a filter is active, Enter, Up and Down act on the filter result instead. |
| `void UnCheckedSubTree(CascaderViewItem item)` | Unchecks the option attached to item with its subtree and removes the unchecked options from SelectedOptions. Does nothing when the item is not checkable or has no attached option. |
| `void UnCheckedSubTree(ICascaderOption viewOption)` | Unchecks the option and its checkable descendants, updates the check state of their ancestors, and removes the options that are no longer checked from SelectedOptions. |

### Inherited members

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

### TextBlockHighlightStrategy

| Member | Value | Summary |
| --- | --- | --- |
| `HighlightedMatch` | 1 | Gives each occurrence of the highlight words in the text its own highlighted run. |
| `HighlightedWhole` | 2 | Highlights the whole text as one run when it contains the highlight words. Ignored when HighlightedMatch is also set. |
| `BoldedMatch` | 4 | Also renders the highlighted runs in bold. Has no effect unless HighlightedMatch or HighlightedWhole is set. |
| `HideUnMatched` | 8 | Has no effect: HighlightableTextBlock never reads this flag, and text that does not match is always shown. |
| `All` | 13 | Combines HighlightedMatch, BoldedMatch and HideUnMatched. This is the default of HighlightStrategy. |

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

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 

### Customization boundary

[Semantic structure](./semantic-en.md)
