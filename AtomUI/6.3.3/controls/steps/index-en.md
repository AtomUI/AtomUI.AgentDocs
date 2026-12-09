# Steps

> Desktop steps control: shows its items as a sequence of steps and marks the progress through them with Current. The form of the steps is chosen with Type and their direction with Orientation. Each item is presented by a StepsItem container, and the appearance values set on the control are forwarded to every step. Activating a step does not change Current: while IsItemClickable is true, the control raises CurrentChangeRequested and the application decides whether to move Current.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `BorderDashArray` | `IReadOnlyList<double>?` |  | Dash pattern of the border that the template draws around the control, as the alternating lengths of dashes and gaps. null, the default, draws the border without dashes. |  |
| `BorderDashOffset` | `double` |  | Position within the dash pattern of BorderDashArray at which the border of the control starts. The default is 0, the start of the pattern. |  |
| `Current` | `int` |  | Number of the step that is in progress. A step is current when Initial plus its zero-based index equals this value, so the value uses the same numbering as Initial. The current step displays Status, the steps before it are Finish and the steps after it are Wait, unless an item overrides this with its own status. The default is 0. A value that matches no step makes no step current. This is the same property as Current: both declarations read and write one value. |  |
| `HorizontalContentAlignment` | `HorizontalAlignment` | HorizontalAlignment.Center | Horizontal placement of the steps inside the control when they do not fill its width: Left, Center, Right, or Stretch to make each step as wide as the control. The default is Center. |  |
| `Initial` | `int` |  | Number of the first step. The step number of an item is this value plus its zero-based index, and Current is compared with that number. The default is 0. This is the same property as Initial: both declarations read and write one value. |  |
| `IsItemClickable` | `bool` |  | Lets the user activate a step with the pointer or the keyboard while true. Activating a step raises CurrentChangeRequested; the control does not change Current itself, so the application sets it in the event handler. The value is forwarded to every step. The default is false. |  |
| `IsMotionEnabled` | `bool` |  | Lets the steps animate their state changes while true; while it is false, a change takes effect at once, without a transition. The value is forwarded to every step. The theme takes it from the EnableMotion token; a value set on the control replaces that, and without either it is false. |  |
| `ItemHeaderForeground` | `IBrush?` |  | Foreground of the title of every step. The value is forwarded to each step and replaces the foreground of its theme. null, the default, leaves the foreground to the theme of the step. |  |
| `ItemRailBackground` | `IBrush?` |  | Background of the connector line of every step. The value is forwarded to each step and replaces the background of its theme. null, the default, leaves the background to the theme of the step. |  |
| `ItemSubHeaderForeground` | `IBrush?` |  | Foreground of the description (the sub-header) of every step. The value is forwarded to each step and replaces the foreground of its theme. null, the default, leaves the foreground to the theme of the step. |  |
| `Offset` | `int` |  | Number of step widths of empty space to leave before the first step. It only applies in the Inline form; the other forms ignore it. A negative value is treated as 0, which is also the default. |  |
| `Orientation` | `Orientation` |  | Direction in which the steps are laid out, Horizontal by default. The value is forwarded to every step and to the panel that arranges them. A change sets the vertical or horizontal pseudo-class and measures the control again. This is the same property as Orientation: both declarations read and write one value. |  |
| `PanelVariant` | `StepsPanelVariant` | StepsPanelVariant.Filled | Fill style of the step panels: filled with the color of their status, or outlined. It only applies in the Panel form; the other forms ignore it. The value is forwarded to every step, and a change refreshes the realized items, so that their step containers are prepared again. The default is Filled. |  |
| `Percent` | `double?` |  | Progress of the current step in percent, from 0 to 100, or null to show no progress. The value is forwarded to every step, but only the current step displays it, as an arc in the indicator while its status is Process and the item has no icon, in the Default and Navigation forms. A value outside 0 to 100 is clamped to that range; a value that is NaN or infinite becomes null. |  |
| `SizeType` | `SizeType` |  | Preset size of the steps: Large, Middle or Small. The theme derives the size of the indicator and the layout of a step from it. The value is forwarded to every step. It does not inherit and the default is Middle. |  |
| `Status` | `StepsStatus` |  | Status displayed by the current step when the item does not set its own Status. It applies to the current step only; the other steps are finished or waiting by their position. The default is Process. This is the same property as Status: both declarations read and write one value. |  |
| `TitlePlacement` | `Orientation` | Orientation.Horizontal | Placement of the title and the description of a step in relation to its indicator: beside the indicator, or below it, so that the indicator stands above the title. The value is forwarded to every step and to the panel that arranges them. The default is Horizontal. |  |
| `Type` | `StepsType` |  | Form of the steps, for example a numbered indicator with a connector, a dot or arrow-shaped panels. The value is forwarded to every step and to the panel that arranges them. A change refreshes the realized items, so that their step containers are prepared again for the new form. The default is Default. |  |

### Events

| Event | Arguments | Cancelable | Summary |
| --- | --- | --- | --- |
| `CurrentChangeRequested` | `StepsCurrentChangeRequestedEventArgs` | No | Raised when the user activates a step with the pointer or the keyboard while IsItemClickable is true. The event data carries the number of the activated step. The control does not change Current: the handler decides whether to assign that number to Current. No event is raised for the current step, or while the control or the step is disabled. |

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

### StepsPanelVariant

| Member | Value | Summary |
| --- | --- | --- |
| `Filled` | 0 | Each panel is filled with the color of its status; the current panel uses the active status colors. |
| `Outlined` | 1 | Each panel keeps the container background and is outlined in the color of its status; the current panel has a tinted background. |

### StepsType

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | Standard step: an indicator with the step number or the custom icon before or above the title, and a connector line to the next step. |
| `Dot` | 1 | Step with a small solid dot in place of the numbered indicator. |
| `OutlineDot` | 2 | Step with a hollow dot, drawn as an outline, in place of the numbered indicator. |
| `Navigation` | 3 | Navigation step: an arrow replaces the connector to the next step, and a bar marks the current step. |
| `Inline` | 4 | Compact step with a small dot indicator and a small title. The description is not shown in the step but in a tooltip. |
| `Panel` | 5 | Steps as adjoining arrow-shaped panels: the panel itself shows the status, without a separate indicator or connector. PanelVariant selects their fill style. |

### HorizontalAlignment

| Member | Value | Summary |
| --- | --- | --- |
| `Stretch` | 0 | The control stretches to fill the width of the parent control. |
| `Left` | 1 | The control aligns itself to the left of the parent control. |
| `Center` | 2 | The control centers itself in the parent control. |
| `Right` | 3 | The control aligns itself to the right of the parent control. |

### Orientation

| Member | Value | Summary |
| --- | --- | --- |
| `Horizontal` | 0 | Horizontal orientation. |
| `Vertical` | 1 | Vertical orientation. |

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

### StepsStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Wait` | 0 | The step has not started yet. The steps control gives this status to the steps after the current one. |
| `Process` | 1 | The step is in progress. The steps control gives this status to the current step by default. |
| `Finish` | 2 | The step is done. The steps control gives this status to the steps before the current one. |
| `Error` | 3 | The step failed. The current step gets this status when the status of the steps control is set to it. |

### SizeType

| Member | Value | Summary |
| --- | --- | --- |
| `Large` | 0 | The large preset. |
| `Middle` | 1 | The middle preset, between the large and the small one. |
| `Small` | 2 | The small preset. |

## Theming and Styling

### Pseudo-classes

- `:disabled` 
- `:empty` 
- `:focus` 
- `:focus-visible` 
- `:focus-within` 
- `:horizontal` The :horizontal pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is horizontal.
- `:pointerover` 
- `:singleitem` 
- `:vertical` The :vertical pseudo-class, set by Slider, SliderTrack and Steps while their Orientation is vertical.

### Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.StepsItemStyle | T:AtomUI.Desktop.Controls.StepsItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.StepsItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.StepsItemIconStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemRail` | semantic-item-rail | T:AtomUI.Theme.Styling.StepsItemRailStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSection` | semantic-item-section | T:AtomUI.Theme.Styling.StepsItemSectionStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSubtitle` | semantic-item-subtitle | T:AtomUI.Theme.Styling.StepsItemSubtitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.StepsItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemWrapper` | semantic-item-wrapper | T:AtomUI.Theme.Styling.StepsItemWrapperStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
