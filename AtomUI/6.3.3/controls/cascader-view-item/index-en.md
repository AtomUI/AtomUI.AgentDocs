# CascaderViewItem

> The container of one option in a level of a CascaderView. It shows the icon and the header of the option, preceded by a check box when ToggleType is CheckBox.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `Header` | `object?` |  | Gets or sets the content presented in the header area of the item. When the item is prepared, the value is the ICascaderOption itself, not its text; HeaderTemplate builds the visuals. |  |
| `HeaderTemplate` | `IDataTemplate?` |  | Gets or sets the template that builds the visuals of Header. When the item is prepared and its level has an item template, that template is bound to this property; the item template of the level follows OptionTemplate. |  |
| `Icon` | `PathIcon?` |  | Gets or sets the icon shown in front of the option's header, or null to show none. |  |
| `IsCheckBoxEnabled` | `bool` | true | Gets or sets whether the option may be checked. When false, the check box of the item is disabled and clicking the item leaves IsChecked unchanged. |  |
| `IsChecked` | `bool?` | false | Gets or sets the check state of the option: true checked, false unchecked and null partly checked, which the view uses for a parent with some but not all of its children checked. |  |
| `IsExpanded` | `bool` |  | Gets or sets whether the option is expanded, which makes the CascaderView show the children of the option as the next level and paints the item with the selected option colors of the theme. The property binds two-way by default. |  |
| `IsLeaf` | `bool` |  | Gets whether the option has no children. Only a leaf can be picked as the selection, unless the view allows selecting parents. |  |
| `IsLoading` | `bool` | false | Gets or sets whether the children of the option are being loaded asynchronously. While true, the item shows its loading icon and the option cannot be picked as the selection. |  |
| `IsSelected` | `bool` |  | Gets or sets whether the option is the selected option of the CascaderView, apart from its checked state. The level list changes the value when the user activates the item. Once the value is true, the view stores the option as its SelectedOption and raises OptionSelected. |  |
| `ItemKey` | `EntityKey?` |  | Gets or sets the key that identifies the option when the view resolves a path of segments. A segment matches this key first and the string form of Value second. |  |
| `Level` | `int` |  | Gets the depth of the option in the option tree: 1 for an option of the root level and one more for each ancestor. The value is 0 when the data context of the item is not an ICascaderOption. |  |
| `ToggleType` | `ItemToggleType` |  | Gets or sets the toggle marker shown in front of the option's header. With CheckBox the item shows a check box bound two-way to IsChecked; with None it shows none. The item template draws nothing for Radio. |  |
| `Value` | `object?` |  | Gets or sets the value of the option. When the view resolves a path of segments, an option matches a segment by the string form of this value when its ItemKey does not match. |  |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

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

### ItemToggleType

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | No toggle control is shown. |
| `CheckBox` | 1 | A check box in front of the item that toggles it between checked and unchecked. |
| `Radio` | 2 | A radio button in front of the item. Checking an item clears the item that was checked before, so that only one item of a group is checked. |

## Theming and Styling

### Pseudo-classes

- `:checked` Set on a CascaderViewItem while its ToggleType is CheckBox.
- `:disabled` 
- `:expanded` The :expanded pseudo-class, set by CascaderViewItem and DataGridRowGroupHeader while they are expanded.
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:pointerover` 
- `:pressed` The :pressed pseudo-class, set for example by HyperLinkTextBlock and PaginationNavItem while their IsPressed is true.
- `:selected` The :selected pseudo-class, set by DataGrid rows, cells and row headers while the row is selected, and by TabOverflowMenuItem while it is selected.

### Customization boundary

[Semantic structure](./semantic-en.md)
