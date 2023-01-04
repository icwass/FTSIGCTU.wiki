The "no-operation" instructions are Period Override instructions and both types of "blank" instruction. They do not contribute to the Instructions metric in cabinet puzzles, and they provide no vanilla function other than affecting the length of the tape loop.

These are either limited or unavailable in vanilla gameplay, but not anymore!

## [Period Override instructions]

#### Mod Setting: Allowing extra Period Overrides

In the vanilla game, the player can place at most one Period Override instruction in the instruction tape.

Placing more is **disabled** by default, but more can be placed when enabled in the mod settings.

![multiple-overrides](https://user-images.githubusercontent.com/64374645/200149140-aef6669f-4306-46ca-9845-8a4d51597d2e.PNG)

## The blank instructions

The vanilla game has two types of unnamed "blank" instructions that cannot be placed in the instruction tape without an external editor.

These types are now named, place-able, and have graphical differences.

### [Idle instructions]

![hotkey-idle](https://user-images.githubusercontent.com/64374645/200149646-51b9bb91-2c2e-4979-bc0c-33e28c04aafe.PNG)

Blank instructions of the first type appear in the vanilla game as empty spots in the compiled instruction tape outside of Repeat blocks. These instructions are renamed Idle instructions, and they keep the blank `idle.png` graphic from vanilla. They can be placed using the `B` hotkey (or the equivalent key, if using a keyboard mapping other than `QWERTY`).

### [Marker instructions]

![hotkey-marker](https://user-images.githubusercontent.com/64374645/200149649-d896a302-3598-42cd-97b7-a5fe2079b95e.PNG)

Blank instructions of the second type appear in the vanilla game as empty spots in the compiled instruction tape within Repeat blocks. FTSIGCTU takes care of this internally, so blank instructions of the second type now function as a variant of the first type. The instructions are renamed Marker instructions and now use a blue asterisk for their graphic. They can be placed using the `N` hotkey (or the equivalent key, if using a keyboard mapping other than `QWERTY`).

#### Mod Setting: Showing Idle and Marker instruction sources in the instruction tape.

The left side of the instruction tape contains sources for all the instruction types - using the mouse, the player can drag instructions from these sources onto the instruction tape. There isn't much room to add Idle and Marker instruction sources (shown below left), so they are placed in a position that may be visually unappealing (shown below right). Showing these Idle and Marker instruction sources is **enabled** by default, but this can be disabled in the mod settings if you want your workspace to look neat.

![drawing-sources-disabled](https://user-images.githubusercontent.com/64374645/200149110-c3785ec8-d3d0-4ff4-8184-3235b14497ef.PNG)
![drawing-sources-enabled](https://user-images.githubusercontent.com/64374645/200149111-12c0c001-b1a4-4252-88b2-cb2d908ad68b.png)

Note: this setting only affects whether the _sources_ are drawn - the instructions can always be placed using hotkeys.

