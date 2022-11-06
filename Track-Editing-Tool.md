By pointing with the cursor and using the `SHIFT` and `G` keyboard keys, you can easily merge, split, reverse or even disjoin track, and these changes are included in the solution editor's undo/redo history.

The graphics used to highlight hexes are affected by the "Use thicker lines when highlighting hexes" mod setting.

## Merge
![track-before-merge](https://user-images.githubusercontent.com/64374645/186297489-97c19327-edac-48ed-8442-b74156bee825.PNG)
![track-after-merge](https://user-images.githubusercontent.com/64374645/186297532-280e32b4-0c4b-436b-9457-301f6065502c.PNG)

You can merge two track parts into one if the (+) end of one track is adjacent to the (-) end of the other.

To merge two track parts:
1. Hover the cursor over one of the ends, then hold `G`. The hex will be highlighted with a pulsing orange graphic.
2. Move the cursor towards the other hex. A second orange highlight will appear (the first graphic above).
3. Release the `G` key to merge the track (the second graphic above).

## Split
![track-before-split](https://user-images.githubusercontent.com/64374645/186297622-9c9ed82d-20c4-4536-9e3f-57c1df3cd318.PNG)
![track-after-split](https://user-images.githubusercontent.com/64374645/186297623-57328a9c-58d6-4922-bb93-4f02a89bc0d8.PNG)

You can split one track into two wherever the track has two sequential hexes that are adjacent.

To split a track part:
1. Hover the cursor over one of the hexes, then hold `G` while also holding `SHIFT`. The hex will be highlighted with a pulsing orange graphic.
2. Move the cursor towards the other hex. A second orange highlight will appear (the first graphic above).
3. Release the `G` key to split the track (the second graphic above).

## Reverse
![track-before-reverse](https://user-images.githubusercontent.com/64374645/186300749-20bc30c8-31c4-4064-a89b-dfd7e3770638.PNG)
![track-after-reverse](https://user-images.githubusercontent.com/64374645/186300751-dc17cbd3-c43c-4e5b-8969-c0f5f96ce81c.PNG)

You can reverse the orientation of any track part, swapping the (+) and (-) ends.

To reverse a track part:
1. Hover the cursor over one of the ends, then hold `G`. The hex will be highlighted with a pulsing orange graphic (the second graphic above).
2. Release the `G` key to reverse the track (the second graphic above).

#### Mod Setting: Reversing Arms

The second graphic above also shows that, when reversing a track, all arms on that track will have their 'Advance' and 'Retreat' instructions inverted.

This feature is **enabled** by default, but it can be disabled in the mod settings.

## [Disjoin]

![track-before-disjoin](https://user-images.githubusercontent.com/64374645/186299565-1956eb52-dbfe-4a25-8427-48dd3f812428.PNG)
![track-after-disjoin](https://user-images.githubusercontent.com/64374645/186299569-68bc1eaf-b341-47ab-9b9c-516c8a91dbc4.PNG)

You can create disjointed track (also called 'quantum track') by deleting any hex in the track part.

To disjoin a track part:
1. Hover the cursor over one of the ends, then hold `G` while also holding `SHIFT`. The hex will be highlighted with a pulsing orange graphic (the first graphic above).
2. Release the `G` key to delete the highlighted track hex (the second graphic above).

#### Mod Setting: Allowing Disjointed Tracks

In the vanilla game, disjointed track can only be created with an external solution editor.

Making disjointed track is **disabled** by default, but it can be enabled in the mod settings.


