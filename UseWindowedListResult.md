# Interface: UseWindowedListResult<E\>

## Type parameters

| Name | Type |
| :------ | :------ |
| `E` | extends `HTMLElement` |

## Hierarchy

- [`ListRenderedRange`](../wiki/ListRenderedRange)

  ↳ **`UseWindowedListResult`**

## Table of contents

### Properties

- [container](../wiki/UseWindowedListResult#container)
- [endSpace](../wiki/UseWindowedListResult#endspace)
- [indexes](../wiki/UseWindowedListResult#indexes)
- [isScrolling](../wiki/UseWindowedListResult#isscrolling)
- [overscanStart](../wiki/UseWindowedListResult#overscanstart)
- [overscanStop](../wiki/UseWindowedListResult#overscanstop)
- [startSpace](../wiki/UseWindowedListResult#startspace)
- [visibleStart](../wiki/UseWindowedListResult#visiblestart)
- [visibleStop](../wiki/UseWindowedListResult#visiblestop)

### Methods

- [scrollTo](../wiki/UseWindowedListResult#scrollto)
- [scrollToItem](../wiki/UseWindowedListResult#scrolltoitem)
- [setRef](../wiki/UseWindowedListResult#setref)

## Properties

### container

• **container**: ``null`` \| `E`

A container node.

#### Defined in

[use-windowed-list.ts:153](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L153)

___

### endSpace

• **endSpace**: `number`

#### Defined in

[use-windowed-list.ts:158](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L158)

___

### indexes

• **indexes**: `number`[]

#### Defined in

[use-windowed-list.ts:159](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L159)

___

### isScrolling

• **isScrolling**: `boolean`

#### Defined in

[use-windowed-list.ts:160](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L160)

___

### overscanStart

• **overscanStart**: `number`

#### Inherited from

[ListRenderedRange](../wiki/ListRenderedRange).[overscanStart](../wiki/ListRenderedRange#overscanstart)

#### Defined in

[use-windowed-list.ts:91](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L91)

___

### overscanStop

• **overscanStop**: `number`

#### Inherited from

[ListRenderedRange](../wiki/ListRenderedRange).[overscanStop](../wiki/ListRenderedRange#overscanstop)

#### Defined in

[use-windowed-list.ts:92](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L92)

___

### startSpace

• **startSpace**: `number`

A blank space before the first visible item.

#### Defined in

[use-windowed-list.ts:157](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L157)

___

### visibleStart

• **visibleStart**: `number`

#### Inherited from

[ListRenderedRange](../wiki/ListRenderedRange).[visibleStart](../wiki/ListRenderedRange#visiblestart)

#### Defined in

[use-windowed-list.ts:93](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L93)

___

### visibleStop

• **visibleStop**: `number`

#### Inherited from

[ListRenderedRange](../wiki/ListRenderedRange).[visibleStop](../wiki/ListRenderedRange#visiblestop)

#### Defined in

[use-windowed-list.ts:94](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L94)

## Methods

### scrollTo

▸ **scrollTo**(`px`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `px` | `number` |

#### Returns

`void`

#### Defined in

[use-windowed-list.ts:162](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L162)

___

### scrollToItem

▸ **scrollToItem**(`index`, `position?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |
| `position?` | [`ScrollPosition`](../wiki/Exports#scrollposition) |

#### Returns

`void`

#### Defined in

[use-windowed-list.ts:163](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L163)

___

### setRef

▸ **setRef**(`node`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `node` | ``null`` \| `E` |

#### Returns

`void`

#### Defined in

[use-windowed-list.ts:161](https://github.com/owanturist/react-hook-window/blob/90f3e35/lib/src/use-windowed-list.ts#L161)
