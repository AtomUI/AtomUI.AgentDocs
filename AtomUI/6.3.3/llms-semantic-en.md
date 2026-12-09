# AtomUI 6.3.3

> An Avalonia UI framework with reusable controls, design tokens, and multiple design languages.

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/alert/semantic-en.md

# Alert Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.AlertActionsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.AlertCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.AlertDescriptionStyle | T:Avalonia.Controls.Label@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.AlertIconStyle | T:AtomUI.Controls.Icon@6.3.3 | multiple |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.AlertSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.AlertTitleStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Alert}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.DockPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Icons.AntDesign.CheckCircleFilled@6.3.3` `SuccessIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.InfoCircleFilled@6.3.3` `InfoIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.ExclamationCircleFilled@6.3.3` `WarningIcon` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.CloseCircleFilled@6.3.3` `ErrorIcon` (internal-observable)
    - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseBtn` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraActionPresenter` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:Avalonia.Controls.Label@12.2.1` `MessageLabel` (internal-observable)
      - `T:AtomUI.Desktop.Controls.MarqueeLabel` `MarqueeLabel` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `DescriptionLabel` (internal-observable)

Source: ./controls/arrow-decorated-box/semantic-en.md

# ArrowDecoratedBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.ArrowDecoratedBox`

- `T:Avalonia.Controls.DockPanel@12.2.1` `ContentLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `ArrowPositionLayout` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_ArrowIndicatorLayout` (internal-observable)
      - `T:AtomUI.Controls.ArrowIndicator@6.3.3` `PART_ArrowIndicator` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentDecorator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ArrowIndicator` | `T:AtomUI.Controls.ArrowIndicator@6.3.3` | internal-observable |
| `PART_ArrowIndicatorLayout` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
| `PART_ContentDecorator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/arrow-indicator/semantic-en.md

# ArrowIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/async-image/semantic-en.md

# AsyncImage Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:AsyncImage}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Image@12.2.1` `PART_ImagePresenter` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_LoadingPresenter` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ErrorPresenter` (internal-observable)

Source: ./controls/auto-complete/semantic-en.md

# AutoComplete Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.AutoCompleteClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.AutoCompleteContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.AutoCompleteInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.AutoCompletePlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.AutoCompletePopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.AutoCompletePopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.AutoCompletePopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.AutoCompletePrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:AutoComplete}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AutoCompleteLineEditBox` `{x:Static atom:AutoCompleteThemeConstants.TextBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `{x:Static atom:AutoCompleteThemeConstants.PopupPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `{x:Static atom:AutoCompleteThemeConstants.CandidateListPart}` (internal-observable)

Source: ./controls/auto-complete-search-edit/semantic-en.md

# AutoCompleteSearchEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.AutoCompleteSearchEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.AutoCompleteSearchEditContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.AutoCompleteSearchEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.AutoCompleteSearchEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:AutoCompleteSearchEdit}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AutoCompleteSearchEditBox` `{x:Static atom:AutoCompleteThemeConstants.TextBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `{x:Static atom:AutoCompleteThemeConstants.PopupPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `{x:Static atom:AutoCompleteThemeConstants.CandidateListPart}` (internal-observable)

Source: ./controls/auto-complete-text-area/semantic-en.md

# AutoCompleteTextArea Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.AutoCompleteTextAreaClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.AutoCompleteTextAreaContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-textarea | T:AtomUI.Theme.Styling.AutoCompleteTextAreaInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.AutoCompleteTextAreaPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.AutoCompleteTextAreaPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.AutoCompleteTextAreaPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.AutoCompleteTextAreaPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.AutoCompleteTextAreaPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:AutoCompleteTextArea}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AutoCompleteTextAreaBox` `{x:Static atom:AutoCompleteThemeConstants.TextBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `{x:Static atom:AutoCompleteThemeConstants.PopupPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `{x:Static atom:AutoCompleteThemeConstants.CandidateListPart}` (internal-observable)

Source: ./controls/avatar/semantic-en.md

# Avatar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Avatar}`

- `T:Avalonia.Controls.Panel@12.2.1` `RootLayout` (internal-observable)
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder` `Frame` (internal-observable)
  - `T:AtomUI.Controls.IconPresenter` `IconPresenter` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1`
    - `T:Avalonia.Controls.Image@12.2.1` `ImagePresenter` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1`
    - `T:Avalonia.Controls.Viewbox@12.2.1`
      - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_TextPresenter` | `T:Avalonia.Controls.TextBlock@12.2.1` | internal-observable |

Source: ./controls/avatar-group/semantic-en.md

# AvatarGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/back-top-float-button/semantic-en.md

# BackTopFloatButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.BackTopFloatButtonContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.BackTopFloatButtonIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_BadgeLayout` | `T:Avalonia.Controls.Canvas@12.2.1` | internal-observable |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/back-top-float-button-host/semantic-en.md

# BackTopFloatButtonHost Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/base-nav-menu-item-header/semantic-en.md

# BaseNavMenuItemHeader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/base-tab-control/semantic-en.md

# BaseTabControl Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedContentHost` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/border-beam/semantic-en.md

# BorderBeam Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:BorderBeam}`

- `T:Avalonia.Controls.Grid@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)
  - `T:AtomUI.Desktop.Controls.BorderBeamPresenter` `PART_BeamPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/breadcrumb/semantic-en.md

# Breadcrumb Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.BreadcrumbItemStyle | T:AtomUI.Desktop.Controls.BreadcrumbItem | multiple |  |  | ✓ |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.BreadcrumbSeparatorStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Breadcrumb}`

- `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1`

Source: ./controls/breadcrumb-item/semantic-en.md

# BreadcrumbItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:BreadcrumbItem}`

- `T:Avalonia.Controls.Border@12.2.1` `ContentInfoFrame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/button/semantic-en.md

# Button Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ButtonContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ButtonIconStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/button-spinner/semantic-en.md

# ButtonSpinner Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.ButtonSpinnerActionsStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ButtonSpinnerContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `decreaseButton` | semantic-decrease-button | T:AtomUI.Theme.Styling.ButtonSpinnerDecreaseButtonStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `increaseButton` | semantic-increase-button | T:AtomUI.Theme.Styling.ButtonSpinnerIncreaseButtonStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `innerLeftContent` | semantic-inner-left-content | T:AtomUI.Theme.Styling.ButtonSpinnerInnerLeftContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `innerRightContent` | semantic-inner-right-content | T:AtomUI.Theme.Styling.ButtonSpinnerInnerRightContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ButtonSpinner}`

- `T:AtomUI.Desktop.Controls.ButtonSpinnerDecoratedBox` `PART_DecoratedBox` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/calendar/semantic-en.md

# Calendar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CalendarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.CalendarContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CalendarHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `item` | semantic-cell | T:AtomUI.Theme.Styling.CalendarItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-cell-content | T:AtomUI.Theme.Styling.CalendarItemContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.Calendar`

- `T:Avalonia.Controls.Border@12.2.1` `PART_Root` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.ContentControl@12.2.1` `PART_HeaderPresenter` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarHeader` `PART_DefaultHeader` (internal-observable)
        - `T:Avalonia.Controls.ContentControl@12.2.1` `PART_CustomHeader` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_BodyPresenter` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.Grid@12.2.1`
        - `T:AtomUI.Desktop.Controls.DateViewer` `PART_DateViewer` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` `PART_RangeBarPanel` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_DateViewer` | `T:AtomUI.Desktop.Controls.DateViewer` | internal-observable |
| `PART_RangeBarPanel` | `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` | internal-observable |

Source: ./controls/card/semantic-en.md

# Card Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.CardActionsStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CardBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.CardCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.CardExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CardHeaderStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CardTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Card}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `HeaderFrame` (internal-observable)
      - `T:Avalonia.Controls.DockPanel@12.2.1`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderExtra` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TitlePresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CardActionPanel` `PART_ActionPanel` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `CoverFrame` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CoverContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `CardContent` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1` `PART_LoadingHost` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/card-action-button/semantic-en.md

# CardActionButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/card-grid-content/semantic-en.md

# CardGridContent Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CardGridContent}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Canvas@12.2.1`
      - `T:Avalonia.Controls.Shapes.Path@12.2.1`

Source: ./controls/card-grid-item/semantic-en.md

# CardGridItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CardGridItem}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `HoverFrame` (internal-observable)
  - `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/card-meta-content/semantic-en.md

# CardMetaContent Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `avatar` | semantic-avatar | T:AtomUI.Theme.Styling.CardMetaContentAvatarStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.CardMetaContentDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.CardMetaContentSectionStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CardMetaContentTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:CardMetaContent}`

- `T:Avalonia.Controls.DockPanel@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `AvatarContentPresenter` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TitleContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `DescriptionContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/card-tab-control/semantic-en.md

# CardTabControl Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `add` | semantic-add | T:AtomUI.Theme.Styling.CardTabControlAddStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.CardTabControlContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CardTabControlHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CardTabControlItemStyle | T:AtomUI.Desktop.Controls.TabItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:CardTabControl}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_AlignWrapper` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
        - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TabsContainerPanel` `PART_TabsContainer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedContentHost` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/card-tab-strip/semantic-en.md

# CardTabStrip Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `add` | semantic-add | T:AtomUI.Theme.Styling.CardTabStripAddStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CardTabStripItemStyle | T:AtomUI.Desktop.Controls.TabStripItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:CardTabStrip}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `AlignWrapper` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
        - `T:AtomUI.Desktop.Controls.TabsContainerPanel` `PART_TabsContainer` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/card-tabs-content/semantic-en.md

# CardTabsContent Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CardTabsContent}`

- `T:AtomUI.Desktop.Controls.TabControl` `PART_TabControl` (internal-observable)

Source: ./controls/carousel/semantic-en.md

# Carousel Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Carousel}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `PART_ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
  - `T:AtomUI.Desktop.Controls.CarouselNavButton` `PART_PreviousButton` (internal-observable)
  - `T:AtomUI.Desktop.Controls.CarouselNavButton` `PART_NextButton` (internal-observable)
  - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PaginationLayoutTransform` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CarouselPagination` `PART_Pagination` (internal-observable)

Source: ./controls/carousel-nav-button/semantic-en.md

# CarouselNavButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/carousel-page/semantic-en.md

# CarouselPage Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CarouselPage}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/cascader/semantic-en.md

# Cascader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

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

## Abstract template

`{x:Type atom:Cascader}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.CascaderAddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `PlaceholderText` (internal-observable)
      - `T:Avalonia.Controls.TextBlock@12.2.1` `SingleSelectResultPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectFilterTextBox` `PART_SingleFilterInput` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectTagAwareTextBox` `SelectedOptionsBox` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.CascaderView` `PART_CascaderView` (internal-observable)

Source: ./controls/cascader-view/semantic-en.md

# CascaderView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.CascaderView`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ScrollViewer`
        - `T:AtomUI.Desktop.Controls.CascaderViewFrame`
          - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ItemsPanel` (internal-observable)
            - `T:AtomUI.Desktop.Controls.CascaderViewLevelList` `PART_RootLevelList` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CascaderViewFilterList` `PART_FilterList` (internal-observable)

Source: ./controls/cascader-view-item/semantic-en.md

# CascaderViewItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.CascaderViewItem`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `ItemsLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `Indicator` (internal-observable)
      - `T:AtomUI.Desktop.Controls.CheckBox` `ToggleCheckbox` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconTemplatePresenter@6.3.3` `ExpandIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconTemplatePresenter@6.3.3` `LoadingIconPresenter` (internal-observable)

Source: ./controls/check-box/semantic-en.md

# CheckBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.CheckBoxIconStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.CheckBoxLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:CheckBox}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.CheckBoxIndicator@6.3.3` `Indicator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/check-box-group/semantic-en.md

# CheckBoxGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CheckBoxGroup}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.CheckBoxItemsControl` `PART_CheckBoxItems` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CheckBoxItems` | `T:Avalonia.Controls.Primitives.SelectingItemsControl@12.2.1` | internal-observable |

Source: ./controls/checkable-tag/semantic-en.md

# CheckableTag Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.CheckableTag`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `FocusVisual` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/checkable-tag-group/semantic-en.md

# CheckableTagGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.CheckableTagGroupItemStyle | T:AtomUI.Desktop.Controls.CheckableTag | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:CheckableTagGroup}`

- `T:AtomUI.Desktop.Controls.CheckableTagItemsControl` `PART_CheckableTagItems` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CheckableTagItems` | `T:Avalonia.Controls.Primitives.SelectingItemsControl@12.2.1` | internal-observable |

Source: ./controls/circle-progress/semantic-en.md

# CircleProgress Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CircleProgressBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.CircleProgressIndicatorStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.CircleProgressRailStyle | T:Avalonia.Controls.Shapes.Shape@12.2.1 |  |  |  |  |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.CircleProgressTrackStyle | T:Avalonia.Controls.Shapes.Shape@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:CircleProgress}`

- `T:AtomUI.Controls.Commons.CircleProgressPanel@6.3.3`
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressRail` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressTrack` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressSuccess` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1` `PART_ProgressIndicator` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_LayoutTransformControl` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `PART_PercentageLabel` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ExceptionCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_SuccessCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.Commons.ProgressInfoPresenter@6.3.3` `PART_ProgressInfoContentPresenter` (internal-observable)

Source: ./controls/col/semantic-en.md

# Col Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/collapse/semantic-en.md

# Collapse Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.CollapseBodyStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.CollapseHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.CollapseIconStyle | T:AtomUI.Desktop.Controls.IconButton | multiple |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.CollapseTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Collapse}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |

Source: ./controls/collapse-item/semantic-en.md

# CollapseItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CollapseItem}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_MainLayout` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_HeaderDecorator` (internal-observable)
      - `T:Avalonia.Controls.Grid@12.2.1`
        - `T:AtomUI.Desktop.Controls.IconButton` `PART_ExpandButton` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_HeaderPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_AddOnContentPresenter` (internal-observable)
    - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `PART_ContentViewport` (internal-observable)
      - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_ContentFrame` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/color-picker/semantic-en.md

# ColorPicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ColorPickerBodyStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ColorPickerContentStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.ColorPickerDescriptionStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ColorPickerPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ColorPicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_TriggerContent` (internal-observable)
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ColorIndicator` (internal-observable)
      - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_ColorText` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup@6.3.3` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPopupRootFrame`
      - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox@6.3.3`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/color-picker-view/semantic-en.md

# ColorPickerView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:ColorPickerView}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_LayoutRoot` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPaletteGroup` `PART_PaletteGroup` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Separator` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ClearColor` (internal-observable)
      - `T:AtomUI.Desktop.Controls.GradientColorSlider` `PART_GradientColorSlider` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ColorPickerContainer` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorSpectrum` `ColorSpectrum` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1`
          - `T:AtomUI.Desktop.Controls.ColorBlock` `ColorPreview` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1` `SliderContainer` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumThirdComponentSlider` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumAlphaSlider` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorPickerInput` `PART_ColorInput` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ConfirmationFooter` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_CancelButton` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_ConfirmButton` (internal-observable)

Source: ./controls/combo-box/semantic-en.md

# ComboBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.ComboBoxClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.14` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ComboBoxContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `frame` | semantic-frame | T:AtomUI.Theme.Styling.ComboBoxFrameStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ComboBoxIndicatorStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.ComboBoxInputStyle | T:Avalonia.Controls.TextBox@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.ComboBoxPlaceholderStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.empty` | semantic-popup-empty | T:AtomUI.Theme.Styling.ComboBoxPopupEmptyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.ComboBoxPopupListStyle | T:Avalonia.Controls.ScrollViewer@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.ComboBoxPopupListItemStyle | T:AtomUI.Desktop.Controls.ComboBoxItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ComboBoxPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.ComboBoxPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.ComboBoxSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ComboBox}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `PlaceholderText` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SelectedContentPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.ComboBoxTextBox` `PART_EditableTextBox` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.ScrollViewer`
          - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
        - `T:Avalonia.Controls.Border@12.2.1` `PART_EmptyIndicator` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1`
            - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
            - `T:AtomUI.Desktop.Controls.Empty`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_EditableTextBox` | `T:Avalonia.Controls.TextBox@12.2.1` | internal-observable |
| `PART_Popup` | `T:Avalonia.Controls.Primitives.Popup@12.2.1` | internal-observable |

Source: ./controls/combo-box-item/semantic-en.md

# ComboBoxItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:ComboBoxItem}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/compact-space/semantic-en.md

# CompactSpace Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CompactSpace}`

- `T:Avalonia.Controls.Grid@12.2.1` `PART_ContentLayout` (internal-observable)

Source: ./controls/compact-space-add-on/semantic-en.md

# CompactSpaceAddOn Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:CompactSpaceAddOn}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

Source: ./controls/compact-space-aware-auto-complete/semantic-en.md

# CompactSpaceAwareAutoComplete Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/compact-space-filler/semantic-en.md

# CompactSpaceFiller Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/context-menu/semantic-en.md

# ContextMenu Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:ContextMenu}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.MenuPopupScrollHost`
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/count-badge/semantic-en.md

# CountBadge Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.CountBadgeIndicatorStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

Source: ./controls/dashboard-progress/semantic-en.md

# DashboardProgress Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.DashboardProgressBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.DashboardProgressIndicatorStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.DashboardProgressRailStyle | T:Avalonia.Controls.Shapes.Shape@12.2.1 |  |  |  |  |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.DashboardProgressTrackStyle | T:Avalonia.Controls.Shapes.Shape@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:DashboardProgress}`

- `T:AtomUI.Controls.Commons.CircleProgressPanel@6.3.3`
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressRail` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressTrack` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_ProgressSuccess` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1` `PART_ProgressIndicator` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_LayoutTransformControl` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `PART_PercentageLabel` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ExceptionCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_SuccessCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.Commons.ProgressInfoPresenter@6.3.3` `PART_ProgressInfoContentPresenter` (internal-observable)

Source: ./controls/data-grid/semantic-en.md

# DataGrid Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body.cell` | semantic-body-cell | T:AtomUI.Theme.Styling.DataGridBodyCellStyle | T:AtomUI.Desktop.Controls.DataGridCell | multiple |  |  | ✓ |  | `6.2.0` |
| `body.row` | semantic-body-row | T:AtomUI.Theme.Styling.DataGridBodyRowStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `body.wrapper` | semantic-body-wrapper | T:AtomUI.Theme.Styling.DataGridBodyWrapperStyle | T:AtomUI.Desktop.Controls.DataGridRowsPresenter |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DataGridContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  |  |  |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DataGridFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header.cell` | semantic-header-cell | T:AtomUI.Theme.Styling.DataGridHeaderCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `header.wrapper` | semantic-header-wrapper | T:AtomUI.Theme.Styling.DataGridHeaderWrapperStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `pagination.item` | semantic-item | T:AtomUI.Theme.Styling.DataGridPaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `pagination.root` | semantic-pagination-root | T:AtomUI.Theme.Styling.DataGridPaginationRootStyle | T:AtomUI.Desktop.Controls.Pagination@6.3.3 | multiple |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.DataGridSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DataGridTitleStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.DataGrid`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `FrameContentClip` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Spin@6.3.3`
      - `T:Avalonia.Controls.DockPanel@12.2.1` `GridContent` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1` `{x:Static atom:DataGridThemeConstants.TopPaginationPanelPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `{x:Static atom:DataGridThemeConstants.TopPaginationExtraContentPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Pagination@6.3.3` `{x:Static atom:DataGridThemeConstants.TopPaginationPart}` (internal-observable)
        - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `TitleFrame` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Title` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomPaginationPanelPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomPaginationExtraContentPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Pagination@6.3.3` `{x:Static atom:DataGridThemeConstants.BottomPaginationPart}` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Footer` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1`
          - `T:Avalonia.Controls.Border@12.2.1` `ColumnHeadersPresenterFrame` (internal-observable)
            - `T:Avalonia.Controls.Grid@12.2.1`
              - `T:AtomUI.Desktop.Controls.DataGridTopLeftColumnHeader` `{x:Static atom:DataGridThemeConstants.TopLeftCornerPart}` (internal-observable)
              - `T:Avalonia.Controls.Panel@12.2.1`
                - `T:AtomUI.Desktop.Controls.DataGridColumnHeadersPresenter` `{x:Static atom:DataGridThemeConstants.ColumnHeadersPresenterPart}` (internal-observable)
                - `T:AtomUI.Desktop.Controls.DataGridGroupColumnHeadersPresenter` `{x:Static atom:DataGridThemeConstants.GroupColumnHeadersPresenterPart}` (internal-observable)
          - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `ColumnHeadersAndRowsSeparator` (internal-observable)
          - `T:Avalonia.Controls.Grid@12.2.1`
            - `T:Avalonia.Controls.Panel@12.2.1` `BodyViewport` (internal-observable)
              - `T:AtomUI.Desktop.Controls.DataGridRowsPresenter` `{x:Static atom:DataGridThemeConstants.RowsPresenterPart}` (internal-observable)
              - `T:AtomUI.Desktop.Controls.DataGridRowSeparators` `RowSeparators` (internal-observable)
              - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
            - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridThemeConstants.BottomRightCornerPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ScrollBar@6.3.3` `{x:Static atom:DataGridThemeConstants.VerticalScrollbarPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ScrollBar@6.3.3` `{x:Static atom:DataGridThemeConstants.HorizontalScrollbarPart}` (internal-observable)
            - `T:AtomUI.Desktop.Controls.DataGridColumnDraggingOverIndicator` `{x:Static atom:DataGridThemeConstants.DraggingOverIndicatorPart}` (internal-observable)
          - `T:AtomUI.Desktop.Controls.DataGridFrozenColumnShadow` `FrozenColumnShadow` (internal-observable)
          - `T:Avalonia.Controls.Border@12.2.1` `DisabledVisualElement` (internal-observable)

Source: ./controls/data-grid-cell/semantic-en.md

# DataGridCell Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DataGridCell}`

- `T:Avalonia.Controls.Panel@12.2.1` `RootFrame` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1` `RootLayout` (internal-observable)
      - `T:Avalonia.Controls.Grid@12.2.1` `ContentLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `InvalidVisualElement` (internal-observable)
      - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridCellThemeConstants.RightGridLinePart}` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_RightGridLine` | `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` | internal-observable |

Source: ./controls/data-grid-cells-presenter/semantic-en.md

# DataGridCellsPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/data-grid-column-headers-presenter/semantic-en.md

# DataGridColumnHeadersPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/data-grid-details-presenter/semantic-en.md

# DataGridDetailsPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/data-grid-frozen-grid/semantic-en.md

# DataGridFrozenGrid Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/data-grid-group-column-headers-presenter/semantic-en.md

# DataGridGroupColumnHeadersPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/data-grid-row/semantic-en.md

# DataGridRow Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DataGridRow}`

- `T:Avalonia.Controls.Border@12.2.1` `{x:Static atom:DataGridRowThemeConstants.FramePart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Utils.DataGridFrozenGrid` `{x:Static atom:DataGridRowThemeConstants.RootLayoutPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `RowCellsFrame` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `InvalidVisualElement` (internal-observable)
    - `T:AtomUI.Desktop.Controls.DataGridRowHeader` `{x:Static atom:DataGridRowThemeConstants.RowHeaderPart}` (internal-observable)
    - `T:AtomUI.Desktop.Controls.DataGridCellsPresenter` `{x:Static atom:DataGridRowThemeConstants.CellsPresenterPart}` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `DetailsPresenterFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.DataGridDetailsPresenter` `{x:Static atom:DataGridRowThemeConstants.DetailsPresenterPart}` (internal-observable)
    - `T:AtomUI.Desktop.Controls.DataGridRowSeparator` `{x:Static atom:DataGridRowThemeConstants.BottomGridLinePart}` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridRowThemeConstants.DropBeforeIndicatorPart}` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridRowThemeConstants.DropAfterIndicatorPart}` (internal-observable)

Source: ./controls/data-grid-row-group-header/semantic-en.md

# DataGridRowGroupHeader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DataGridRowGroupHeader}`

- `T:AtomUI.Desktop.Controls.Utils.DataGridFrozenGrid` `RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `{x:Static atom:DataGridRowGroupHeaderThemeConstants.IndentSpacerPart}` (internal-observable)
  - `T:Avalonia.Controls.Primitives.ToggleButton@12.2.1` `{x:Static atom:DataGridRowGroupHeaderThemeConstants.ExpanderButtonPart}` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:AtomUI.Desktop.Controls.TextBlock@6.3.3` `{x:Static atom:DataGridRowGroupHeaderThemeConstants.PropertyNameElementPart}` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock@6.3.3`
    - `T:AtomUI.Desktop.Controls.TextBlock@6.3.3`
  - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `CurrencyVisual` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `FocusVisual` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `FocusVisualPrimary` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `FocusVisualSecondary` (internal-observable)
  - `T:AtomUI.Desktop.Controls.DataGridRowHeader` `RowHeader` (internal-observable)
  - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `BottomGridLine` (internal-observable)

Source: ./controls/data-grid-row-header/semantic-en.md

# DataGridRowHeader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DataGridRowHeader}`

- `T:Avalonia.Controls.Grid@12.2.1` `{x:Static atom:DataGridRowHeaderThemeConstants.RootLayoutPart}` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `RowInvalidVisualElement` (internal-observable)
  - `T:AtomUI.Desktop.Controls.DataGridRowSeparator` `{x:Static atom:DataGridRowHeaderThemeConstants.HorizontalSeparatorPart}` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/data-grid-rows-presenter/semantic-en.md

# DataGridRowsPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/date-picker/semantic-en.md

# DatePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.DatePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.DatePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.body` | semantic-body | T:AtomUI.Theme.Styling.DatePickerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cell` | semantic-cell | T:AtomUI.Theme.Styling.DatePickerPopupCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.DatePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-content | T:AtomUI.Theme.Styling.DatePickerPopupContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.DatePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-header | T:AtomUI.Theme.Styling.DatePickerPopupHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.DatePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.DatePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.DatePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

Source: ./controls/date-viewer/semantic-en.md

# DateViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.DateViewerBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.2` |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.DateViewerCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `cellContent` | semantic-cell-content | T:AtomUI.Theme.Styling.DateViewerCellContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DateViewerContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DateViewerFooterStyle | T:AtomUI.Controls.Primitives.DashedBorder@6.3.3 | optional |  |  |  |  | `6.2.2` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DateViewerHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | optional |  |  |  |  | `6.2.2` |

## Abstract template

`AtomUI.Desktop.Controls.DateViewer`

- `T:Avalonia.Controls.Border@12.2.1`
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_DefaultFooter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Button` `PART_StandaloneTodayButton` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_PrimaryPanel` (internal-observable)

Source: ./controls/default-tour-indicator/semantic-en.md

# DefaultTourIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DefaultTourIndicator}`

- `T:Avalonia.Controls.StackPanel@12.2.1` `DotsLayout` (internal-observable)

Source: ./controls/descriptions/semantic-en.md

# Descriptions Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.DescriptionsContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.DescriptionsExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DescriptionsHeaderStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.DescriptionsLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DescriptionsTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Descriptions}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `RootFrame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `ContentFrame` (internal-observable)
      - `T:Avalonia.Controls.Grid@12.2.1` `PART_GridLayout` (internal-observable)

Source: ./controls/dialog/semantic-en.md

# Dialog Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.DialogBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.DialogCloseStyle | T:Avalonia.Controls.Button@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.DialogContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DialogFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DialogHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.DialogMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DialogTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.DialogWrapperStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

Source: ./controls/dialog-button/semantic-en.md

# DialogButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/dialog-button-box/semantic-en.md

# DialogButtonBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:DialogButtonBox}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_LeftGroup` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_CenterGroup` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_RightGroup` (internal-observable)

Source: ./controls/dot-badge/semantic-en.md

# DotBadge Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.DotBadgeIndicatorStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

Source: ./controls/drawer/semantic-en.md

# Drawer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.DrawerBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.DrawerCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  | ✓ | ✓ |  | `6.2.0` |
| `dragHandle` | semantic-drag-handle | T:AtomUI.Theme.Styling.DrawerDragHandleStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.3.2` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.DrawerExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.DrawerFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.DrawerHeaderStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.DrawerMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.DrawerSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.DrawerTitleStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  | ✓ | ✓ |  | `6.2.0` |

Source: ./controls/dropdown-button/semantic-en.md

# DropdownButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.DropdownButtonItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.DropdownButtonItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.DropdownButtonItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.DropdownButtonItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.DropdownButtonPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ | ✓ |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/empty/semantic-en.md

# Empty Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `description` | semantic-description | T:AtomUI.Theme.Styling.EmptyDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.EmptyFooterStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.EmptyImageStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Empty}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Svg.Svg@12.0.0` `PART_SvgImage` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ImageContent` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Description` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Footer` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_SvgImage` | `T:Avalonia.Svg.Svg@12.0.0` | internal-observable |

Source: ./controls/expander/semantic-en.md

# Expander Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ExpanderBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.ExpanderHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ExpanderIconStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ExpanderTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Expander}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_MainLayout` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_HeaderLayoutTransform` (internal-observable)
      - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_HeaderDecorator` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1` `PART_HeaderLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.IconButton` `PART_ExpandButton` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_HeaderPresenter` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_AddOnContentPresenter` (internal-observable)
    - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `PART_ContentViewport` (internal-observable)
      - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/flex-panel/semantic-en.md

# FlexPanel Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/float-button/semantic-en.md

# FloatButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.FloatButtonContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.FloatButtonIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_BadgeLayout` | `T:Avalonia.Controls.Canvas@12.2.1` | internal-observable |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/float-button-group/semantic-en.md

# FloatButtonGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `list` | semantic-list | T:AtomUI.Theme.Styling.FloatButtonGroupListStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `trigger` | semantic-trigger | T:AtomUI.Theme.Styling.FloatButtonGroupTriggerStyle | T:AtomUI.Desktop.Controls.FloatButton | optional |  |  |  |  | `6.2.0` |

Source: ./controls/float-button-group-host/semantic-en.md

# FloatButtonGroupHost Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/float-button-host/semantic-en.md

# FloatButtonHost Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/floatable-tree-view/semantic-en.md

# FloatableTreeView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/flyout-host/semantic-en.md

# FlyoutHost Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.arrow` | semantic-popup-arrow | T:AtomUI.Theme.Styling.FlyoutHostPopupArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.FlyoutHostPopupContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-popup-content | T:AtomUI.Theme.Styling.FlyoutHostPopupContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.FlyoutHostPopupRootStyle | T:AtomUI.Desktop.Controls.FlyoutPresenter |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:FlyoutHost}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/flyout-presenter/semantic-en.md

# FlyoutPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ArrowIndicator` | `T:AtomUI.Controls.ArrowIndicator@6.3.3` | internal-observable |
| `PART_ArrowIndicatorLayout` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
| `PART_ContentDecorator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/form/semantic-en.md

# Form Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Form}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/form-actions-item/semantic-en.md

# FormActionsItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/form-item/semantic-en.md

# FormItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.FormItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.FormItemExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `help` | semantic-help | T:AtomUI.Theme.Styling.FormItemHelpStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `helpItem` | semantic-help-item | T:AtomUI.Theme.Styling.FormItemHelpItemStyle | T:Avalonia.Controls.TextBlock@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.FormItemLabelStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:FormItem}`

- `T:Avalonia.Controls.DockPanel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `ItemDeleteButtonLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ItemDeleteButton` `ItemDeleteButton` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_BodyLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_LabelLayout` (internal-observable)
      - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_LabelContentLayout` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_Colon` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `OptionalMark` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `RequiredTextMark` (internal-observable)
        - `T:AtomUI.Controls.IconPresenter@6.3.3` `TooltipIconPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CustomRequiredMarkPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CustomOptionalMarkPresenter` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_DefaultRequireMark` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `PART_Label` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ContentLayout` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `ContentFrame` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ExtraInfoLayout` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `HelpText` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraPresenter` (internal-observable)

Source: ./controls/form-item-decorator/semantic-en.md

# FormItemDecorator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:FormItemDecorator}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Extra` (internal-observable)

Source: ./controls/form-validate-feedback/semantic-en.md

# FormValidateFeedback Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:FormValidateFeedback}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)

Source: ./controls/gradient-color-picker/semantic-en.md

# GradientColorPicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.GradientColorPickerBodyStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.GradientColorPickerContentStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.GradientColorPickerDescriptionStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.GradientColorPickerPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:GradientColorPicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ColorIndicator` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:Avalonia.Controls.WrapPanel@12.2.1` `PART_ColorTextPanel` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup@6.3.3` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPopupRootFrame`
      - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox@6.3.3`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/gradient-color-picker-view/semantic-en.md

# GradientColorPickerView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:GradientColorPickerView}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_LayoutRoot` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ColorPickerPaletteGroup` `PART_PaletteGroup` (internal-observable)
    - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Separator` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.ColorBlock` `PART_ClearColor` (internal-observable)
      - `T:AtomUI.Desktop.Controls.GradientColorSlider` `PART_GradientColorSlider` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ColorPickerContainer` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorSpectrum` `ColorSpectrum` (internal-observable)
        - `T:Avalonia.Controls.DockPanel@12.2.1`
          - `T:AtomUI.Desktop.Controls.ColorBlock` `ColorPreview` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1` `SliderContainer` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumThirdComponentSlider` (internal-observable)
            - `T:AtomUI.Desktop.Controls.ColorSlider` `ColorSpectrumAlphaSlider` (internal-observable)
        - `T:AtomUI.Desktop.Controls.ColorPickerInput` `PART_ColorInput` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_ConfirmationFooter` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_CancelButton` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Button@6.3.3` `PART_ConfirmButton` (internal-observable)

Source: ./controls/group-box/semantic-en.md

# GroupBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.GroupBoxContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.GroupBoxHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.GroupBoxIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.GroupBoxTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:GroupBox}`

- `T:Avalonia.Controls.Border@12.2.1` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_HeaderContainer` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `PART_HeaderContent` (internal-observable)
        - `T:Avalonia.Controls.StackPanel@12.2.1`
          - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_HeaderIconPresenter` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TextBlock` `PART_HeaderPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/highlightable-text-block/semantic-en.md

# HighlightableTextBlock Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/horizontal-nav-menu-item-header/semantic-en.md

# HorizontalNavMenuItemHeader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:HorizontalNavMenuItemHeader}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:AtomUI.Controls.IconPresenter@6.3.3` `ItemIconPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ItemTextPresenter` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.RightOutlined@6.3.3` `MenuIndicatorIcon` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `PART_ActiveIndicator` (internal-observable)

Source: ./controls/hyper-link-button/semantic-en.md

# HyperLinkButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:HyperLinkButton}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_MainInfoLayout` (internal-observable)
    - `T:AtomUI.Icons.AntDesign.LoadingOutlined@6.3.3` `PART_LoadingIcon` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ButtonIcon` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/hyper-link-text-block/semantic-en.md

# HyperLinkTextBlock Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:HyperLinkTextBlock}`

- `T:AtomUI.Desktop.Controls.TextBlock` `PART_Text` (internal-observable)

Source: ./controls/icon-button/semantic-en.md

# IconButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.IconButton`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/icon-presenter/semantic-en.md

# IconPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/icon-template-presenter/semantic-en.md

# IconTemplatePresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/image-group-previewer/semantic-en.md

# ImageGroupPreviewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.ImageGroupPreviewerCoverStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.ImageGroupPreviewerImageStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupActionsStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.body` | semantic-popup-body | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupFooterStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupMaskStyle | T:Avalonia.Controls.Panel@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ImageGroupPreviewerPopupRootStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:ImageGroupPreviewer}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.ItemsControl@12.2.1` `PART_CoverItemsControl` (internal-observable)

Source: ./controls/image-previewer/semantic-en.md

# ImagePreviewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.ImagePreviewerCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `image` | semantic-image | T:AtomUI.Theme.Styling.ImagePreviewerImageStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  |  |  | `6.2.0` |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.ImagePreviewerPopupActionsStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.body` | semantic-popup-body | T:AtomUI.Theme.Styling.ImagePreviewerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.ImagePreviewerPopupFooterStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.ImagePreviewerPopupMaskStyle | T:Avalonia.Controls.Panel@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.ImagePreviewerPopupRootStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:ImagePreviewer}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:AtomUI.Desktop.Controls.ImagePreviewerCover`

Source: ./controls/inline-nav-menu-item-header/semantic-en.md

# InlineNavMenuItemHeader Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:InlineNavMenuItemHeader}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `ItemIconPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ItemTextPresenter` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `MenuIndicatorIconFrame` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.RightOutlined@6.3.3` `MenuIndicatorIcon` (internal-observable)

Source: ./controls/line-edit/semantic-en.md

# LineEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.LineEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `count` | semantic-count | T:AtomUI.Theme.Styling.LineEditCountStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.LineEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.LineEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.LineEditSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:LineEdit}`

- `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `PART_ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
      - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |

Source: ./controls/list-box/semantic-en.md

# ListBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListBoxItemStyle | T:AtomUI.Desktop.Controls.ListBoxItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.ListBox`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Desktop.Controls.ScrollViewer` `PART_ScrollViewer` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.Primitives.IScrollable@12.2.1` | internal-observable |

Source: ./controls/list-box-item/semantic-en.md

# ListBoxItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.ListBoxItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:AtomUI.Controls.IconTemplatePresenter@6.3.3` `SelectedIndicator` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:AtomUI.Desktop.Controls.HighlightableTextBlock`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `SplitLineFrame` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/list-transfer/semantic-en.md

# ListTransfer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.ListTransferActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 | single |  |  |  |  | `6.2.0` |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ListTransferBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.ListTransferFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.ListTransferHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListTransferItemStyle | T:AtomUI.Desktop.Controls.TransferListItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.ListTransferItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.ListTransferItemIconStyle | T:AtomUI.Desktop.Controls.CheckBox | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.ListTransferListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `source.body` | semantic-body | T:AtomUI.Theme.Styling.ListTransferSourceBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `source.footer` | semantic-footer | T:AtomUI.Theme.Styling.ListTransferSourceFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `source.header` | semantic-header | T:AtomUI.Theme.Styling.ListTransferSourceHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `source.item` | semantic-source-item | T:AtomUI.Theme.Styling.ListTransferSourceItemStyle | T:AtomUI.Desktop.Controls.TransferListItem | multiple |  |  | ✓ |  | `6.2.0` |
| `source.itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.ListTransferSourceItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `source.itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.ListTransferSourceItemIconStyle | T:AtomUI.Desktop.Controls.CheckBox | multiple |  |  | ✓ |  | `6.2.0` |
| `source.list` | semantic-list | T:AtomUI.Theme.Styling.ListTransferSourceListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `source.section` | semantic-source | T:AtomUI.Theme.Styling.ListTransferSourceSectionStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | single |  |  |  |  | `6.2.0` |
| `source.title` | semantic-title | T:AtomUI.Theme.Styling.ListTransferSourceTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.body` | semantic-body | T:AtomUI.Theme.Styling.ListTransferTargetBodyStyle | T:Avalonia.Controls.DockPanel@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.footer` | semantic-footer | T:AtomUI.Theme.Styling.ListTransferTargetFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `target.header` | semantic-header | T:AtomUI.Theme.Styling.ListTransferTargetHeaderStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 | single |  |  | ✓ |  | `6.2.0` |
| `target.item` | semantic-target-item | T:AtomUI.Theme.Styling.ListTransferTargetItemStyle | T:AtomUI.Desktop.Controls.TransferListItem | multiple |  |  | ✓ |  | `6.2.0` |
| `target.itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.ListTransferTargetItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `target.itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.ListTransferTargetItemIconStyle | T:AtomUI.Desktop.Controls.CheckBox | multiple |  |  | ✓ |  | `6.2.0` |
| `target.list` | semantic-list | T:AtomUI.Theme.Styling.ListTransferTargetListStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `target.section` | semantic-target | T:AtomUI.Theme.Styling.ListTransferTargetSectionStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | single |  |  |  |  | `6.2.0` |
| `target.title` | semantic-title | T:AtomUI.Theme.Styling.ListTransferTargetTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ListTransferTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:ListTransfer}`

- `T:Avalonia.Controls.Grid@12.2.1` `RootLayout` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TransferItemDecorator` `SourceDecoratorView` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TransferItemDecorator` `TargetDecoratorView` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `ActionsLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `ToTargetButton` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `ToSourceButton` (internal-observable)

Source: ./controls/list-view/semantic-en.md

# ListView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `groupHeader` | semantic-group-header | T:AtomUI.Theme.Styling.ListViewGroupHeaderStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.ListViewItemStyle | T:AtomUI.Desktop.Controls.ListViewItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.ListView`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `TopPaginationPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `BottomPaginationPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Spin`
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.ScrollViewer` `{x:Static atom:ListViewThemeConstants.ScrollViewerPart}` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)

Source: ./controls/list-view-item/semantic-en.md

# ListViewItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.ListViewItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:AtomUI.Controls.IconTemplatePresenter@6.3.3` `SelectedIndicator` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `SplitLineFrame` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/lunar-calendar/semantic-en.md

# LunarCalendar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.LunarCalendarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.LunarCalendarContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.LunarCalendarHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `item` | semantic-cell | T:AtomUI.Theme.Styling.LunarCalendarItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-cell-content | T:AtomUI.Theme.Styling.LunarCalendarItemContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_DateViewer` | `T:AtomUI.Desktop.Controls.DateViewer` | internal-observable |
| `PART_RangeBarPanel` | `T:AtomUI.Desktop.Controls.Internal.Calendar.CalendarRangeBarPanel` | internal-observable |

Source: ./controls/marquee-label/semantic-en.md

# MarqueeLabel Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/masonry/semantic-en.md

# Masonry Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.MasonryItemStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Masonry}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_RootBorder` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Canvas@12.2.1` `PART_MotionGhostLayer` (internal-observable)

Source: ./controls/media-break-point-indicator/semantic-en.md

# MediaBreakPointIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/mentions/semantic-en.md

# Mentions Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.MentionsClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.MentionsContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-textarea | T:AtomUI.Theme.Styling.MentionsInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.MentionsPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.MentionsPopupListStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateList |  |  | ✓ |  |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.MentionsPopupListItemStyle | T:AtomUI.Desktop.Controls.Primitives.CandidateListItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.MentionsPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.MentionsPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Mentions}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.MentionTextArea` `PART_TextArea` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.Spin` `LoadingIndicator` (internal-observable)
        - `T:AtomUI.Desktop.Controls.Primitives.CandidateList` `PART_CandidateList` (internal-observable)

Source: ./controls/menu/semantic-en.md

# Menu Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.MenuItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.MenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.MenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.MenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.MenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.MenuPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.item` | semantic-sub-menu-item | T:AtomUI.Theme.Styling.MenuSubMenuItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemContent` | semantic-sub-menu-item-content | T:AtomUI.Theme.Styling.MenuSubMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemIcon` | semantic-sub-menu-item-icon | T:AtomUI.Theme.Styling.MenuSubMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemTitle` | semantic-sub-menu-item-title | T:AtomUI.Theme.Styling.MenuSubMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.list` | semantic-sub-menu-list | T:AtomUI.Theme.Styling.MenuSubMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Menu}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3`
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/menu-flyout-presenter/semantic-en.md

# MenuFlyoutPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.MenuFlyoutPresenter`

- `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:AbstractArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.MenuPopupScrollHost`
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/menu-item/semantic-en.md

# MenuItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.MenuItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:Avalonia.Controls.Panel@12.2.1` `ToggleItemsLayout` (internal-observable)
        - `T:AtomUI.Desktop.Controls.CheckBox` `PART_ToggleCheckbox` (internal-observable)
        - `T:AtomUI.Desktop.Controls.RadioButton` `PART_ToggleRadio` (internal-observable)
      - `T:AtomUI.Controls.IconPresenter@6.3.3` `ItemIconPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ItemTextPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.TextBlock` `InputGestureText` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.RightOutlined@6.3.3` `MenuIndicatorIcon` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)
      - `T:AtomUI.Desktop.Controls.MenuPopupScrollHost`
        - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Popup` | `T:Avalonia.Controls.Primitives.Popup@12.2.1` | internal-observable |

Source: ./controls/menu-item-group/semantic-en.md

# MenuItemGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:MenuItemGroup}`

- `T:Avalonia.Controls.StackPanel@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `GroupTitlePresenter` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/menu-separator/semantic-en.md

# MenuSeparator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/message-box/semantic-en.md

# MessageBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.MessageBoxBodyStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.MessageBoxCloseStyle | T:Avalonia.Controls.Button@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.MessageBoxContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `footer` | semantic-footer | T:AtomUI.Theme.Styling.MessageBoxFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.MessageBoxHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.MessageBoxMaskStyle | T:Avalonia.Controls.Border@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.MessageBoxTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.MessageBoxWrapperStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:MessageBox}`

- `T:Avalonia.Controls.Panel@12.2.1`

Source: ./controls/message-card/semantic-en.md

# MessageCard Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.MessageCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.MessageCardTitleStyle | T:Avalonia.Controls.SelectableTextBlock@12.2.1 |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.MessageCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:MessageCard}`

- `T:Avalonia.Controls.Border@12.2.1` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_HeaderContainer` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_IconContent` (internal-observable)
    - `T:Avalonia.Controls.SelectableTextBlock@12.2.1` `PART_Message` (internal-observable)

Source: ./controls/nav-menu/semantic-en.md

# NavMenu Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.NavMenuItemStyle | T:Avalonia.Controls.Primitives.HeaderedSelectingItemsControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.NavMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.NavMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.NavMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.NavMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.NavMenuPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.item` | semantic-sub-menu-item | T:AtomUI.Theme.Styling.NavMenuSubMenuItemStyle | T:Avalonia.Controls.Primitives.HeaderedSelectingItemsControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemContent` | semantic-sub-menu-item-content | T:AtomUI.Theme.Styling.NavMenuSubMenuItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemIcon` | semantic-sub-menu-item-icon | T:AtomUI.Theme.Styling.NavMenuSubMenuItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.itemTitle` | semantic-sub-menu-item-title | T:AtomUI.Theme.Styling.NavMenuSubMenuItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `subMenu.list` | semantic-sub-menu-list | T:AtomUI.Theme.Styling.NavMenuSubMenuListStyle | T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |

Source: ./controls/notification-card/semantic-en.md

# NotificationCard Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `actions` | semantic-actions | T:AtomUI.Theme.Styling.NotificationCardActionsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `close` | semantic-close | T:AtomUI.Theme.Styling.NotificationCardCloseStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.NotificationCardDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.NotificationCardIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  |  |  |  | `6.2.0` |
| `progress` | semantic-progress | T:AtomUI.Theme.Styling.NotificationCardProgressStyle | T:Avalonia.Controls.Control@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.NotificationCardSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.NotificationCardTitleStyle | T:AtomUI.Desktop.Controls.SelectableTextBlock |  |  |  |  |  | `6.2.0` |
| `wrapper` | semantic-wrapper | T:AtomUI.Theme.Styling.NotificationCardWrapperStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:NotificationCard}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.FeedbackStackTransitionSnapshotHost` `PART_StackTransitionSnapshotHost` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1` `PART_Layout` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `ContentBox` (internal-observable)
        - `T:Avalonia.Controls.StackPanel@12.2.1`
          - `T:Avalonia.Controls.DockPanel@12.2.1` `Wrapper` (internal-observable)
            - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
            - `T:Avalonia.Controls.StackPanel@12.2.1` `Section` (internal-observable)
              - `T:AtomUI.Desktop.Controls.SelectableTextBlock` `HeaderTitle` (internal-observable)
              - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ActionsContainer` (internal-observable)
      - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/numeric-up-down/semantic-en.md

# NumericUpDown Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.NumericUpDownClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.NumericUpDownInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.NumericUpDownPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.NumericUpDownSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:NumericUpDown}`

- `T:AtomUI.Desktop.Controls.NumericUpDownSpinner` `PART_Spinner` (internal-observable)
  - `T:AtomUI.Desktop.Controls.NumericUpDownInputPanel` `PART_InputPanel` (internal-observable)
    - `T:Avalonia.Controls.DockPanel@12.2.1`
      - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_SuffixGroup` (internal-observable)
        - `T:AtomUI.Desktop.Controls.InputClearIconButton` `PART_ClearButton` (internal-observable)
        - `T:AtomUI.Desktop.Controls.AddOnContentPresenter` `PART_InnerRightContentPresenter` (internal-observable)
      - `T:AtomUI.Desktop.Controls.EmbeddedTextBox` `PART_TextBox` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Spinner` | `T:Avalonia.Controls.Spinner@12.2.1` | internal-observable |
| `PART_TextBox` | `T:Avalonia.Controls.TextBox@12.2.1` | internal-observable |

Source: ./controls/option-button/semantic-en.md

# OptionButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:OptionButton}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `PART_Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `ContentLayout` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_Frame` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/option-button-group/semantic-en.md

# OptionButtonGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:OptionButtonGroup}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Controls.OptionButtonGroupChrome@6.3.3` `PART_GroupChrome` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_GroupChrome` | `T:AtomUI.Controls.OptionButtonGroupChrome@6.3.3` | internal-observable |

Source: ./controls/option-button-group-chrome/semantic-en.md

# OptionButtonGroupChrome Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/otp-line-edit/semantic-en.md

# OtpLineEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.OtpLineEditCellStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `cellList` | semantic-cell-list | T:AtomUI.Theme.Styling.OtpLineEditCellListStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.OtpLineEditSeparatorStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:OtpLineEdit}`

- `T:Avalonia.Controls.Grid@12.2.1` `PART_RootPanel` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:Avalonia.Controls.ItemsControl@12.2.1` `PART_CellsHost` (internal-observable)
    - `T:AtomUI.Desktop.Controls.InputClearIconButton` `PART_ClearButton` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_FormFeedBack` (internal-observable)

Source: ./controls/pagination/semantic-en.md

# Pagination Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.PaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Pagination}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_TotalInfoPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNav` `PART_Nav` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_SizeChangerPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_QuickJumperBarPresenter` (internal-observable)

Source: ./controls/popup/semantic-en.md

# Popup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/popup-confirm/semantic-en.md

# PopupConfirm Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.PopupConfirmPopupActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.arrow` | semantic-popup-arrow | T:AtomUI.Theme.Styling.PopupConfirmPopupArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.PopupConfirmPopupContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-popup-content | T:AtomUI.Theme.Styling.PopupConfirmPopupContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.description` | semantic-popup-description | T:AtomUI.Theme.Styling.PopupConfirmPopupDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.icon` | semantic-popup-icon | T:AtomUI.Theme.Styling.PopupConfirmPopupIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.PopupConfirmPopupRootStyle | T:AtomUI.Desktop.Controls.FlyoutPresenter |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.title` | semantic-popup-title | T:AtomUI.Theme.Styling.PopupConfirmPopupTitleStyle | T:Avalonia.Controls.TextBlock@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:PopupConfirm}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/progress-bar/semantic-en.md

# ProgressBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ProgressBarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ProgressBarIndicatorStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.ProgressBarRailStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.ProgressBarTrackStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ProgressBar}`

- `T:AtomUI.Controls.Commons.LineProgressPanel@6.3.3` `PART_ProgressBody` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressRail` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressTrack` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ProgressSuccess` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1` `PART_ProgressIndicator` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_LayoutTransformControl` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `PART_PercentageLabel` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ExceptionCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_SuccessCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.Commons.ProgressInfoPresenter@6.3.3` `PART_ProgressInfoContentPresenter` (internal-observable)

Source: ./controls/qr-code/semantic-en.md

# QRCode Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `cover` | semantic-cover | T:AtomUI.Theme.Styling.QRCodeCoverStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:QRCode}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `ContentFrame` (internal-observable)
      - `T:Avalonia.Controls.Viewbox@12.2.1` `QRCodeSurfaceScaler` (internal-observable)
        - `T:Avalonia.Controls.Grid@12.2.1`
          - `T:Avalonia.Controls.Image@12.2.1`
          - `T:Avalonia.Controls.Border@12.2.1` `ImageFrame` (internal-observable)
            - `T:Avalonia.Controls.Image@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `Cover` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `LoadingLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.Spin`
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `ExpiredLayout` (internal-observable)
          - `T:Avalonia.Controls.StackPanel@12.2.1`
            - `T:AtomUI.Desktop.Controls.TextBlock`
            - `T:AtomUI.Desktop.Controls.Button` `PART_RefreshButton` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`
        - `T:Avalonia.Controls.Panel@12.2.1` `ScannedLayout` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TextBlock`
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_RefreshButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |

Source: ./controls/radio-button/semantic-en.md

# RadioButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.RadioButtonIconStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.RadioButtonLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:RadioButton}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.Commons.RadioIndicator@6.3.3` `Indicator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/radio-button-group/semantic-en.md

# RadioButtonGroup Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:RadioButtonGroup}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/range-date-picker/semantic-en.md

# RangeDatePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeDatePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeDatePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.body` | semantic-body | T:AtomUI.Theme.Styling.RangeDatePickerPopupBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cell` | semantic-cell | T:AtomUI.Theme.Styling.RangeDatePickerPopupCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeDatePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-content | T:AtomUI.Theme.Styling.RangeDatePickerPopupContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeDatePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-header | T:AtomUI.Theme.Styling.RangeDatePickerPopupHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeDatePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeDatePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeDatePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeDatePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:RangeDatePicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_InfoInputBox` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.SwapRightOutlined@6.3.3` `PART_RangePickerArrow` (internal-observable)
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_SecondaryInfoInputBox` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `PART_RangePickerIndicator` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.DualMonthArrowDecoratedBox`

Source: ./controls/range-date-viewer/semantic-en.md

# RangeDateViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.RangeDateViewerBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.2` |
| `cell` | semantic-cell | T:AtomUI.Theme.Styling.RangeDateViewerCellStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `cellContent` | semantic-cell-content | T:AtomUI.Theme.Styling.RangeDateViewerCellContentStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.2` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.RangeDateViewerContentStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.RangeDateViewerHeaderStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  |  |  | `6.2.2` |

## Abstract template

`AtomUI.Desktop.Controls.RangeDateViewer`

- `T:Avalonia.Controls.Border@12.2.1`
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DateViewerHeader`
    - `T:Avalonia.Controls.StackPanel@12.2.1`
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_PrimaryPanel` (internal-observable)
      - `T:AtomUI.Desktop.Controls.Internal.DateViewer.DatePanel` `PART_SecondaryPanel` (internal-observable)

Source: ./controls/range-time-picker/semantic-en.md

# RangeTimePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.RangeTimePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.RangeTimePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.column` | semantic-time-column | T:AtomUI.Theme.Styling.RangeTimePickerPopupColumnStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.RangeTimePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-time-content | T:AtomUI.Theme.Styling.RangeTimePickerPopupContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.RangeTimePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.item` | semantic-time-item | T:AtomUI.Theme.Styling.RangeTimePickerPopupItemStyle | T:Avalonia.Controls.ListBoxItem@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.RangeTimePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.RangeTimePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `secondaryInput` | semantic-secondary-input | T:AtomUI.Theme.Styling.RangeTimePickerSecondaryInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.RangeTimePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:RangeTimePicker}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.AddOnDecoratedBox` `PART_AddOnDecoratedBox` (internal-observable)
    - `T:Avalonia.Controls.Grid@12.2.1`
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_InfoInputBox` (internal-observable)
      - `T:AtomUI.Icons.AntDesign.SwapRightOutlined@6.3.3` `PART_RangePickerArrow` (internal-observable)
      - `T:AtomUI.Desktop.Controls.InfoPickerTextBox` `PART_SecondaryInfoInputBox` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Shapes.Rectangle@12.2.1` `PART_RangePickerIndicator` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox`

Source: ./controls/rate/semantic-en.md

# Rate Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Rate}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:AtomUI.Controls.Commons.RateItemsControl@6.3.3` `PART_RateItems` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_RateItems` | `T:Avalonia.Controls.ItemsControl@12.2.1` | internal-observable |

Source: ./controls/reactive-window/semantic-en.md

# ReactiveWindow Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_TransparencyFallback` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_VisualLayerManager` | `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` | internal-observable |

Source: ./controls/reset-button/semantic-en.md

# ResetButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/result/semantic-en.md

# Result Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.ResultBodyStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `extra` | semantic-extra | T:AtomUI.Theme.Styling.ResultExtraStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.ResultIconStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |
| `subTitle` | semantic-sub-title | T:AtomUI.Theme.Styling.ResultSubTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.ResultTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Result}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_StatusIconPresenter` (internal-observable)
    - `T:Avalonia.Svg.Svg@12.0.0` `PART_ErrorCodeImage` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Header` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SubHeader` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ExtraContent` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/ribbon-badge/semantic-en.md

# RibbonBadge Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.RibbonBadgeContentStyle | T:AtomUI.Desktop.Controls.TextBlock | optional |  |  | ✓ |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.RibbonBadgeIndicatorStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  |  | ✓ |  | `6.2.0` |

Source: ./controls/row/semantic-en.md

# Row Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/scroll-bar/semantic-en.md

# ScrollBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_LineDownButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |
| `PART_LineUpButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |
| `PART_PageDownButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |
| `PART_PageUpButton` | `T:Avalonia.Controls.Button@12.2.1` | internal-observable |

Source: ./controls/scroll-bar-thumb/semantic-en.md

# ScrollBarThumb Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.ScrollBarThumb`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)

Source: ./controls/scroll-viewer/semantic-en.md

# ScrollViewer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:ScrollViewer}`

- `T:AtomUI.Controls.Primitives.ScopeAwareOverlayLayerPanel@6.3.3` `PART_ContentHost` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_ScrollLayout` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_ScrollContentHost` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ScrollContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollBar` `PART_HorizontalScrollBar` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollBar` `PART_VerticalScrollBar` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1` `ScrollBarsSeparator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HorizontalScrollBar` | `T:Avalonia.Controls.Primitives.ScrollBar@12.2.1` | internal-observable |
| `PART_VerticalScrollBar` | `T:Avalonia.Controls.Primitives.ScrollBar@12.2.1` | internal-observable |

Source: ./controls/search-edit/semantic-en.md

# SearchEdit Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `button` | semantic-button | T:AtomUI.Theme.Styling.SearchEditButtonStyle | T:AtomUI.Desktop.Controls.Button |  |  |  | ✓ |  | `6.2.0` |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.SearchEditClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.SearchEditInputStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.SearchEditPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.SearchEditSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SearchEdit}`

- `T:AtomUI.Desktop.Controls.SearchEditDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `PART_ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
      - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |

Source: ./controls/segmented/semantic-en.md

# Segmented Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.SegmentedIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SegmentedItemStyle | T:AtomUI.Desktop.Controls.SegmentedItem | multiple |  |  | ✓ |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.SegmentedLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Segmented}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Controls.Commons.SegmentedThumb@6.3.3` `PART_SelectedThumb` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_SelectedThumb` | `T:AtomUI.Controls.Commons.SegmentedThumb@6.3.3` | internal-observable |

Source: ./controls/segmented-item/semantic-en.md

# SegmentedItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:SegmentedItem}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Content` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/segmented-thumb/semantic-en.md

# SegmentedThumb Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/select/semantic-en.md

# Select Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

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

## Abstract template

`{x:Type atom:Select}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.SelectAddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `PlaceholderText` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectFilterTextBox` `PART_SingleFilterInput` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectResultOptionsBox` `SelectedOptionsBox` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)

Source: ./controls/selectable-text-block/semantic-en.md

# SelectableTextBlock Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/separator/semantic-en.md

# Separator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SeparatorContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.SeparatorRailStyle | T:AtomUI.Controls.Commons.SeparatorRail@6.3.3 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Separator}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Commons.SeparatorRail@6.3.3` `PART_RailStart` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TextBlock` `PART_Title` (internal-observable)
  - `T:AtomUI.Controls.Commons.SeparatorRail@6.3.3` `PART_RailEnd` (internal-observable)

Source: ./controls/separator-rail/semantic-en.md

# SeparatorRail Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/simple-button/semantic-en.md

# SimpleButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/simple-pagination/semantic-en.md

# SimplePagination Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `info` | semantic-info | T:AtomUI.Theme.Styling.SimplePaginationInfoStyle | T:AtomUI.Desktop.Controls.TextBlock | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SimplePaginationItemStyle | T:Avalonia.Controls.ContentControl@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SimplePagination}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.StackPanel@12.2.1` `PART_RootLayoutPart` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNavItem` `PART_PreviousNavItem` (internal-observable)
    - `T:AtomUI.Desktop.Controls.QuickJumpEdit` `PART_QuickJumper` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock` `PART_InfoIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.PaginationNavItem` `PART_NextNavItem` (internal-observable)

Source: ./controls/skeleton/semantic-en.md

# Skeleton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `avatar` | semantic-avatar | T:AtomUI.Theme.Styling.SkeletonAvatarStyle | T:AtomUI.Desktop.Controls.SkeletonAvatar |  |  |  | ✓ |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.SkeletonHeaderStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `paragraph` | semantic-paragraph | T:AtomUI.Theme.Styling.SkeletonParagraphStyle | T:AtomUI.Desktop.Controls.SkeletonParagraph |  |  |  | ✓ |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.SkeletonSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  | ✓ |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.SkeletonTitleStyle | T:AtomUI.Desktop.Controls.SkeletonTitle |  |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Skeleton}`

- `T:Avalonia.Controls.Border@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_PlaceholderHost` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

Source: ./controls/skeleton-avatar/semantic-en.md

# SkeletonAvatar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonAvatarContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SkeletonAvatar}`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)

Source: ./controls/skeleton-button/semantic-en.md

# SkeletonButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonButtonContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SkeletonButton}`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)

Source: ./controls/skeleton-image/semantic-en.md

# SkeletonImage Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonImageContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.SkeletonImage`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_ContentLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)
    - `T:AtomUI.Icons.AntDesign.ImageFilled@6.3.3` `Image` (internal-observable)

Source: ./controls/skeleton-input/semantic-en.md

# SkeletonInput Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonInputContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SkeletonInput}`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)

Source: ./controls/skeleton-line/semantic-en.md

# SkeletonLine Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/skeleton-node/semantic-en.md

# SkeletonNode Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SkeletonNodeContentStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SkeletonNode}`

- `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_ContentLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PART_ContentLayer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

Source: ./controls/skeleton-paragraph/semantic-en.md

# SkeletonParagraph Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:SkeletonParagraph}`

- `T:Avalonia.Controls.StackPanel@12.2.1` `PART_LineLayout` (internal-observable)

Source: ./controls/skeleton-title/semantic-en.md

# SkeletonTitle Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/slider/semantic-en.md

# Slider Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `handle` | semantic-handle | T:AtomUI.Theme.Styling.SliderHandleStyle | T:AtomUI.Desktop.Controls.SliderThumb | multiple |  |  | ✓ |  | `6.2.0` |
| `rail` | semantic-rail | T:AtomUI.Theme.Styling.SliderRailStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.SliderTrackStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `tracks` | semantic-tracks | T:AtomUI.Theme.Styling.SliderTracksStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Slider}`

- `T:AtomUI.Desktop.Controls.SliderTrack` `PART_Track` (internal-observable)

Source: ./controls/slider-thumb/semantic-en.md

# SliderThumb Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/slider-track/semantic-en.md

# SliderTrack Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/space/semantic-en.md

# Space Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SpaceItemStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `separator` | semantic-separator | T:AtomUI.Theme.Styling.SpaceSeparatorStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

Source: ./controls/spin/semantic-en.md

# Spin Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `container` | semantic-container | T:AtomUI.Theme.Styling.SpinContainerStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `description` | semantic-description | T:AtomUI.Theme.Styling.SpinDescriptionStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.SpinIndicatorStyle | T:AtomUI.Desktop.Controls.SpinIndicator |  |  |  |  |  | `6.2.0` |
| `mask` | semantic-mask | T:AtomUI.Theme.Styling.SpinMaskStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `section` | semantic-section | T:AtomUI.Theme.Styling.SpinSectionStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Spin}`

- `T:Avalonia.Controls.Panel@12.2.1` `RootLayout` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `MaskLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `Mask` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `IndicatorLayout` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SpinIndicator` `Indicator` (internal-observable)
      - `T:AtomUI.Desktop.Controls.TextBlock` `Tip` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/spin-indicator/semantic-en.md

# SpinIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.SpinIndicatorContentStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SpinIndicator}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Commons.SpinIndicatorDotPanel@6.3.3` `BuiltInIndicatorLayout` (internal-observable)
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
    - `T:Avalonia.Controls.Shapes.Ellipse@12.2.1`
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_CustomIndicatorPresenter` (internal-observable)

Source: ./controls/splash/semantic-en.md

# Splash Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:Splash}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Canvas@12.2.1`
    - `T:Avalonia.Controls.Border@12.2.1` `Shadow` (internal-observable)
  - `T:Avalonia.Controls.Border@12.2.1` `Card` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:Avalonia.Controls.Image@12.2.1` `BackgroundImage` (internal-observable)
      - `T:Avalonia.Controls.StackPanel@12.2.1` `Content` (internal-observable)
        - `T:Avalonia.Controls.Image@12.2.1` `Logo` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `Title` (internal-observable)
        - `T:Avalonia.Controls.TextBlock@12.2.1` `Message` (internal-observable)
        - `T:AtomUI.Controls.SplashProgressBar` `Progress` (internal-observable)
      - `T:Avalonia.Controls.Shapes.Path@12.2.1` `PART_CloseButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CloseButton` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/splash-progress-bar/semantic-en.md

# SplashProgressBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/splash-window/semantic-en.md

# SplashWindow Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:SplashWindow}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_TransparencyFallback` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_VisualLayerManager` | `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` | internal-observable |

Source: ./controls/split-button/semantic-en.md

# SplitButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.SplitButtonItemStyle | T:AtomUI.Desktop.Controls.MenuItem | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.SplitButtonItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.SplitButtonItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.SplitButtonItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.SplitButtonPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ | ✓ |  | `6.2.0` |
| `primary` | semantic-primary | T:AtomUI.Theme.Styling.SplitButtonPrimaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |
| `secondary` | semantic-secondary | T:AtomUI.Theme.Styling.SplitButtonSecondaryStyle | T:AtomUI.Desktop.Controls.Button |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:SplitButton}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:Avalonia.Controls.Border@12.2.1` `PART_SeparatorBackground` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `PART_MainLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `PART_SecondaryButton` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PART_SeparatorSpace` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
    - `T:AtomUI.Desktop.Controls.Button` `PART_PrimaryButton` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/split-view/semantic-en.md

# SplitView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_PaneRoot` | `T:Avalonia.Controls.Panel@12.2.1` | internal-observable |

Source: ./controls/splitter/semantic-en.md

# Splitter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `dragger` | semantic-dragger | T:AtomUI.Theme.Styling.SplitterDraggerStyle | T:AtomUI.Controls.Primitives.Thumb@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `panel` | semantic-panel | T:AtomUI.Theme.Styling.SplitterPanelStyle | T:Avalonia.Controls.Control@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Splitter}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.SplitterPanel` `PART_SplitterPanel` (internal-observable)

Source: ./controls/statistic/semantic-en.md

# Statistic Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.StatisticContentStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.StatisticHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.StatisticPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.StatisticSuffixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `title` | semantic-title | T:AtomUI.Theme.Styling.StatisticTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `value` | semantic-value | T:AtomUI.Theme.Styling.StatisticValueStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:Statistic}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `HeaderLayout` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Skeleton`
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ContentLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValuePrefixAddOn` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValueSuffixAddOn` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/statistic-count-up/semantic-en.md

# StatisticCountUp Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:StatisticCountUp}`

- `T:Avalonia.Controls.TextBlock@12.2.1`

Source: ./controls/steps/semantic-en.md

# Steps Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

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

## Abstract template

`{x:Type atom:Steps}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3`
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)

Source: ./controls/steps-item/semantic-en.md

# StepsItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:StepsItem}`

- `T:AtomUI.Desktop.Controls.StepsItemLayoutPanel`
  - `T:AtomUI.Desktop.Controls.StepsPanelItemFrame` `ItemWrapper` (internal-observable)
  - `T:AtomUI.Desktop.Controls.StepsItemIndicator` `PART_Indicator` (internal-observable)
  - `T:AtomUI.Desktop.Controls.StepsItemSectionPanel` `Section` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SubHeaderPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Connector` (internal-observable)
  - `T:AtomUI.Desktop.Controls.StepsNavigationArrow` `NavigationArrow` (internal-observable)
  - `T:AtomUI.Desktop.Controls.StepsPanelArrow` `PanelArrow` (internal-observable)
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `NavigationActiveIndicator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/steps-progress-bar/semantic-en.md

# StepsProgressBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `body` | semantic-body | T:AtomUI.Theme.Styling.StepsProgressBarBodyStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.StepsProgressBarIndicatorStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `track` | semantic-track | T:AtomUI.Theme.Styling.StepsProgressBarTrackStyle | T:Avalonia.Controls.Shapes.Rectangle@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:StepsProgressBar}`

- `T:AtomUI.Controls.Commons.StepsProgressPanel@6.3.3` `PART_ProgressBody` (internal-observable)
  - `T:Avalonia.Controls.Canvas@12.2.1` `PART_ProgressIndicator` (internal-observable)
    - `T:Avalonia.Controls.LayoutTransformControl@12.2.1` `PART_LayoutTransformControl` (internal-observable)
      - `T:Avalonia.Controls.Label@12.2.1` `PART_PercentageLabel` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_ExceptionCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_SuccessCompletedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.Commons.ProgressInfoPresenter@6.3.3` `PART_ProgressInfoContentPresenter` (internal-observable)

Source: ./controls/submit-button/semantic-en.md

# SubmitButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/switch-knob/semantic-en.md

# SwitchKnob Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/switch-track/semantic-en.md

# SwitchTrack Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/tab-control/semantic-en.md

# TabControl Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TabControlContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `header` | semantic-header | T:AtomUI.Theme.Styling.TabControlHeaderStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.TabControlIndicatorStyle | T:Avalonia.Controls.Border@12.2.1 | single |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TabControlItemStyle | T:AtomUI.Desktop.Controls.TabItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:TabControl}`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:Avalonia.Controls.Panel@12.2.1` `PART_AlignWrapper` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1`
        - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
          - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
          - `T:AtomUI.Desktop.Controls.TabScrollViewer` `PART_TabsContainer` (internal-observable)
            - `T:Avalonia.Controls.Panel@12.2.1`
              - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
              - `T:Avalonia.Controls.Border@12.2.1` `PART_SelectedItemIndicator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1`

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedContentHost` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/tab-item/semantic-en.md

# TabItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `close` | semantic-close | T:AtomUI.Theme.Styling.TabItemCloseStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.TabItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | single |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.TabItemLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/tab-strip/semantic-en.md

# TabStrip Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TabStripItemStyle | T:AtomUI.Desktop.Controls.TabStripItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:TabStrip}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `AlignWrapper` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.DockPanel@12.2.1` `HeaderLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderStartExtraContent` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderEndExtraContent` (internal-observable)
        - `T:AtomUI.Desktop.Controls.TabScrollViewer` `PART_TabsContainer` (internal-observable)
          - `T:Avalonia.Controls.Panel@12.2.1`
            - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `PART_ItemsPresenter` (internal-observable)
            - `T:Avalonia.Controls.Border@12.2.1` `PART_SelectedItemIndicator` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ItemsPresenter` | `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` | internal-observable |
| `PART_SelectedItemIndicator` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_TabsContainer` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/tab-strip-item/semantic-en.md

# TabStripItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `close` | semantic-close | T:AtomUI.Theme.Styling.TabStripItemCloseStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.TabStripItemIconStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |
| `label` | semantic-label | T:AtomUI.Theme.Styling.TabStripItemLabelStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | single |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/tag/semantic-en.md

# Tag Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `close` | semantic-close | T:AtomUI.Theme.Styling.TagCloseStyle | T:AtomUI.Desktop.Controls.IconButton | single |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TagContentStyle | T:AtomUI.Desktop.Controls.TextBlock | single |  |  |  |  | `6.2.0` |
| `icon` | semantic-icon | T:AtomUI.Theme.Styling.TagIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | single |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.Tag`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.IconButton` `PART_CloseButton` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TextBlock` `TagTextLabel` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_CloseButton` | `T:AtomUI.Controls.Commons.AbstractIconButton@6.3.3` | internal-observable |
| `PART_CloseButtonHost` | `T:Avalonia.Controls.Decorator@12.2.1` | internal-observable |

Source: ./controls/text-area/semantic-en.md

# TextArea Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.TextAreaClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `count` | semantic-count | T:AtomUI.Theme.Styling.TextAreaCountStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `textarea` | semantic-textarea | T:AtomUI.Theme.Styling.TextAreaTextareaStyle | T:Avalonia.Controls.Presenters.TextPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TextArea`

- `T:AtomUI.Controls.InputAccessoryDockPanel@6.3.3`
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Desktop.Controls.TextAreaDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1` `ContentLayout` (internal-observable)
        - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
        - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ResizeHandle` `PART_ResizeHandle` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |

Source: ./controls/text-block/semantic-en.md

# TextBlock Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/text-box/semantic-en.md

# TextBox Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.TextBox`

- `T:AtomUI.Desktop.Controls.InputControlFrame` `PART_InputControlFrame` (internal-observable)
  - `T:AtomUI.Controls.Primitives.AdaptiveSpacingDockPanel@6.3.3` `ContentLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `InnerLeftContentPresenter` (internal-observable)
    - `T:AtomUI.Controls.InputAccessoryPanel@6.3.3`
      - `T:AtomUI.Desktop.Controls.RevealButton` `PART_RevealButton` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `FormFeedBack` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `InnerRightContentPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.ScrollViewer` `ScrollViewer` (internal-observable)
      - `T:Avalonia.Controls.Panel@12.2.1`
        - `T:AtomUI.Desktop.Controls.TextBlock` `Placeholder` (internal-observable)
        - `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` `PART_TextPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ScrollViewer` | `T:Avalonia.Controls.ScrollViewer@12.2.1` | internal-observable |
| `PART_TextPresenter` | `T:Avalonia.Controls.Presenters.TextPresenter@12.2.1` | internal-observable |

Source: ./controls/text-morph/semantic-en.md

# TextMorph Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/text-reveal/semantic-en.md

# TextReveal Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/text-shimmer/semantic-en.md

# TextShimmer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/text-tour-indicator/semantic-en.md

# TextTourIndicator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TextTourIndicator}`

- `T:Avalonia.Controls.TextBlock@12.2.1`

Source: ./controls/theme-config-provider/semantic-en.md

# ThemeConfigProvider Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/time-picker/semantic-en.md

# TimePicker Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.TimePickerClearStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.TimePickerInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `popup.column` | semantic-time-column | T:AtomUI.Theme.Styling.TimePickerPopupColumnStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.container` | semantic-popup-container | T:AtomUI.Theme.Styling.TimePickerPopupContainerStyle | T:Avalonia.Controls.DockPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.content` | semantic-time-content | T:AtomUI.Theme.Styling.TimePickerPopupContentStyle | T:Avalonia.Controls.Grid@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.TimePickerPopupFooterStyle | T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.item` | semantic-time-item | T:AtomUI.Theme.Styling.TimePickerPopupItemStyle | T:Avalonia.Controls.ListBoxItem@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TimePickerPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.TimePickerPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.TimePickerSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

Source: ./controls/time-view-cell/semantic-en.md

# TimeViewCell Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TimeViewCell}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/timeline/semantic-en.md

# Timeline Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TimelineItemStyle | T:AtomUI.Desktop.Controls.TimelineItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.TimelineItemContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemHeader` | semantic-item-header | T:AtomUI.Theme.Styling.TimelineItemHeaderStyle | T:Avalonia.Controls.StackPanel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.TimelineItemIconStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemRail` | semantic-item-rail | T:AtomUI.Theme.Styling.TimelineItemRailStyle | T:Avalonia.Controls.Border@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSection` | semantic-item-section | T:AtomUI.Theme.Styling.TimelineItemSectionStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.TimelineItemTitleStyle | T:AtomUI.Desktop.Controls.TextBlock | multiple |  |  | ✓ |  | `6.2.0` |
| `itemWrapper` | semantic-item-wrapper | T:AtomUI.Theme.Styling.TimelineItemWrapperStyle | T:Avalonia.Controls.Panel@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Timeline}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ScrollViewer` `ScrollViewer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)

Source: ./controls/timeline-item/semantic-en.md

# TimelineItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TimelineItem}`

- `T:AtomUI.Controls.Commons.TimelineItemPanel@6.3.3` `RootLayout` (internal-observable)
  - `T:AtomUI.Controls.Commons.TimelineSectionPanel@6.3.3` `Section` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `Header` (internal-observable)
      - `T:AtomUI.Desktop.Controls.TextBlock` `Label` (internal-observable)
    - `T:AtomUI.Controls.Commons.TimelineIndicator@6.3.3` `Indicator` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/timer-statistic/semantic-en.md

# TimerStatistic Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TimerStatistic}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderPresenter` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Skeleton`
      - `T:Avalonia.Controls.StackPanel@12.2.1` `ContentLayout` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValuePrefixAddOn` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ValueSuffixAddOn` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/toggle-icon-button/semantic-en.md

# ToggleIconButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.ToggleIconButton`

- `T:AtomUI.Controls.Primitives.PixelAlignedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_CheckedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_UnCheckedIconPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/toggle-switch/semantic-en.md

# ToggleSwitch Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `content` | semantic-content | T:AtomUI.Theme.Styling.ToggleSwitchContentStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  |  |  | `6.2.0` |
| `indicator` | semantic-indicator | T:AtomUI.Theme.Styling.ToggleSwitchIndicatorStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ToggleSwitch}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Controls.SwitchTrack@6.3.3` `PART_Track` (internal-observable)
  - `T:AtomUI.Controls.ToggleSwitchContentPanel@6.3.3` `PART_MainContainer` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_OnContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_OffContentPresenter` (internal-observable)
  - `T:AtomUI.Controls.SwitchKnob@6.3.3` `PART_SwitchKnob` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_SwitchKnob` | `T:AtomUI.Controls.SwitchKnob@6.3.3` | internal-observable |
| `PART_Track` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |

Source: ./controls/toggle-switch-content-panel/semantic-en.md

# ToggleSwitchContentPanel Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/tool-tip/semantic-en.md

# ToolTip Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `arrow` | semantic-arrow | T:AtomUI.Theme.Styling.ToolTipArrowStyle | T:AtomUI.Controls.ArrowIndicator@6.3.3 | optional |  |  |  |  | `6.2.0` |
| `container` | semantic-container | T:AtomUI.Theme.Styling.ToolTipContainerStyle | T:Avalonia.Controls.Border@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:ToolTip}`

- `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:ArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/tour/semantic-en.md

# Tour Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `popup.actions` | semantic-popup-actions | T:AtomUI.Theme.Styling.TourPopupActionsStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.close` | semantic-popup-close | T:AtomUI.Theme.Styling.TourPopupCloseStyle | T:Avalonia.Controls.Button@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.cover` | semantic-popup-cover | T:AtomUI.Theme.Styling.TourPopupCoverStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.description` | semantic-popup-description | T:AtomUI.Theme.Styling.TourPopupDescriptionStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.footer` | semantic-popup-footer | T:AtomUI.Theme.Styling.TourPopupFooterStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.header` | semantic-popup-header | T:AtomUI.Theme.Styling.TourPopupHeaderStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicator` | semantic-popup-indicator | T:AtomUI.Theme.Styling.TourPopupIndicatorStyle | T:Avalonia.Controls.Shapes.Ellipse@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.indicators` | semantic-popup-indicators | T:AtomUI.Theme.Styling.TourPopupIndicatorsStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.mask` | semantic-popup-mask | T:AtomUI.Theme.Styling.TourPopupMaskStyle | T:Avalonia.Controls.Control@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TourPopupRootStyle | T:AtomUI.Desktop.Controls.ArrowDecoratedBox |  |  | ✓ |  |  | `6.2.0` |
| `popup.section` | semantic-container | T:AtomUI.Theme.Styling.TourPopupSectionStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.title` | semantic-popup-title | T:AtomUI.Theme.Styling.TourPopupTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | optional |  | ✓ | ✓ |  | `6.2.0` |

## Abstract template

`{x:Type atom:Tour}`

- `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
  - `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:AbstractArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TourStepsView` `StepsView` (internal-observable)

Source: ./controls/tour-step/semantic-en.md

# TourStep Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TourStep}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `RootLayout` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1`
      - `T:Avalonia.Controls.DockPanel@12.2.1`
        - `T:AtomUI.Desktop.Controls.DialogCaptionButton` `CloseButton` (internal-observable)
        - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `Title` (internal-observable)
    - `T:Avalonia.Controls.StackPanel@12.2.1` `ContentLayout` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `CoverPresenter` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `DescriptionPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/transfer-list-item/semantic-en.md

# TransferListItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TransferListItem}`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.DockPanel@12.2.1` `ContentLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.CheckBox` `SelectedIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TransferRemoveItemButton` `RemoveButton` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/transfer-list-view/semantic-en.md

# TransferListView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/transfer-remove-item-button/semantic-en.md

# TransferRemoveItemButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/transfer-tree-view/semantic-en.md

# TransferTreeView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/transfer-tree-view-item/semantic-en.md

# TransferTreeViewItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:TransferTreeViewItem}`

- `T:Avalonia.Controls.StackPanel@12.2.1`
  - `T:AtomUI.Desktop.Controls.TransferTreeViewItemHeader` `Header` (internal-observable)
  - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `{x:Static atom:TreeViewItemThemeConstants.ChildrenViewportPart}` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Header` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/tree-select/semantic-en.md

# TreeSelect Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `clear` | semantic-clear | T:AtomUI.Theme.Styling.TreeSelectClearStyle | T:Avalonia.Controls.Button@12.2.1 |  |  |  |  |  | `6.2.0` |
| `content` | semantic-content | T:AtomUI.Theme.Styling.TreeSelectContentStyle | T:Avalonia.Controls.Panel@12.2.1 |  |  |  |  |  | `6.2.0` |
| `input` | semantic-input | T:AtomUI.Theme.Styling.TreeSelectInputStyle | T:AtomUI.Desktop.Controls.TextBox |  |  |  |  |  | `6.2.0` |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeSelectItemStyle | T:AtomUI.Desktop.Controls.Tag | multiple |  |  | ✓ |  | `6.2.0` |
| `itemContent` | semantic-item-content | T:AtomUI.Theme.Styling.TreeSelectItemContentStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `itemRemove` | semantic-item-remove | T:AtomUI.Theme.Styling.TreeSelectItemRemoveStyle | T:AtomUI.Desktop.Controls.IconButton |  |  |  |  |  | `6.2.0` |
| `placeholder` | semantic-placeholder | T:AtomUI.Theme.Styling.TreeSelectPlaceholderStyle | T:AtomUI.Desktop.Controls.TextBlock |  |  |  |  |  | `6.2.0` |
| `popup.list` | semantic-popup-list | T:AtomUI.Theme.Styling.TreeSelectPopupListStyle | T:Avalonia.Controls.Control@12.2.1 |  |  | ✓ | ✓ |  | `6.2.0` |
| `popup.listItem` | semantic-popup-list-item | T:AtomUI.Theme.Styling.TreeSelectPopupListItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  | ✓ | ✓ |  | `6.2.0` |
| `popup.root` | semantic-popup-root | T:AtomUI.Theme.Styling.TreeSelectPopupRootStyle | T:Avalonia.Controls.Border@12.2.1 |  |  | ✓ |  |  | `6.2.0` |
| `prefix` | semantic-prefix | T:AtomUI.Theme.Styling.TreeSelectPrefixStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 |  |  |  |  |  | `6.2.0` |
| `suffix` | semantic-suffix | T:AtomUI.Theme.Styling.TreeSelectSuffixStyle | T:Avalonia.Controls.StackPanel@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:TreeSelect}`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.TreeSelectAddOnDecoratedBox` `{x:Static atom:AddOnDecoratedBox.AddOnDecoratedBoxPart}` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:AtomUI.Desktop.Controls.TextBlock` `PlaceholderText` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectFilterTextBox` `PART_SingleFilterInput` (internal-observable)
      - `T:AtomUI.Desktop.Controls.SelectTagAwareTextBox` `SelectedItemsBox` (internal-observable)
  - `T:AtomUI.Desktop.Controls.Popup` `PART_Popup` (internal-observable)
    - `T:Avalonia.Controls.Border@12.2.1` `PopupFrame` (internal-observable)

Source: ./controls/tree-transfer/semantic-en.md

# TreeTransfer Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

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

## Abstract template

`{x:Type atom:TreeTransfer}`

- `T:Avalonia.Controls.Grid@12.2.1` `RootLayout` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TransferItemDecorator` `SourceDecoratorView` (internal-observable)
  - `T:AtomUI.Desktop.Controls.TransferItemDecorator` `TargetDecoratorView` (internal-observable)
    - `T:AtomUI.Desktop.Controls.TransferListView`
  - `T:Avalonia.Controls.StackPanel@12.2.1` `ActionsLayout` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `ToTargetButton` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Button` `ToSourceButton` (internal-observable)

Source: ./controls/tree-view/semantic-en.md

# TreeView Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TreeView`

- `T:Avalonia.Controls.Border@12.2.1` `Frame` (internal-observable)
  - `T:Avalonia.Controls.Panel@12.2.1`
    - `T:AtomUI.Desktop.Controls.ScrollViewer`
      - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `EmptyIndicator` (internal-observable)
    - `T:AtomUI.Desktop.Controls.Empty` `DefaultEmptyIndicator` (internal-observable)

Source: ./controls/tree-view-flyout-presenter/semantic-en.md

# TreeViewFlyoutPresenter Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.TreeViewFlyoutPresenter`

- `T:AtomUI.Desktop.Controls.ArrowDecoratedBox` `{x:Static atom:AbstractArrowDecoratedBox.ArrowDecoratorPart}` (internal-observable)
  - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)

Source: ./controls/tree-view-item/semantic-en.md

# TreeViewItem Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.TreeViewItemItemStyle | T:AtomUI.Desktop.Controls.TreeViewItem | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIcon` | semantic-item-icon | T:AtomUI.Theme.Styling.TreeViewItemItemIconStyle | T:AtomUI.Controls.IconPresenter@6.3.3 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemIndicator` | semantic-item-indicator | T:AtomUI.Theme.Styling.TreeViewItemItemIndicatorStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemSwitcher` | semantic-item-switcher | T:AtomUI.Theme.Styling.TreeViewItemItemSwitcherStyle | T:Avalonia.Controls.Primitives.ToggleButton@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `itemTitle` | semantic-item-title | T:AtomUI.Theme.Styling.TreeViewItemItemTitleStyle | T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |

## Abstract template

`AtomUI.Desktop.Controls.TreeViewItem`

- `T:Avalonia.Controls.Panel@12.2.1`
  - `T:AtomUI.Desktop.Controls.TreeViewItemDecoration` `PART_Decoration` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:AtomUI.Desktop.Controls.TreeViewItemHeader` `Header` (internal-observable)
    - `T:AtomUI.Controls.Primitives.ContentViewport@6.3.3` `PART_ChildrenViewport` (internal-observable)
      - `T:Avalonia.Controls.Presenters.ItemsPresenter@12.2.1` `ItemsPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Header` | `T:Avalonia.Controls.Control@12.2.1` | internal-observable |
| `PART_HeaderPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/tree-view-item-decoration/semantic-en.md

# TreeViewItemDecoration Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/upload/semantic-en.md

# Upload Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `item` | semantic-item | T:AtomUI.Theme.Styling.UploadItemStyle | T:Avalonia.Controls.Primitives.TemplatedControl@12.2.1 | multiple |  |  | ✓ |  | `6.2.0` |
| `list` | semantic-list | T:AtomUI.Theme.Styling.UploadListStyle | T:Avalonia.Controls.ItemsControl@12.2.1 | single |  |  |  |  | `6.2.0` |

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/upload-default-drop-area/semantic-en.md

# UploadDefaultDropArea Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:UploadDefaultDropArea}`

- `T:AtomUI.Controls.Primitives.DashedBorder@6.3.3` `Frame` (internal-observable)
  - `T:Avalonia.Controls.StackPanel@12.2.1`
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `HeaderContentPresenter` (internal-observable)
    - `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `SubHeaderContentPresenter` (internal-observable)

Source: ./controls/upload-drop-zone/semantic-en.md

# UploadDropZone Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:UploadDropZone}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/upload-trigger/semantic-en.md

# UploadTrigger Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`{x:Type atom:UploadTrigger}`

- `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` `PART_ContentPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/vertical-separator/semantic-en.md

# VerticalSeparator Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/watermark/semantic-en.md

# Watermark Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/window/semantic-en.md

# Window Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
| `PART_TransparencyFallback` | `T:Avalonia.Controls.Border@12.2.1` | internal-observable |
| `PART_VisualLayerManager` | `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` | internal-observable |

Source: ./controls/window-message-manager/semantic-en.md

# WindowMessageManager Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `listContent` | semantic-list-content | T:AtomUI.Theme.Styling.WindowMessageManagerListContentStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:WindowMessageManager}`

- `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` `PART_SurfaceHost` (internal-observable)
  - `T:Avalonia.Controls.Grid@12.2.1` `PART_StackHost` (internal-observable)
    - `T:Avalonia.Controls.Panel@12.2.1`
      - `T:Avalonia.Controls.Border@12.2.1` `PART_SecondBackplate` (internal-observable)
      - `T:Avalonia.Controls.Border@12.2.1` `PART_FirstBackplate` (internal-observable)
    - `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` `PART_Items` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Items` | `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` | internal-observable |

Source: ./controls/window-notification-manager/semantic-en.md

# WindowNotificationManager Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Semantic Parts

| Name | Selector | Style type | Contract type | Cardinality | Customization | Cross root | Runtime-created | Summary | Version |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `listContent` | semantic-list-content | T:AtomUI.Theme.Styling.WindowNotificationManagerListContentStyle | T:Avalonia.Controls.ItemsControl@12.2.1 |  |  |  |  |  | `6.2.0` |

## Abstract template

`{x:Type atom:WindowNotificationManager}`

- `T:Avalonia.Controls.Primitives.VisualLayerManager@12.2.1` `PART_SurfaceHost` (internal-observable)
  - `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` `PART_Items` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_Items` | `T:AtomUI.Desktop.Controls.FeedbackStackPresenter` | internal-observable |

Source: ./controls/window-title-bar/semantic-en.md

# WindowTitleBar Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

Source: ./controls/window-title-bar-button/semantic-en.md

# WindowTitleBarButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.WindowTitleBarButton`

- `T:AtomUI.Desktop.Controls.CaptionButtonFrame`
  - `T:AtomUI.Controls.IconPresenter@6.3.3` `IconPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |

Source: ./controls/window-title-bar-toggle-button/semantic-en.md

# WindowTitleBarToggleButton Semantic Structure

Generated file: produced from source documents, do not edit by hand. Change the control docs, public source surface, token types or generated data, Gallery ShowCase, or source structure instead.

## Abstract template

`AtomUI.Desktop.Controls.WindowTitleBarToggleButton`

- `T:AtomUI.Desktop.Controls.CaptionButtonFrame`
  - `T:Avalonia.Controls.Panel@12.2.1` `PART_RootLayout` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_CheckedIconPresenter` (internal-observable)
    - `T:AtomUI.Controls.IconPresenter@6.3.3` `PART_UnCheckedIconPresenter` (internal-observable)

## Template parts

These parts are internal-observable. Use Semantic Parts for customization.

| Name | Type | Stability |
| --- | --- | --- |
| `PART_ContentPresenter` | `T:Avalonia.Controls.Presenters.ContentPresenter@12.2.1` | internal-observable |
