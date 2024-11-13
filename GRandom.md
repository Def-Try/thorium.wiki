## About GRandom
GRandom is a library that generates RNG objects. These objects provide support for seeded generation of floats and ints

## Capability `random`

### Info
- ID: ![alt text][sh] `random`
- Accessed with: `thorium.grandom`

### Functions

`GRandom.New(seed: integer) -> Random` \
Creates new Random object

--------

## Class `Random`

![alt text][sh] `Random.New(self: Random, seed: integer) -> Random` \
Creates new Random object

![alt text][sh] `Random.GetSeed(self: Random) -> number` \
Get seed of Random object

![alt text][sh] `Random.SetSeed(self: Random, seed: integer) -> self: Random` \
Set seed on Random object

![alt text][sh] `Random.RandFloat(self: Random, min: number, max: number) -> number` \
Generates random float in range from min to max \
When max is not set, min argument becomes the max, and min is set to 0 \
When no arguments are specified, min becomes 0, max becomes 1

![alt text][sh] `Random.RandInt(self: Random, min: number, max: number) -> number` \
Generates random integer in range from min to max \
When max is not set, min argument becomes the max, and min is set to 0 \
When no arguments are specified, min becomes 0, max becomes 1

![alt text][sh] `Random.RandomFloat(self: Random) -> number` \
Generates random number in range from 0 to 1


[sv]: https://i.imgur.com/ms7VOvb.png "Server"
[sh]: https://i.imgur.com/OEu9WCI.png "Shared"
[cl]: https://i.imgur.com/Ob2t9EU.png "Client"