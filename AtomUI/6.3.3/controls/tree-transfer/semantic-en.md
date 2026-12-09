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
