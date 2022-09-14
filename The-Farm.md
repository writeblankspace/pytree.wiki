The farm is inspired by turtlebyte's BowlBot farm in the TaylorBowl server.

What is the farm? The farm is the best (somewhat) risk-free way of earning ⚇! You plant crops with your ⚇, and you can help take care of the server's farm. After every Bloom, your crops will grow and you can harvest them to earn ⚇.

However, there's something called the Blight. where all the crops die. In other words, you loose all your planted ⚇.

## The Bloom

The Bloom is when all the crops grow by a certain multiplier. Initially, the Bloom chance is 1300.

There is a 1 in `{bloom_chance}` chance that the Bloom will occur for every message sent in the server. The multiplier of the Bloom is determined by the `{blight_strength}`.

## The Blight

The Blight is when all the crops die and all your planted ⚇ will be gone, except for those which have been strengthened. The formula for the Blight's chance is `50000 - {blight_strength}`.

There is a 1 in `{blight_chance}` chance that the Blight will occur for every message sent in the server. Every time it doesn't succeed, the Blight Strength increases.

## Farmer actions

Farmers can take care of their farm with these actions. They could alter the variables in the farm.

- **Watering:** changes your action to watering. This means that the Bloom will occur more often.
- **Strengthening:** changes your action to strengthening. This means that there will be more crops that are safe from the Blight.
- **Weeding:** changes your action to weeding. This means that the Blight has a higher chance of occurring, but also means that the plants will grow more during a Bloom.
- **Harvesting**: harvests all of your crops and turns them back into ⚇. Harvesting can only be done after a bot restart or a Blight.

Every Blight and bot restart, your actions are reset.