Welcome to the Clangen-Modding-Tool wiki!

[Installation Guide](./Installation-and-Setup.md)

<style>
    .doc-prop{
        display: flex;
        flex-wrap: wrap;
        width: 100%;
    }
    .doc-prop > .name-type-mutability{
        flex: 1;
        flex-basis: 50%;
    }
    .doc-prop > .desc{
        flex-basis: 100%;
    }
    .doc-func{
        display: flex;
        flex-wrap: wrap;
        width: 100%;
    }
    .doc-func > .name-type-params{
        flex: 1;
        flex-basis: 50%;
    }
    .doc-func > .desc{
        flex-basis: 100%;
    }
</style>

The clan.py file contains all the code for creating clans, and managing cats.<br>
The file contains three classes: Clan, OtherClan, and StarClan.
This file also initializes the HERBS constant.

# Clan

## Overview

### [Properties](#properties-1):
(All descriptions are temporary and may be incorrect!)

<div class="doc-prop">
    <p class="name-type-mutability">BIOME_TYPES : List[str]</p> 
    <p class="name-type-mutability" style="text-align:right;">Constant</p>
    <p class="desc">A list of 4 strings representing the four biomes supported in ClanGen.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">CAT_TYPES : List[str]</p> 
    <p class="name-type-mutability" style="text-align:right;">Constant</p>
    <p class="desc">A list of 10 strings containg each type a cat can be.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">leader_lives : int</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">An integer representing the current clan leader's remaining lives.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">clan_cats : List[Cat]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A list of cats currently living in the clan.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">starclan_cats : List[Cat]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A list of cats currently dead and in StarClan.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">darkforest_cats : List[Cat]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A list of cats currently dead and in the Dark Forest</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">unknown_cats : List[Cat]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A list of cats currently living but not in the clan, or affiliated with it.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">seasons : List[str]</p>
    <p class="name-type-mutability" style="text-align:right;">Constant</p>
    <p class="desc">A list of all possible seasons. There are four total seasons, with it listing each three times in a row.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">age : int</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">An integer representing the clan's age in moons.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">current_season : str</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A string representing the current season.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">all_clans : List[OtherClan]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A list containing all of the other clans.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">reputation : int</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">An integer representing the clan's reputation with other clans and outsiders.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability">temperment : int</p>
    <p class="name-type-mutability" style="text-align:right;">Read-Only</p>
    <p class="desc">An integer representing the clan's temperment. Value is determined upon access.</p>
</div>
<hr />

### [Functions](#functions-1):
(All descriptions are temporary and may be incorrect!)

<div class="doc-func">
    <p class="name-type-params" id="__init__ clan">__init__: void</p>
    <p class="name-type-params" style="text-align:right;">10 Params</p>
    <p class="desc">initializes the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="post_initialization_function">post_initialization_function: void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Runs after <a href="#__init__ clan">__init__</a>.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="create_clan">create_clan: void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Creates a clan after the <i>clan created</i> screen.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_cat">add_cat: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Adds a cat to the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_to_starclan">add_to_starclan: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Functionally similar to <a href="#add_cat">add_cat</a>, but instead takes a dead cat and places them in <a href="#StarClan">StarClan</a>.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_to_darkforest">add_to_darkforest: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Replica of <a href="#add_to_starclan">add_to_starclan</a>, but places the dead cat in the Dark Forest.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_to_unknown">add_to_unknown: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Functionally similar to <a href="#add_cat">add_cat</a>, but places the cat in Purgatory (unknown residence).</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_to_clan">add_to_clan: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes an outside cat and places them in the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="add_to_outside">add_to_outside: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and places them outside the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="remove_cat">remove_cat: void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and removes them from the clan (This does not kill the cat).</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="__repr__ clan">__repr__: str</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Returns a formatted string representation of the leadership status and current med. cat of the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="new_leader">new_leader : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and makes them the leader of the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="new_deputy">new_deputy : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and makes them the deputy of the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="new_medicine_cat">new_medicine_cat : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and makes them a medicine cat of the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="remove_medicine_cat">remove_medicine_cat : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a clan cat and removes their status as medicine cat.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="switch_clans">switch_clans : void</p>
    <p class="name-type-params" style="text-align:right;">Static | 1 Param</p>
    <p class="desc">Takes a clan and switches it to the current clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save">save : void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Saves the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="switch_setting">switch_setting : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">PLACEHOLER, also, isn't used anywhere?</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save_clan_settings">save_clan_settings : void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Saves the clan's settings.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_clan">load_clan : Dict[str, str]?</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Loads the clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_clan_txt">load_clan_txt : void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Loads the clan, from an older version's .txt save.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_clan_json">load_clan_json : Dict[str, str]?</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Loads the clan, from a .json save.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_clan_settings">load_clan_settings : void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Loads the clan's clan-specific settings.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_herbs">load_herbs : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Loads the clan's herb store from herbs.json.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save_herbs">save_herbs : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Saves the clan's herb store to herbs.json.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_pregnancy">load_pregnancy : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">self explanitory.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save_pregnancy">save_pregnancy : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">self explanitory.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_disaster">load_disaster : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Loads the clan's disasters from the disasters folder.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save_disaster">save_disaster : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Saves the clan's disasters to the disasters folder.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="load_freshkill_pile">load_freshkill_pile : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Loads the clan's freshkill pile from freshkill_pile.json. Also loads the clan's nutrition info from nutrition_info.json.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="save_freshkill_pile">save_freshkill_pile : void</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Saves the clan's freshkill pile to freshkill_pile.json. Also saves the clan's nutrition info to nutrition_info.json.</p>
</div>
<hr />

## Properties
Something's missing...
## Functions
Something's missing...

# OtherClan
## Overview
### [Properties](#properties-3)

### [Functions](#functions-3)

<div class="doc-func">
    <p class="name-type-params" id="__init__ otherclan">__init__ : void</p>
    <p class="name-type-params" style="text-align:right;">3 Params</p>
    <p class="desc">Initializes an other clan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="__repr__ otherclan">__repr__ : str</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Returns a formatted string of the other clan's name.</p>
</div>
<hr />

## Properties
## Functions
Something's missing...

# StarClan
## Overview
### [Properties](#properties-5)

<div class="doc-prop">
    <p class="name-type-mutability" id="forgotten_stages">forgotten_stages : Dict[int, List[int]]</p>
    <p class="name-type-mutability" style="text-align:right;">Constant</p>
    <p class="desc">A dictionary of the stages of fading to how many moons dead for any given cat.</p>
</div>
<hr />
<div class="doc-prop">
    <p class="name-type-mutability" id="dead_cats starclan">dead_cats : Dict[?, ?]</p>
    <p class="name-type-mutability" style="text-align:right;">Mutable</p>
    <p class="desc">A dictionary of all currently dead cats.</p>
</div>
<hr />

### [Functions](#functions-5)

<div class="doc-func">
    <p class="name-type-params" id="__init__ starclan">__init__ : void</p>
    <p class="name-type-params" style="text-align:right;">0 Params</p>
    <p class="desc">Initializes StarClan.</p>
</div>
<hr />
<div class="doc-func">
    <p class="name-type-params" id="fade">fade : str</p>
    <p class="name-type-params" style="text-align:right;">1 Param</p>
    <p class="desc">Takes a dead cat and determines how forgotten (faded) the cat is.</p>
</div>
<hr />

## Properties
Something's missing...
## Functions
Something's missing...