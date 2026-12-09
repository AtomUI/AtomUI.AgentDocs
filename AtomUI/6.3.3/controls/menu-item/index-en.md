# MenuItem

> An entry of a Menu, a ContextMenu or a menu flyout. An entry that has items is a submenu entry: the child entries are shown in the popup that the template provides as PART_Popup, which opens and closes with IsSubMenuOpen. A child that is a MenuSeparatorData is shown as a MenuSeparator, a child that is a MenuItemGroupData as a MenuItemGroup, and every other child as a MenuItem.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)
- Name conflicts: `T:Avalonia.Controls.MenuItem`

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CloseMotion` | `AbstractMotion?` |  | Motion played when the popup of the submenu closes, or null to close it without motion. The value is handed to the popup through a template binding. The theme of an entry sets PopupMotionDefaults.MenuClose; the theme of a top-level entry sets PopupMotionDefaults.HorizontalMenuClose. |  |
| `DisplayPageSize` | `int` | 10 | Number of item rows the popup of the submenu shows at most. It takes effect only while IsScrollEnabled is true: the height of the popup is then limited to this many item heights plus the padding of the popup, and further rows are reached by scrolling. A menu or a context menu binds its value through to the entries it creates. The registered default is 10. |  |
| `Icon` | `PathIcon?` |  | The icon shown before the header of the entry, or null to show none. It hides the Icon property of the Avalonia menu item and takes a PathIcon. Set it on the entry, or supply it through an IMenuItemData item: the host copies it to the entry it creates while the entry has no value set. |  |
| `IsDanger` | `bool` |  | Whether the item is a danger (destructive) action, drawn with the menu's danger item colors. |  |
| `IsScrollEnabled` | `bool` |  | Whether the items of the submenu are hosted in a scroll viewer. With it, the popup of the submenu is limited to DisplayPageSize item rows plus the padding of the popup and scrolls; without it the popup gets no height limit from the entry. The value inherits, so the entries follow the value set on the owning menu or context menu. The default is true. |  |
| `ItemKey` | `EntityKey?` |  | The key of the entry, or null when it has none. For an entry that a host creates for an IMenuItemData item, the host copies the key of the item to the entry while the entry has no key yet. |  |
| `OpenMotion` | `AbstractMotion?` |  | Motion played when the popup of the submenu opens, or null to open it without motion. The value is handed to the popup through a template binding. The theme of an entry sets PopupMotionDefaults.MenuOpen; the theme of a top-level entry sets PopupMotionDefaults.HorizontalMenuOpen. |  |
| `ParentNode` | `ITreeNode<IMenuItemData>?` |  | The logical parent of the entry when it implements IMenuItemData, or null when the entry has no parent or its parent does not implement it. |  |
| `SizeType` | `CustomizableSizeType` |  | Size preset of the entry; its theme holds a style rule for each value. The menu, the context menu or the parent entry that creates the entry binds its value through to it, so set it on that owner. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `IsCheckStateChanged` | `RoutedEventArgs` | No | Raised after the IsChecked value of the entry has changed, so that handlers read the new value. The event bubbles, and its arguments carry no check state. |

### Methods

| Signature | Summary |
| --- | --- |
| `Task CloseItemAsync(CancellationToken cancellationToken = default(CancellationToken))` | Closes the popup of the submenu after the popups of the child entries: each child is closed through its own CloseItemAsync before IsSubMenuOpen is set to false here. The task completes when the close has been requested on every level, not when a close motion has ended. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `MenuItem 12.2.1`: `Command`, `CommandParameter`, `GroupName`, `HotKey`, `InputGesture`, `IsChecked`, `IsSubMenuOpen`, `StaysOpenOnClick`, `ToggleType`, `Click`, `PointerEnteredItem`, `PointerExitedItem`, `SubmenuOpened`
- Inherited from `HeaderedSelectingItemsControl 12.2.1`: `Header`, `HeaderTemplate`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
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

### MenuItemToggleType

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Normal menu item. |
| `CheckBox` | 1 | Toggleable menu item with a checkbox. |
| `Radio` | 2 | Menu item representing single option of radio group. |

## Theming and Styling

### Pseudo-classes

- `:checked` 
- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:icon` 
- `:open` 
- `:pointerover` 
- `:pressed` 
- `:radio` 
- `:selected` 
- `:separator` 
- `:singleitem` 
- `:toggle` 
- `:toplevel` Set on a menu item while its IsTopLevel is true, that is on an entry of the first level of a Menu, so that styles can target menu bar entries with :toplevel.

### Customization boundary

[Semantic structure](./semantic-en.md)
