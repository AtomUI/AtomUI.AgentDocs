# TreeTransfer

> A transfer whose items are tree nodes. The source panel is the SourceView tree view; the target panel lists the nodes whose keys are in TargetKeys and pass the target filter.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Import

- NuGet package: `AtomUI.Desktop.Controls`
- C#: `AtomUI.Desktop.Controls`
- AXAML: `https://atomui.net` (`atom`)

## API

### Properties

| Property | Type | Default | Summary | Version |
| --- | --- | --- | --- | --- |
| `SourceView` | `ITransferTreeView?` |  | The tree view that lists the source items. The default is null; when the value is still null after the control template is applied, a new TransferTreeView is created for it. The view masks the items whose keys are in TargetKeys; the mask is applied when the view is set and when the source panel is rebuilt. |  |

### Inherited members

- Inherited from `AbstractTransfer`: `Filter`, `FilterPlaceholderText`, `FilterValueSelector`, `IsFilterEnabled`, `IsMotionEnabled`, `IsOneWay`, `IsShowSearch`, `IsShowSelectAll`, `IsStretchView`, `ItemTemplate`, `ItemsSource`, `ListHeight`, `ListWidth`, `SelectedKeys`, `SelectionsIcon`, `SizeType`, `SourceTitle`, `SourceTitleTemplate`, `SourceViewFooter`, `SourceViewFooterTemplate`, `Status`, `TargetKeys`, `TargetTitle`, `TargetTitleTemplate`, `TargetViewFooter`, `TargetViewFooterTemplate`, `ToSourceButtonText`, `ToSourceTransferIcon`, `ToTargetButtonText`, `ToTargetTransferIcon`, `SelectionChanged`
- Inherited from `Animatable 12.2.1`: `Transitions`
- Inherited from `Control 12.2.1`: `ContextFlyout`, `ContextMenu`, `FocusAdorner`, `Tag`, `Loaded`, `RequestBringIntoView`, `SizeChanged`, `Unloaded`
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

### InputControlStatus

| Member | Value | Summary |
| --- | --- | --- |
| `Default` | 0 | The frame is painted without a validation state. |
| `Warning` | 1 | The frame is painted in the warning colors. |
| `Error` | 2 | The frame is painted in the error colors. |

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
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.TreeTransferActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 | single |  |  |  |  | `6.2.0` |
| `body` | semantic-body | T:AtomUI.Theme.Styling.TreeTransferBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.TreeTransferFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.TreeTransferHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeTransferItemStyle | T:AtomUI.Desktop.Controls.TransferTreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.TreeTransferListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `source.body` | semantic-body | T:AtomUI.Theme.Styling.TreeTransferSourceBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `source.footer` | semantic-footer | T:AtomUI.Theme.Styling.TreeTransferSourceFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `source.header` | semantic-header | T:AtomUI.Theme.Styling.TreeTransferSourceHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `source.item` | semantic-source-item | T:AtomUI.Theme.Styling.TreeTransferSourceItemStyle | T:AtomUI.Desktop.Controls.TransferTreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `source.list` | semantic-list | T:AtomUI.Theme.Styling.TreeTransferSourceListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `source.section` | semantic-source | T:AtomUI.Theme.Styling.TreeTransferSourceSectionStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | single |  |  |  |  | `6.2.0` |
| `source.title` | semantic-title | T:AtomUI.Theme.Styling.TreeTransferSourceTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.body` | semantic-body | T:AtomUI.Theme.Styling.TreeTransferTargetBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.footer` | semantic-footer | T:AtomUI.Theme.Styling.TreeTransferTargetFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `target.header` | semantic-header | T:AtomUI.Theme.Styling.TreeTransferTargetHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `target.item` | semantic-target-item | T:AtomUI.Theme.Styling.TreeTransferTargetItemStyle | T:AtomUI.Desktop.Controls.TransferListItem | multiple |  |  | ✓ |  | `6.2.0` |
| `target.list` | semantic-list | T:AtomUI.Theme.Styling.TreeTransferTargetListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.section` | semantic-target | T:AtomUI.Theme.Styling.TreeTransferTargetSectionStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | single |  |  |  |  | `6.2.0` |
| `target.title` | semantic-title | T:AtomUI.Theme.Styling.TreeTransferTargetTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.TreeTransferTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

### Customization boundary

[Semantic structure](./semantic-en.md)
