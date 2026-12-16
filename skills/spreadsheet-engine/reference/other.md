<!-- GENERATED FILE. Do not edit by hand. Regenerate with `npm run sync`. -->

# Other exported symbols

Generated from `@grid-is/spreadsheet-engine@19.2.1` (`dist/index.d.ts`). Every public symbol listed here exists in that version. If the installed version differs, read `node_modules/@grid-is/spreadsheet-engine/dist/index.d.ts` instead; it is the source of truth.

## class ActivateHiddenSheetError extends EditBlockedError

Thrown when {@link WorkbookView.setActiveSheetName} is asked to make a hidden or very hidden
sheet the active sheet. Show the sheet with {@link Workbook.setSheetHidden} first.

Excel's JavaScript API (Office.js) refuses the same request, with an `InvalidReference` error.

### name

```ts
name: string
```

### workbookName

```ts
workbookName: string
```

### new ActivateHiddenSheetError()

```ts
constructor(sheetName: string, workbookName: string)
```

## class ActiveSheetBlockedError extends EditBlockedError

Thrown when {@link Workbook.setSheetHidden} is asked to hide, or very hide, a visible sheet that
is the active sheet of a workbook view, or {@link Workbook.removeSheet} to remove a view's active
sheet. Make another sheet active with {@link WorkbookView.setActiveSheetName} in every view
where this sheet is active.

A workbook with no views has its first sheet active: that sheet cannot be hidden, though it can
be removed. Add a view with `workbook.views.add()` to make another sheet active.

Excel permits both edits: it hides or removes the sheet and makes a neighbouring sheet active
itself. Apiary leaves the choice of that sheet to the host.

### name

```ts
name: string
```

### workbookName

```ts
workbookName: string
```

### new ActiveSheetBlockedError()

```ts
constructor(sheetName: string, workbookName: string, operation: "hide" | "remove")
```

## class ArrayEditBlockedError extends EditBlockedError

Thrown when an edit would change part, but not all, of an array formula's range. Raised by:

- {@link Workbook.moveCells}, {@link Workbook.deleteCells} and {@link Workbook.insertCells}, for a
  CSE array
- data table creation ({@link Workbook.editCell} with `dt`), for a CSE array or a dynamic spill,
  as Excel's What-If > Data Table command refuses part of a CSE array; a result range covering
  all of an array replaces it, as in Excel

### name

```ts
name: string
```

### arrayRef

```ts
arrayRef: string
```

A1 range (no sheet prefix) of the array formula; the sheet is in `sheetName`.

### new ArrayEditBlockedError()

```ts
constructor(arrayRef: string, sheetName: string, operationDescription: string)
```

### type ChartGraphicInfo

```ts
type ChartGraphicInfo = {
  /** The graphic, as stored in the sheet's drawings. */
  graphic: GraphicChart;
  /**
   * Where the graphic sits. For a graphic in a group, an anchor of the group drawing's kind
   * around the graphic's own box, worked out through the group transforms.
   */
  anchor: GraphicAnchor;
  /** Whether the graphic is in a group; its position then can't be set. */
  grouped: boolean;
  /** The chart the graphic shows (`workbook.charts[graphic.chartId]`). */
  chart: Chart;
}
```

A chart graphic as {@link Graphics.getChart} reads it: copies, never the workbook's own objects.

## class ConditionalFormattingManager

Manages a workbook's conditional formatting rules.

### new ConditionalFormattingManager()

```ts
constructor(workbook: Workbook)
```

### get()

```ts
get(sheetName: string): CFRule[]
```

Returns copies of a sheet's conditional formatting, if any.

## class DifferentialStyles

Partial styles that store only the properties that should change.

### new DifferentialStyles()

```ts
constructor(styles: DifferentialStyle[])
```

### get()

```ts
get(index: number): DifferentialStyle | null
```

Returns a copy of the differential style at an index, or `null` if there is no differential
style at that index.

### getAll()

```ts
getAll(): DifferentialStyle[]
```

Returns copies of all differential styles.

### size

```ts
get size(): number
```

Returns the number of differential styles.

### type FilterOptions

```ts
type FilterOptions = {
  excludeReplies?: boolean;
  excludeResolved?: boolean;
}
```

## class Graphics

Operations on a sheet's graphics, reached as `sheet.graphics`; only chart graphics, for now. A
graphic is one object on the sheet, as Excel's Selection Pane lists them: a chart frame,
picture, shape or group. Its `id` is unique on the sheet. It sits in a drawing, the container
anchored to the sheet (`sheet.drawings`). A chart graphic shows a chart: the record
`workbook.charts[graphic.chartId]`. Methods take and return JSF, and copy both ways. Apiary
doesn't build charts: a client passes in a JSF chart.

### new Graphics()

```ts
constructor(sheet: WorkSheet, workbook: Workbook)
```

### getChart()

```ts
getChart(id: string): ChartGraphicInfo | null
```

The chart graphic `id`, where it sits, and the chart it shows; null if the sheet has no chart
graphic `id`, or the chart record it names is missing.

### addChart()

```ts
addChart(chart: Chart, anchor: GraphicAnchor, options?: {
    name?: string;
  } | null): GraphicChart
```

Add a chart to the sheet, in a new drawing of its own. Stores a copy of `chart` in
`workbook.charts` under a new key. The graphic's id is one more than the highest on the
sheet; its name, unless given, is "Chart N" with N one less than the id, as Excel names them.
A chart that has no axis for one of its scales is left out when the workbook is saved as XLSX.

Returns: a copy of the new graphic

### setChart()

```ts
setChart(id: string, chart: Chart): void
```

Replace the chart that graphic `id` shows with a copy of `chart`. A chart record shown by
several graphics changes for all of them.

### setPosition()

```ts
setPosition(id: string, anchor: GraphicAnchor): void
```

Move graphic `id`: replace its drawing's anchor with a copy of `anchor`.

### setName()

```ts
setName(id: string, name: string): void
```

Rename graphic `id`. Names need not be unique, as in Excel.

### delete()

```ts
delete(id: string): boolean
```

Delete graphic `id`: take it out of its group, and each group and the drawing that leaves
empty; ungroup a group left with one graphic, keeping that graphic where it was, and fit the
groups that are left around their content, as Excel does. The chart record it showed is
removed from `workbook.charts` once no graphic on any sheet shows it.

Returns: false if the sheet has no chart graphic `id`

## class LastVisibleSheetBlockedError extends EditBlockedError

Thrown when {@link Workbook.setSheetHidden} is asked to hide, or very hide, the only visible
sheet of a workbook, or {@link Workbook.removeSheet} to remove it. Excel refuses both too.
`sheetName` is the sheet that was to be hidden or removed.

### name

```ts
name: string
```

### new LastVisibleSheetBlockedError()

```ts
constructor(sheetName: string, operation: "hide" | "remove")
```

### type NonReferenceValue

```ts
type NonReferenceValue = CellValue | Lambda
```

A single value that is not a reference: what a cell has, or a lambda, as a defined name or a
LET name can have

### type PivotAddOptions

```ts
type PivotAddOptions = {
  /** An empty name generates the lowest free workbook-wide `PivotTableN` name. */
  name: string;
  sheetName: string;
  anchorRef: string;
  sourceSheetName: string;
  sourceRef: string;
  rowFields?: string[];
  colFields?: string[];
  dataFields?: Array<{
    name?: string;
    field: string;
    /** The measure's aggregation; Microsoft APIs call the same setting `summarizeBy`, while JSF stores it as `subtotal`. */
    aggregation?: PivotDataFieldAggregation;
  }>;
}
```

What {@link PivotManager.add} builds a pivot table from. `anchorRef` is the top-left cell of the
output on `sheetName`, written without a sheet prefix. The field lists name source columns by
header text (case-insensitive): a header may sit on the row or the column axis, not both, and may
back several data fields, each with its own `aggregation` (default `sum`) and display
name (default the label Excel derives, e.g. `Sum of Sales`).

## class PivotField

A handle on one pivot field, addressed by its index into the definition's `fields`. The table
hands back the same object on every lookup. A cache refresh that reorders the source columns
moves the handle with its column; one that drops the column marks it removed
({@link isRemoved}): it then reports the name it had, no placement and no items, and refuses
mutation. Mutators must run inside `PivotManager.update`.

### table

```ts
readonly table: PivotTable
```

### name

```ts
get name(): string
```

### sourceName

```ts
get sourceName(): string
```

### axis

```ts
get axis(): PivotFieldAxis | null
```

### isRemoved

```ts
get isRemoved(): boolean
```

### position

```ts
get position(): number
```

### showAll

```ts
get showAll(): boolean
```

### items

```ts
get items(): readonly PivotItem[]
```

### filters

```ts
get filters(): readonly PivotFieldFilter[]
```

Immutable descriptors, rebuilt on every read. Includes the manual filter synthesized from the
field's hidden items.

### setName()

```ts
setName(name: string): void
```

Rejects a caption equal, under {@link excelNameKey}, to one that another field of this table
stores, because Excel repairs such a workbook by dropping the pivot table. A caption equal to
another field's inherited cache name is allowed.

### setShowAll()

```ts
setShowAll(showAll: boolean): void
```

### setAxis()

```ts
setAxis(axis: PivotFieldAxis | null): void
```

Moves the field to the end of `axis`, or removes it from the pivot table with `null`.

Moving the field onto the page area from anywhere else removes its label, value, top/bottom
and date filters. Its hidden items stay hidden and keep filtering: as in Excel, the field then
allows selecting multiple items, and still does after it moves off the page area.

- `axis`: The axis to move the field to, or `null` to remove it from the pivot table

### setFilter()

```ts
setFilter(filter: PivotSettableFilter): void
```

Replaces the filter of the same kind this field already carried. A value filter and a
top/bottom filter share one slot in Excel, so setting either one replaces the other.

On a page field, or a field on no axis, a label, value or top/bottom filter is stored but does
not filter the table, as in Excel.

### clearFilters()

```ts
clearFilters(kind?: PivotFieldFilterKind): void
```

Removes this field's filters of `kind`, or all of them when `kind` is omitted. `kind` matches
exactly: clearing `'value'` leaves a top/bottom filter in place, and vice versa.

### setSort()

```ts
setSort(order: "ascending" | "descending", by?: PivotMeasure): void
```

Sorts by `by`'s values when a measure is given, by the field's own labels otherwise. A value
sort addresses its measure by position, so later measure removals renumber it.

### type PivotFieldFilter

```ts
type PivotFieldFilter = PivotLabelFilter | PivotValueFilter | PivotTopNFilter | PivotManualFilter | PivotOpaqueFilter
```

### type PivotFieldFilterKind

```ts
type PivotFieldFilterKind = "label" | "value" | "topN" | "manual" | "date" | "unknown"
```

## class PivotItem

A handle on one item (a distinct value, or a grouped bucket) of a {@link PivotField}, addressed
by the item's position in the cache field's item list. The field hands back the same object on
every lookup. A cache refresh that rebuilds the field's items marks the handle removed
({@link isRemoved}): it then still reports the last state it had, and refuses mutation. Mutators
must run inside `PivotManager.update`.

### field

```ts
readonly field: PivotField
```

### value

```ts
get value(): CellValue
```

### caption

```ts
get caption(): string
```

### hidden

```ts
get hidden(): boolean
```

### expanded

```ts
get expanded(): boolean
```

### isRemoved

```ts
get isRemoved(): boolean
```

### setCaption()

```ts
setCaption(name: string): void
```

### setHidden()

```ts
setHidden(hidden: boolean): void
```

### setExpanded()

```ts
setExpanded(expanded: boolean): void
```

### type PivotLabelFilter

```ts
type PivotLabelFilter = {
  kind: "label";
  condition: PivotLabelFilterCondition;
  /** Negates `condition`. */
  exclusive?: boolean;
  /** Operand for every condition except `between`. */
  value?: string;
  /** Required for `between`; ignored otherwise. */
  lowerBound?: string;
  upperBound?: string;
}
```

### type PivotLabelFilterCondition

```ts
type PivotLabelFilterCondition = "equals" | "beginsWith" | "endsWith" | "contains" | "greaterThan" | "greaterThanOrEqual" | "lessThan" | "lessThanOrEqual" | "between"
```

### type PivotManualFilter

```ts
type PivotManualFilter = {
  kind: "manual";
  /** The items left visible. Every other item of the field is hidden. */
  selected: readonly PivotItem[];
}
```

## class PivotMeasure

A handle on one data field ("measure") of a pivot table, addressed by its definition entry, so it
survives reordering and a cache refresh alike. {@link remove}, or a refresh that drops the source
column, marks it removed ({@link isRemoved}), after which it refuses mutation. Mutators must run
inside `PivotManager.update`.

### table

```ts
readonly table: PivotTable
```

### field

```ts
readonly field: PivotField
```

### name

```ts
get name(): string
```

### position

```ts
get position(): number
```

### isRemoved

```ts
get isRemoved(): boolean
```

### aggregation

```ts
get aggregation(): PivotDataFieldAggregation
```

### showDataAs

```ts
get showDataAs(): PivotMeasureShowDataAs | null
```

### numberFormat

```ts
get numberFormat(): string | undefined
```

### setName()

```ts
setName(name: string): void
```

### setAggregation()

```ts
setAggregation(aggregation: PivotDataFieldAggregation): void
```

### setShowDataAs()

```ts
setShowDataAs(value: PivotMeasureShowDataAs | null): void
```

### setNumberFormat()

```ts
setNumberFormat(format: string | undefined): void
```

### remove()

```ts
remove(): void
```

### type PivotMeasureShowDataAs

```ts
type PivotMeasureShowDataAs = {
  mode: PivotShowDataAs;
  baseField?: PivotField;
  baseItem?: number;
}
```

A measure's "show data as" mode, with the base field and item the relative modes read.

## class PivotNameConflictError extends Error

A pivot table name is already used on the same sheet, compared as Excel compares names.

### name

```ts
name: string
```

### pivotTableName

```ts
pivotTableName: string
```

### sheetName

```ts
sheetName: string
```

### new PivotNameConflictError()

```ts
constructor(pivotTableName: string, sheetName: string)
```

### type PivotOpaqueFilter

```ts
type PivotOpaqueFilter = {
  kind: "date" | "unknown";
  type: PivotFilterType;
  value?: string;
  lowerBound?: string;
  upperBound?: string;
}
```

A stored filter Apiary reports but does not evaluate: date, OLAP and unresolvable filters.

### type PivotSettableFilter

```ts
type PivotSettableFilter = PivotLabelFilter | PivotValueFilter | PivotTopNFilter | PivotManualFilter
```

The subset `setFilter` accepts. Opaque filters are read-only: rejection is a type error.

## class PivotSourceInvalidError extends Error

A pivot table was added on a source that is not a readable worksheet range.

### name

```ts
name: string
```

### pivotTableName

```ts
pivotTableName: string
```

### reason

```ts
reason: string
```

### new PivotSourceInvalidError()

```ts
constructor(pivotTableName: string, reason: string)
```

### type PivotTopNFilter

```ts
type PivotTopNFilter = {
  kind: "topN";
  measure: PivotMeasure;
  condition: "top" | "bottom";
  selection: PivotTopNSelection;
  threshold: number;
}
```

A top/bottom filter. `setFilter` treats this and {@link PivotValueFilter} as one slot:
writing either replaces the other.

### type PivotTopNSelection

```ts
type PivotTopNSelection = "items" | "percent" | "sum"
```

### type PivotValueFilter

```ts
type PivotValueFilter = {
  kind: "value";
  /** Must belong to this pivot table. */
  measure: PivotMeasure;
  condition: PivotValueFilterCondition;
  exclusive?: boolean;
  value?: number;
  lowerBound?: number;
  upperBound?: number;
}
```

### type PivotValueFilterCondition

```ts
type PivotValueFilterCondition = "equals" | "greaterThan" | "greaterThanOrEqual" | "lessThan" | "lessThanOrEqual" | "between"
```

## class RecalculationInProgressError extends Error

Thrown when a change to the model is attempted while the model is recalculating, such as from a
`metrics` or `recalcEvent` listener. Those listeners run mid-recalculation, where a change would
make the recalculation compute wrong values.

### name

```ts
name: string
```

### operation

```ts
operation: string
```

The refused method or property, such as `'editCell'`.

### new RecalculationInProgressError()

```ts
constructor(operation: string)
```

- `operation`: name of the refused method or property

## class RewriteRefusedError extends Error

Error thrown when the formula rewriter refuses a rewrite, rather than failing to parse the
formula (a {@link FormulaSyntaxError}): for example, for a rename target that cannot be written
into a reference, or a bounded-rectangle insert or delete with no shift direction. The message
says what was refused.

### name

```ts
name: string
```

### formula

```ts
formula: string
```

The formula whose rewrite was refused.

### new RewriteRefusedError()

```ts
constructor(message: string, formula: string, options?: ErrorOptions)
```

### type SetDefinedNameOptions

```ts
type SetDefinedNameOptions<AbortOnError extends true | false = false> = {
  /**
   * Sheet to scope the name to, or null for workbook scope.
   * @default null
   */
  sheet?: WorkSheet | null;
  /**
   * Return null and make no change if the formula has any errors, rather than making the defined
   * name anyway and recording the error with `addError`; or if the formula parser refuses to name
   * the first sheet in it (see `qualifyUnprefixedReferences`), rather than throwing.
   * @default false
   */
  abortOnError?: AbortOnError;
  /**
   * Validate the formula here. Set false only if the caller takes that on itself.
   * @default true
   */
  validateNow?: boolean;
  /**
   * Name a sheet explicitly where the formula leaves it out: the first sheet, in any reference of
   * a workbook-scoped name that names an address but no sheet; and the name's own sheet, in any
   * unqualified name of a sheet-scoped name that the sheet has a name for. Also qualify by the
   * workbook each name qualified by a sheet where it reads the workbook-scoped name. Set false to
   * store the formula exactly as given.
   *
   * A name stored as `Sheet1!x` names that sheet's own `x` alone. So with false, such a name now
   * reads `#NAME?` while the sheet has no `x`, also beside a workbook-scoped `x`. Previously, it
   * read the workbook-scoped `x`.
   * @default true
   */
  qualifyUnprefixedReferences?: boolean;
}
```

### type StylePatch

```ts
type StylePatch = {
  [K in keyof StyleRelaxed]?: StyleRelaxed[K] | null;
}
```

### type UnsupportedFeature

```ts
type UnsupportedFeature = {
  /** Identifier of the feature. */
  tag: UnsupportedFeatureTag;
  /** What kind of thing is lost. */
  category: UnsupportedFeatureCategory;
  /** What the feature is, in a sentence or two of English. */
  description: string;
}
```

A feature of the source file that is known to be missing from the workbook.

### type UnsupportedFeatureCategory

```ts
type UnsupportedFeatureCategory = keyof typeof UNSUPPORTED_FEATURE_CATEGORIES
```

What kind of thing is lost: behaviour, content, appearance or view.

### type UnsupportedFeatureTag

```ts
type UnsupportedFeatureTag = UnsupportedTag
```

Identifier of an unsupported feature, as the converter reports it.

### function formulaForDisplay()

```ts
function formulaForDisplay(formula: string): string
```

A formula as it should be shown to a user: the stored text without the storage prefixes on its
function calls and name references, as a formula bar shows it. The rest of the text is
unchanged.

The prefixes are part of what a stored formula means (`_xleta.SUM` is the function, an
unprefixed `SUM` a name), so the result is for display only, not for storage or re-entry: two
formulas that mean different things can display alike.

- `formula`: stored formula text, with or without a leading `=`

Returns: the formula with each storage prefix removed

### function isDateFormat()

```ts
function isDateFormat(numberFormat: string | undefined): boolean
```

Whether a number format string formats its value as a date, matching what Excel treats as one.

True when the format carries a date component --- a day or year token, as in `yyyy-mm-dd` or
`d mmm`. False for a plain numeric format, and false for a time-only format such as `hh:mm`:
numfmt's own `isDateFormat` counts those as date formats, this one does not.

