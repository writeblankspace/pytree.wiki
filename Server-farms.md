The farm is inspired by turtlebyte's BowlBot farm in the TaylorBowl server.

What is the farm? The farm is the best (somewhat) risk-free way of earning ⚇! You plant crops with your ⚇, and you can help take care of the server's farm. After every Bloom, your crops will grow and you can harvest them to earn ⚇.

However, there's something called the Blight. where all the crops die. In other words, you loose all your planted ⚇.

## The Bloom: when the crops grow

The Bloom is when all the crops grow by a certain multiplier. Initially, the Bloom chance is 1300.

There is a 1 in `{bloom_chance}` chance that the Bloom will occur for every message sent in the server. The multiplier of the Bloom is determined by the `{blight_strength}`. All actions are available after a Bloom.

## The Blight: the tragedy when the crops die

The Blight is when all the crops die and all your planted ⚇ will be gone, except for those which have been strengthened. The formula for the Blight's chance is `50000 - {blight_strength}`. 

There is a 1 in `{blight_chance}` chance that the Blight will occur for every message sent in the server. Every time it doesn't succeed, the Blight Strength increases.

## Farmer actions: taking care of your farm

Farmers can take care of their farm with these actions. They could alter the variables in the farm.

**Watering:** multiplies the `{bloom_chance}` by 0.95. This means that the Bloom will occur more often.
**Strengthening:** adds 1% to the `{strengthened_crops}` percentage. This means that there will be more crops that are safe from the Blight.
**Weeding:** multiplies the `{blight_strength}` by 1.10. This means that the Blight has a higher chance of occurring, but also means that the plants will grow more during a Bloom.

## Farm variables

Here are the variables used in the farm. Note that these aren't the exact variable names!

```py
# watering_farmers, strengthening_farmers, and weeding_farmers are the farmers that are doing those actions
# x ** y is the same as x ^ y (to the power of)
bloom_chance = 1300 * (0.95 ** watering_farmers)
strengthened_crops = strengthening_farmers
blight_strength = blight_strength * (1.10 ** weeding_farmers) # blight strength increments regularly
blight_chance = 50000 - blight_strength
