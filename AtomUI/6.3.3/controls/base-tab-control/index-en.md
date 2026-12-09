# BaseTabControl

> Base class of the desktop tab controls TabControl and CardTabControl. It presents the items as tabs in a tab strip above, below or beside the content of the selected tab, draws the separator line along the tab strip, and provides tab closing, drag reordering and the overflow list of the tabs that do not fit in the tab strip.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BorderDashArray` | `IReadOnlyList<double>?` |  | Dash pattern of the frame border around the whole control, given as alternating dash and gap lengths of the BorderBrush stroke. null, the default, draws a solid border. |  |
| `BorderDashOffset` | `double` |  | Position within the dash pattern of BorderDashArray where the frame border stroke starts. The default is 0, the start of the first dash. |  |
| `ContentPadding` | `Thickness` |  | Empty space between the frame of the control and the content of the selected tab. It does not pad the tab strip. The default is 0. |  |
| `ContentTemplate` | `IDataTemplate?` |  | Template used to present the content of the selected tab when the tab item has no ContentTemplate of its own. The default is null, which leaves the choice to the content presenter. |  |
| `HeaderEndEdgePadding` | `double` |  | Empty space between the tab strip header, which holds the extra contents and the tabs, and the end of the control. It pads the right edge for Top and Bottom, and the bottom edge for Left and Right. The default is 0. |  |
| `HeaderEndExtraContent` | `object?` |  | Extra content placed at the end of the tab strip header, behind the tab items: on the right of a horizontal tab strip and at the bottom of a vertical one. The default is null, which shows nothing. |  |
| `HeaderEndExtraContentTemplate` | `IDataTemplate?` |  | Template used to build HeaderEndExtraContent. The default is null, which leaves the choice of a template to the content presenter. |  |
| `HeaderStartEdgePadding` | `double` |  | Empty space between the start of the control and the tab strip header, which holds the extra contents and the tabs. It pads the left edge for Top and Bottom, and the top edge for Left and Right. The default is 0. |  |
| `HeaderStartExtraContent` | `object?` |  | Extra content placed at the start of the tab strip header, in front of the tab items: on the left of a horizontal tab strip and at the top of a vertical one. The default is null, which shows nothing. |  |
| `HeaderStartExtraContentTemplate` | `IDataTemplate?` |  | Template used to build HeaderStartExtraContent. The default is null, which leaves the choice of a template to the content presenter. |  |
| `HorizontalContentAlignment` | `HorizontalAlignment` |  | Horizontal alignment of the content of the selected tab inside the content area, which is inset by ContentPadding. |  |
| `IsMotionEnabled` | `bool` |  | Controls whether the selection indicator and the scroll that centers the selected tab (IsSelectedItemCentered) animate when the selection changes. When false, both take their new position at once. |  |
| `IsTabAutoHideCloseButton` | `bool` |  | Writes IsAutoHideCloseButton onto every tab: while true, the close button of a closable tab stays transparent until the pointer is over the tab. The default is false. |  |
| `IsTabClosable` | `bool` |  | Writes IsClosable onto every tab, so that each tab shows a close button whose click calls CloseTab. The default is false. |  |
| `IsTabReorderEnabled` | `bool` |  | Enables reordering the tabs by dragging them with the left mouse button. The default is false. |  |
| `OverflowPopupTemplate` | `IDataTemplate?` |  | Gets or sets the template used to present tabs that are not fully visible in the tab viewport. The template data item is a TabOverflowPopupContext. |  |
| `SelectedContent` | `object?` |  | Content of the selected tab, presented in the content area with SelectedContentTemplate. The control updates the value when the selection or the items change; it is null when no tab is selected. |  |
| `SelectedContentTemplate` | `IDataTemplate?` |  | Template used to present SelectedContent: the ContentTemplate of the selected tab item, or ContentTemplate when the tab item has none. It is null when no tab is selected. |  |
| `SizeType` | `SizeType` |  | Size grade of the tabs (Large, Middle or Small). The value is copied to every TabItem. |  |
| `TabActivationTrigger` | `TabActivationTrigger` | TabActivationTrigger.PointerReleased | Pointer event that selects a tab: pressing the left button on it (PointerPressed) or releasing it over the tab (PointerReleased, the default). |  |
| `TabAlignmentCenter` | `bool` |  | Centers the tab strip header, which holds the extra contents and the tabs, along the edge of the control instead of stretching it across the whole control. The default is false. |  |
| `TabAndContentGutter` | `double` |  | Gap between the tab strip and the content of the selected tab, placed on the side of the tab strip that faces the content. The default is 0; the TabControl and CardTabControl themes set it from their token of the same name. |  |
| `TabStripMargin` | `Thickness` |  | Margin applied around the tab strip header container based on TabStripPlacement. |  |
| `TabStripPlacement` | `Dock` |  | Edge of the control that holds the tab strip; the content of the selected tab takes the remaining space. The default is Top. |  |
| `VerticalContentAlignment` | `VerticalAlignment` |  | Vertical alignment of the content of the selected tab inside the content area, which is inset by ContentPadding. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `Closed` | `TabClosedEventArgs` | No | Raised after a tab was closed by CloseTab and its item was removed from the items list, after the selection was updated. |
| `Closing` | `TabClosingEventArgs` | No | Raised before a tab is closed by CloseTab, while its item is still in the items list. |
| `TabReordered` | `TabReorderedEventArgs` | No | Raised after a drag reorder moved a tab to another index and the selection was updated. |
| `TabReordering` | `TabReorderingEventArgs` | No | Raised before a drag reorder moves a tab to another index, at the end of the drag. |

### Methods

| Signature | Summary |
| --- | --- |
| `bool CloseTab(TabItem tabItem)` | Closes a tab by removing its item from the items list. Closing is raised first, and a handler cancels the close by setting Cancel; Closed is raised after the item was removed. |

### Inherited members

- Inherited from `AbstractTabControl 6.3.3`: `IndicatorFixedLength`, `IndicatorMode`, `IndicatorMotionMode`, `IsIndicatorLengthAnimated`, `IsSelectedItemCentered`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `ItemsControl 12.2.1`: `DisplayMemberBinding`, `ItemContainerTheme`, `ItemCount`, `ItemTemplate`, `ItemsPanel`, `ItemsSource`
- Inherited from `SelectingItemsControl 12.2.1`: `AutoScrollToSelectedItem`, `IsSelected`, `IsTextSearchEnabled`, `SelectedIndex`, `SelectedItem`, `SelectedValue`, `SelectedValueBinding`, `WrapSelection`, `IsSelectedChanged`, `SelectionChanged`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### TabActivationTrigger

| Member | Value | Summary |
| --- | --- | --- |
| `PointerReleased` | 0 | A tab is selected when the left mouse button is released on it. This is the default. |
| `PointerPressed` | 1 | A tab is selected when the left mouse button is pressed on it. |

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

### IndicatorMotionMode

| Member | Value | Summary |
| --- | --- | --- |
| `None` | 0 | Snaps the indicator directly to the new selection without motion. |
| `Slide` | 1 | Slides the indicator position smoothly to the new selection. |
| `Stretch` | 2 | Animates both indicator position and span length to match the new selection. |

### TabIndicatorMode

| Member | Value | Summary |
| --- | --- | --- |
| `Full` | 0 | The indicator spans the whole selected tab item. |
| `Content` | 1 | The indicator spans the header of the selected tab item; when the header cannot be found or has no size, it spans the whole item. |
| `Fixed` | 2 | The indicator has the length of IndicatorFixedLength and is centered on the header of the selected tab item; when the header cannot be found or has no size, it is centered on the whole item. |

### SizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset, between the large and the small one. |
| `Small` | 2 | The small preset. |

### Dock

| Member | Value | Summary |
| --- | --- | --- |
| `Left` | 0 |  |
| `Bottom` | 1 |  |
| `Right` | 2 |  |
| `Top` | 3 |  |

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
