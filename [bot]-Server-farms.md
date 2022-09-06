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

**Watering:** changes your action to watering (see formulae below). This means that the Bloom will occur more often.

**Strengthening:** changes your action to strengthening (see formulae below). This means that there will be more crops that are safe from the Blight.

**Weeding:** changes your action to weeding (see formulae below). This means that the Blight has a higher chance of occurring, but also means that the plants will grow more during a Bloom.

Every Blight and bot restart, your actions are reset.

## Farm variables

Here are the variables used in the farm. This isn't the exact code, but it will give you a good idea of how the farm works.

```py
# watering_farmers, strengthening_farmers, and weeding_farmers are the farmers that are doing those actions
# x ** y is the same as x ^ y (to the power of)

# variable list:
# - bloom chance
# - strengthened_crops
# - blight_strength
# - blight_chance

def find_bloom():
    bloom_chance = 1300 * (0.95 ** watering_farmers)

def find_strengthened():
    strengthened_crops = strengthening_farmers

# the blight is a bit more complicated.

def init_blight():
    blight_strength = 1

def find_blight():
    blight_strength = blight_strength * (1.10 ** weeding_farmers)
    blight_chance = 50000 - blight_strength

def blight_loop():
    """ this loops regularly """
    if random.randint(1, blight_chance) == 1:
        # the blight happens
        blight_strength = 0
        # and other stuff happens too but this is essentially what happens
    else:
        # the blight is nearrinnggg
        blight_strength += 1   
```
