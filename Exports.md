# react-hook-window

## Table of contents

### Interfaces

- [ListRenderedRange](../wiki/ListRenderedRange)
- [UseInfiniteLoaderOptions](../wiki/UseInfiniteLoaderOptions)
- [UseWindowedListOptions](../wiki/UseWindowedListOptions)
- [UseWindowedListResult](../wiki/UseWindowedListResult)

### Type aliases

- [InitialListScroll](../wiki/Exports#initiallistscroll)
- [ListLayout](../wiki/Exports#listlayout)
- [ScrollPosition](../wiki/Exports#scrollposition)

### Functions

- [useInfiniteLoader](../wiki/Exports#useinfiniteloader)
- [useWindowedList](../wiki/Exports#usewindowedlist)

## Type aliases

### InitialListScroll

Ƭ **InitialListScroll**: `number` \| { `index`: `number` ; `position?`: [`ScrollPosition`](../wiki/Exports#scrollposition)  }

#### Defined in

[use-windowed-list.ts:99](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L99)

___

### ListLayout

Ƭ **ListLayout**: ``"vertical"`` \| ``"horizontal"`` \| ``"horizontal-rtl"``

#### Defined in

[use-windowed-list.ts:97](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L97)

___

### ScrollPosition

Ƭ **ScrollPosition**: ``"auto"`` \| ``"smart"`` \| ``"center"`` \| ``"end"`` \| ``"start"``

Defines scroll position:

- `auto` scroll as little as possible to ensure the item is visible.
  If the item is already visible, it won't scroll at all.

- `smart` If the item is already visible, don't scroll at all.
  If it is less than one viewport away, scroll as little as possible
  so that it becomes visible. If it is more than one viewport away,
  scroll so that it is centered within the list.

- `center` center align the item within the list.

- `end` align the item to the end of the list
  (the bottom for vertical lists or the right for horizontal lists).

- `start` align the item to the beginning of the list
  (the top for vertical lists or the left for horizontal lists).

#### Defined in

[scroll-position.ts:22](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/scroll-position.ts#L22)

## Functions

### useInfiniteLoader

▸ `Const` **useInfiniteLoader**(`__namedParameters`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | [`UseInfiniteLoaderOptions`](../wiki/UseInfiniteLoaderOptions) |

#### Returns

`void`

#### Defined in

[use-infinite-loader.ts:49](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-infinite-loader.ts#L49)

___

### useWindowedList

▸ `Const` **useWindowedList**<`E`\>(`__namedParameters`): [`UseWindowedListResult`](../wiki/UseWindowedListResult)<`E`\>

Title foo

#### Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends `HTMLElement` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | [`UseWindowedListOptions`](../wiki/UseWindowedListOptions) |

#### Returns

[`UseWindowedListResult`](../wiki/UseWindowedListResult)<`E`\>

#### Defined in

[use-windowed-list.ts:171](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L171)
