# Interface: UseWindowedListOptions

## Table of contents

### Properties

- [containerIsScrollingDebounceInterval](../wiki/UseWindowedListOptions#containerisscrollingdebounceinterval)
- [containerOnScrollThrottleInterval](../wiki/UseWindowedListOptions#containeronscrollthrottleinterval)
- [containerSize](../wiki/UseWindowedListOptions#containersize)
- [initialScroll](../wiki/UseWindowedListOptions#initialscroll)
- [itemCount](../wiki/UseWindowedListOptions#itemcount)
- [itemSize](../wiki/UseWindowedListOptions#itemsize)
- [layout](../wiki/UseWindowedListOptions#layout)
- [overscanCount](../wiki/UseWindowedListOptions#overscancount)

### Methods

- [onItemsRendered](../wiki/UseWindowedListOptions#onitemsrendered)

## Properties

### containerIsScrollingDebounceInterval

• `Optional` **containerIsScrollingDebounceInterval**: `number`

#### Defined in

[use-windowed-list.ts:141](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L141)

___

### containerOnScrollThrottleInterval

• `Optional` **containerOnScrollThrottleInterval**: `number`

#### Defined in

[use-windowed-list.ts:140](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L140)

___

### containerSize

• **containerSize**: `number`

A size of the container which determine the number of items visible at any given time.
Represents either hight for vertical or width for horizontal containers.

#### Defined in

[use-windowed-list.ts:113](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L113)

___

### initialScroll

• `Optional` **initialScroll**: [`InitialListScroll`](../wiki/Exports#initiallistscroll)

#### Defined in

[use-windowed-list.ts:139](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L139)

___

### itemCount

• **itemCount**: `number`

A total count of items.

#### Defined in

[use-windowed-list.ts:124](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L124)

___

### itemSize

• **itemSize**: `number` \| (`index`: `number`) => `number`

A size of an item.
Can take a number representing constant items' size or
a function returning an item's size by its index for variable size items.
Represents either hight for vertical or width for horizontal containers.

#### Defined in

[use-windowed-list.ts:120](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L120)

___

### layout

• `Optional` **layout**: [`ListLayout`](../wiki/Exports#listlayout)

#### Defined in

[use-windowed-list.ts:138](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L138)

___

### overscanCount

• `Optional` **overscanCount**: `number`

The number of items to render outside of the visible area.

It's important to set the value to a number greater than 0
to make it possible to focus via tab button on the next
or previous not yet visible items.

Setting the value too high will degrade performance but keeping
the value reasonably low could improve UX by pre-rendering not yet visible items.

**`default`** 1

#### Defined in

[use-windowed-list.ts:137](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L137)

## Methods

### onItemsRendered

▸ `Optional` **onItemsRendered**(`renderedRange`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `renderedRange` | [`ListRenderedRange`](../wiki/ListRenderedRange) |

#### Returns

`void`

#### Defined in

[use-windowed-list.ts:142](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L142)
