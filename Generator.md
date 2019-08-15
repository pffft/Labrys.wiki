The Generator is the primary entry point for Labrys dungeon generation. Generator is a singleton Monobehavior, which runs the main `Generate()` method when the `Start()` method is called by Unity.

### Generate method

Here's a general overview of the algorithm.

1. Load in every `Feature` we know about (currently a static list, but later we'll have a better solution).
2. Initialize the starting room (currently a single `Tile`, but later we'll have a hook for choosing the start).
3. Pick some ending condition for generation. Right now this condition is just "count to 100", but will be customizable later.
4. While the ending condition is not met:
    1. Pick the next `Feature` (using the specified instance of [`IFeatureSelector`](https://github.com/pffft/Labrys/wiki/IFeatureSelector)). 
    2. Pick a position to try to place the selected `Feature` (using an [`IPositionSelector`](https://github.com/pffft/Labrys/wiki/IPositionSelector)). 
    3. Compute every possible way the given `Feature` can be placed at the selected position. A `Feature` can have multiple external connection points, and there are multiple orientations a `Feature` can have. This computation does the heavy lifting and finds every way a `Feature` can be placed, and stores these results in a `List<Feature.Configuration>`.
    4. Pick one of the valid `Configuration`s (using an `IConfigurationSelector`).