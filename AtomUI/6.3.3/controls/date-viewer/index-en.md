# DateViewer

> A single calendar panel that shows a grid of days, months, quarters or years and stores the pick in Value: a date, a week, a month, a quarter or a year, as SelectionUnit selects. When Calendar embeds the panel, navigation and picks are forwarded to it and the footer with the Today button is hidden.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `CellTemplate` | `IDataTemplate?` |  | A template for extra content shown below the date in every cell. Its data context is the DateViewerCellContext of the cell, which exposes the cell state. null, the default, shows the date alone. |  |
| `DisabledDate` | `Func<DateTime, bool>?` |  | A predicate that receives the date of a cell and returns true to disable the cell. It applies in addition to MinDate and MaxDate. null, the default, disables nothing. |  |
| `DisplayDate` | `DateTime` |  | The date that anchors the shown panel: a day of the shown month on a date panel, of the shown year on a month or quarter panel, and of the shown decade on a year panel. Paging, drilling into a cell and a pick move it. It starts at today, and bindings to it default to TwoWay. |  |
| `FirstDayOfWeek` | `DayOfWeek?` |  | The weekday that starts each week row of the date panel. null, the default, uses the first day of the week of the current culture. |  |
| `FocusedValue` | `DateTime?` |  | The date of the cell that keyboard navigation is positioned on. It follows keyboard navigation and starts at Value, or at DisplayDate when nothing is selected. |  |
| `FullCellTemplate` | `IDataTemplate?` |  | A template that replaces the whole content of every cell. It takes precedence over CellTemplate. null, the default, shows the default cell: the date and, when CellTemplate is set, its content. |  |
| `HeaderTemplate` | `IDataTemplate?` |  | A template for custom header content. It replaces the default navigation of the panel while it is set. Its data context is a DateViewerHeaderContext, which exposes the state and the navigation of the panel. null, the default, shows the default navigation. |  |
| `HoveredValue` | `DateTime?` |  | The date of the cell under the pointer, or null while no cell is hovered. |  |
| `MaxDate` | `DateTime?` |  | The latest date a cell may show; the boundary date itself is not disabled. Later cells are disabled, and the panel cannot be navigated to a period after the one that contains it. null, the default, leaves the range open at this side. |  |
| `MinDate` | `DateTime?` |  | The earliest date a cell may show; the boundary date itself is not disabled. Earlier cells are disabled, and the panel cannot be navigated to a period before the one that contains it. null, the default, leaves the range open at this side. |  |
| `PanelKind` | `DateViewerPanelKind` |  | The kind of grid the panel shows, as a DateViewerPanelKind value. Navigation inside the panel changes it, and a change of SelectionUnit resets it to the panel on which picks select. |  |
| `Presentation` | `DateViewerPresentation` |  | How the cells of the panel are laid out. Compact, the default, keeps fixed-size cells in a panel of fixed width, as in a calendar. Content leaves room for cell content and lets the panel stretch to the width it is given. |  |
| `SelectionUnit` | `DateViewerSelectionUnit` |  | What a pick selects: a date, a week, a month, a quarter or a year. It also decides the panel on which a pick selects: Date and Week select on the date panel, and each other unit selects on the panel of its own kind. A change of the unit resets PanelKind to that panel. The default is Date, the only unit that shows the default footer; its Today button is enabled only while today is not excluded by MinDate, MaxDate or DisabledDate. |  |
| `ShowHeader` | `bool` | true | Shows the header above the panel, whether it shows the default navigation or the content of HeaderTemplate. The default is true. |  |
| `ShowWeek` | `bool` |  | Shows a column of week numbers in front of the date panel. The default is false. |  |
| `Value` | `DateTime?` |  | The selected date, normalized for SelectionUnit, or null when nothing is selected, which is the default. A pick in the panel writes it. Bindings to it default to TwoWay with data validation enabled. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `HoveredValueChanged` | `DateViewerHoveredValueChangedEventArgs` | No | Raised when the date under the pointer changes. The event argument carries the new date, or null when no cell is hovered. |
| `PanelChanged` | `DateViewerPanelChangedEventArgs` | No | Raised after the panel moved to another period or another kind, once DisplayDate and PanelKind are updated. Paging and picks that move the panel do so; a change of SelectionUnit that resets the kind does not raise it. |
| `Selected` | `DateViewerSelectedEventArgs` | No | Raised after a pick that produces a selection, also when the value stays the same. ValueChanged is raised first when the value did change. |
| `ValueChanged` | `DateViewerValueChangedEventArgs` | No | Raised after a pick changed Value: the new value is committed. A pick that results in the same value, and an assignment to Value, do not raise it. |

### Inherited members

- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
- Inherited from `TemplatedControl 12.2.1`: `Background`, `BackgroundSizing`, `BorderBrush`, `BorderThickness`, `CornerRadius`, `FontFamily`, `FontFeatures`, `FontSize`, `FontStretch`, `FontStyle`, `FontVariations`, `FontWeight`, `Foreground`, `IsTemplateFocusTarget`, `LetterSpacing`, `Padding`, `Template`, `TemplateApplied`
- Inherited from `InputElement 12.2.1`: `Cursor`, `Focusable`, `IsEffectivelyEnabled`, `IsEnabled`, `IsFocused`, `IsHitTestVisible`, `IsHoldWithMouseEnabled`, `IsHoldingEnabled`, `IsKeyboardFocusWithin`, `IsPointerOver`, `IsTabStop`, `TabIndex`, `ContextCanceled`, `ContextRequested`, `DoubleTapped`, `GettingFocus`, `GotFocus`, `Holding`, `KeyDown`, `KeyUp`, `LosingFocus`, `LostFocus`, `Pinch`, `PinchEnded`, `PointerCaptureLost`, `PointerEntered`, `PointerExited`, `PointerMoved`, `PointerPressed`, `PointerReleased`, `PointerTouchPadGestureMagnify`, `PointerTouchPadGestureRotate`, `PointerTouchPadGestureSwipe`, `PointerWheelChanged`, `PullGesture`, `PullGestureEnded`, `RightTapped`, `ScrollGesture`, `ScrollGestureEnded`, `ScrollGestureInertiaStarting`, `SwipeGesture`, `SwipeGestureEnded`, `Tapped`, `TextInput`, `TextInputMethodClientRequested`
- Inherited from `Layoutable 12.2.1`: `DesiredSize`, `Height`, `HorizontalAlignment`, `Margin`, `MaxHeight`, `MaxWidth`, `MinHeight`, `MinWidth`, `UseLayoutRounding`, `VerticalAlignment`, `Width`
- Inherited from `StyledElement 12.2.1`: `DataContext`, `Name`, `Parent`, `TemplatedParent`, `Theme`
- Inherited from `Visual 12.2.1`: `BackdropEffect`, `BackdropEffectBoundsSource`, `BackdropEffectCache`, `Bounds`, `CacheMode`, `Clip`, `ClipToBounds`, `Effect`, `FlowDirection`, `HasMirrorTransform`, `IsVisible`, `Opacity`, `OpacityMask`, `RenderTransform`, `RenderTransformOrigin`, `VisualParent`, `ZIndex`

## Enums

### DateViewerPresentation

| Member | Value | Summary |
| --- | --- | --- |
| `Compact` | 0 | Cells of a fixed size in a panel of fixed width, as in a calendar. This is the default. |
| `Content` | 1 | Cells that leave room for the cell content: the date value moves to the top right corner, the cell is at least ContentCellMinHeight high and draws a line in the split color along its top edge. The panel has no fixed width, so the viewer stretches to the width it is given. |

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

### DateViewerPanelKind

| Member | Value | Summary |
| --- | --- | --- |
| `Date` | 0 | A month of days in a calendar grid. A column of week numbers is added in front when week numbers are shown. |
| `Month` | 1 | The twelve months of one year. |
| `Quarter` | 2 | The four quarters of one year. |
| `Year` | 3 | Twelve year cells around one decade: the year before it, its ten years and the year after it. The two outer years are outside the current view. |

### DateViewerSelectionUnit

| Member | Value | Summary |
| --- | --- | --- |
| `Date` | 0 | One calendar day. |
| `Week` | 1 | The seven-day week that contains the chosen day, counted from the first day of the week that the panel uses. |
| `Month` | 2 | The calendar month that contains the chosen day. |
| `Quarter` | 3 | The calendar quarter that contains the chosen day, starting in January, April, July or October. |
| `Year` | 4 | The calendar year that contains the chosen day. |

### DayOfWeek

| Member | Value | Summary |
| --- | --- | --- |
| `Sunday` | 0 | Indicates Sunday. |
| `Monday` | 1 | Indicates Monday. |
| `Tuesday` | 2 | Indicates Tuesday. |
| `Wednesday` | 3 | Indicates Wednesday. |
| `Thursday` | 4 | Indicates Thursday. |
| `Friday` | 5 | Indicates Friday. |
| `Saturday` | 6 | Indicates Saturday. |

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
| `body` | semantic-body | T:AtomUI.Theme.Styling.DateViewerBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.2` |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.DateViewerCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `cellContent` | semantic-cell-content | T:AtomUI.Theme.Styling.DateViewerCellContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DateViewerContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DateViewerFooterStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 | optional |  |  |  |  | `6.2.2` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DateViewerHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | optional |  |  |  |  | `6.2.2` |

### Customization boundary

[Semantic structure](./semantic-en.md)
