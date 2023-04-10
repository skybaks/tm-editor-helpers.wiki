The display section has controls which can change the display of information in the map editor as well as the
visibility of additional windows.

* [Block Helpers](./Display#block-helpers)
* [Block Cursor](./Display#block-cursor)
* [Placement Grid](./Display#placement-grid)
* [Camera Mode](./Display#camera-mode)
* [Custom Palette](./Display#custom-palette)

![Display Section](./img/display/display-section.gif)

## Block Helpers

"Block helpers", sometimes also called "Clip helpers" are the brightly colored geometry that covers the connectors of
certain blocks. The display of these helpers can be toggled on or off using the "Block Helpers Off" checkbox.

![Comparison of Block Helpers On and Off](./img/display/block-helpers-comparison.gif)

The left side shows what blocks in the editor look like with the helpers enabled which is the default state of the
editor. On the right side is what you would see with the helpers turned off.

## Block Cursor

The block cursor is the partially transparent colored geometry surrounding the selected block before you place it. If
you do not want to see that as you build then you can enable the setting "Block Cursor Hidden" to turn it off.

![Comparison of Block Cursor On and Off](./img/display/block-cursor-comparison.gif)

The left side shows what a block with the cursor geometry looks like which is the default state of the editor. On the
right side is what you would see with the cursor hidden.

## Placement Grid

The placement grid, also called "Helpers" shows a visualization of the block grid across the entire building area. It
is very helpful for placing blocks on the grid when mapping in Freeblock Mode or in Item mode. The "Helpers" can be
turned on by selecting "Placement Grid On".

![Placement Grid](./img/display/placement-grid-options.gif)

The default "Helpers" have a white alpha layer that somewhat obstructs the map below the current elevation. Selecting
the "Transparent" option will remove this and leave only the grid.

> NOTE: You must change the vertical altitude at least one tick in order for the placement grid transparancy to update
> after you select or deselect it.

## Camera Mode

The camera mode selector lets you choose an alternate camera mode to view in the editor. The Orbital camera is the
default editor camera. It is rotated using the <kbd>NumPad2</kbd>/<kbd>NumPad8</kbd> for elevation and
<kbd>NumPad4</kbd>/<kbd>NumPad6</kbd> for direction. You can pan the Orbital camera by panning your mouse to the edge
of the screen. The Orbital camera can also be controlled using <kbd>Alt</kbd>+<kbd>LMB</kbd> to rotate,
<kbd>Alt</kbd>+<kbd>RMB</kbd> to pan, and <kbd>Alt</kbd>+<kbd>LMB</kbd>+<kbd>RMB</kbd> to raise and lower.

The Free camera has the same controls as the racing cam 7. It can be moved using the arrow keys, rotated using the
<kbd>RMB</kbd> button, and raise/lowered with <kbd>PG UP</kbd>/<kbd>PG DN</kbd>.

## Custom Palette

The Custom Palette allows you to build a "palette" of blocks, items, or macroblocks which you can quickly and easily
access. It can be helpful while building scenery where you need to repeatedly place from a small selection of objects.

It also has built in capability to randomize from inside your palette whenever you place an object. This could be
particularly helpful if you are placing different kinds of trees, bushes, rocks, or other natural objects and are
trying to create a semi-random distribution of different ones.

You can open the Custom Palette window by checking the box next to "Show Custom Palette Window" or from the Openplanet
top bar under **Plugins | Editor Helpers | Custom Palette**.
