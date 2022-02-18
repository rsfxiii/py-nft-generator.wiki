## Current Token Rarity Distribution

Currently, in the config `layers` object of `config.py`, a static list exists in the layer object called `rarities`. Each item in the list correlates to the "weight" of an item in its integer value, which is a percentage determining its __frequency__ of minting.

```python
layers = [
    {
        'id': 1,
        'folder': 'Background',
        'rarities': [3, 14, 14, 14, 14, 14, 3, 8, 8, 8]

    },
    {
        'id': 2,
        'folder': 'Body',
        'rarities': [1, 10, 65, 20, 4]
    }
```

In this config snippet, 3% is the minting frequency of the `Background` layer's first asset item. This item, and the 7th item, are both tied for the lowest value in the layer rarities, making them the most rare asset files in the layer.

In this snippet, the following is also true:
- The `id` attribute of each layer determines its layer placement in the background vs. foreground (1 being the most background position).
- The `folder` determines the case-sensitive directory name in which to expect the following layer asset files.
- The sum total of a given `rarities` list must be `100` exactly, representing 100% drop-rate coverage.

For the sake of conversation, I will refer to this current scheme as the __static map attribution__, because we are currently using the static `rarities` list to implicitly map to the placement of asset files and _attribute_ their rarity. This document is intended to discuss multiple potential co-existing, or optional methods of attributing rarity that might give us more flexibility in usage.

### Thoughts on Static Map Attribution

__Pro:__ Takes advantage of the reality that each file asset within a given layer has unique content that warrants decided frequency.
- Not all assets are treated the same, because some _look_ better, and that makes them more valuable and worthy of rarity.

__Neutral:__ Rarity is a discrete value, rather than a categorical one. Each rarity weight is in-essence its own 'rarity' tier, the lowest integer being the most rare. However, rarity could also be defined categorically using categories like common, uncommon, rare and then defining percentages for frequency on _those_ categories at large. Rather than percent-based though, categories could be also determined by a range of the rarity weight integers, for instance, weight values equaling 1 to 8 being considered one category, like "Super Rare."

__Con:__ Requires repetitive, tedious human effort, which means it is ripe for user error. Also, relying on file placement in a directory as attribution means the files must be alphabetical or prefixed in a way that _ensures_ the placement of those files is exactly what's expected by the rarity weights list in the config layers objects.


## Directory-based Rarity Attribution

To make rarity attribution more explicit, layers directories could be created in such a way so that their placement in the directory structure determines their weight, so that value attribution (weight values) don't need to be used. However, this requires the use of _categories_ as a means of organizing categories of asssets (which may or may not be categories of rarity).

My first thought was something like this, however, this involves another repetitive human process of creating the rarity directories for each layer we're using.

```
example/layers/background
├── common
│   ├── dark-beige.png
│   └── olive-green.png
├── rare
│   └── dark-gray.png
└── uncommon
    └── crimson.png
```

Regardless, there still involves some level of manual requirement of creation of these directories in the proper nesting pattern without error, but then it's also still tedious to the developer/user. The creation of these directories could be executed from within the script, however, pretty easily.

The logic for that would be something like:
```python
for layer in layers:
    print(f'Creating Layer directory: {layer}')
    os.mkdir(layer)

    print('Creating Category directories')
    for category in categories:
        print(f'  - {category}')
        os.mkdir(category)
```
