# Tripo 模型

用自己的 Tripo 账号生成的 GLB 模型，都带贴图。名字是看着模型起的，原来大多叫 `model.glb`。

文件用了 `EXT_meshopt_compression` 压缩。three.js 加载时要给 `GLTFLoader` 配上 `MeshoptDecoder`。Blender 或 Godot 打不开的话，先用 glTF-Transform 读入再另存成不压缩的文件。

“有骨骼”的模型可以直接套动作，文件里没有自带动画。

## 可爱风人物（`characters_cute`）

![可爱风人物](_preview/characters_cute.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [banker.glb](characters_cute/banker.glb) | 2974 |  |
| [blacksmith_apron.glb](characters_cute/blacksmith_apron.glb) | 8966 | 有 |
| [boy_blue_overalls.glb](characters_cute/boy_blue_overalls.glb) | 8994 | 有 |
| [boy_green_cardigan.glb](characters_cute/boy_green_cardigan.glb) | 8978 | 有 |
| [builder.glb](characters_cute/builder.glb) | 2938 |  |
| [carpenter_plaid.glb](characters_cute/carpenter_plaid.glb) | 8982 | 有 |
| [doctor_braid.glb](characters_cute/doctor_braid.glb) | 8974 | 有 |
| [fisherman_yellow_overalls.glb](characters_cute/fisherman_yellow_overalls.glb) | 8924 | 有 |
| [girl_green_overalls.glb](characters_cute/girl_green_overalls.glb) | 8998 | 有 |
| [girl_straw_hat.glb](characters_cute/girl_straw_hat.glb) | 8868 | 有 |
| [gourmet_man.glb](characters_cute/gourmet_man.glb) | 2922 |  |
| [grandma_apron.glb](characters_cute/grandma_apron.glb) | 8990 | 有 |
| [guqin_lady.glb](characters_cute/guqin_lady.glb) | 2912 |  |
| [herb_girl.glb](characters_cute/herb_girl.glb) | 2966 |  |
| [miner_helmet.glb](characters_cute/miner_helmet.glb) | 8962 | 有 |
| [mother_with_baby.glb](characters_cute/mother_with_baby.glb) | 2992 |  |
| [officer.glb](characters_cute/officer.glb) | 2964 |  |
| [old_general.glb](characters_cute/old_general.glb) | 2964 |  |
| [old_gentleman_scarf.glb](characters_cute/old_gentleman_scarf.glb) | 8958 | 有 |
| [painter_scholar.glb](characters_cute/painter_scholar.glb) | 2986 |  |
| [postman_green.glb](characters_cute/postman_green.glb) | 8854 | 有 |
| [taoist_elder.glb](characters_cute/taoist_elder.glb) | 2960 |  |
| [waitress_red_top.glb](characters_cute/waitress_red_top.glb) | 8984 | 有 |

## 写实人物（`characters_realistic`）

![写实人物](_preview/characters_realistic.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [brown_suit_man.glb](characters_realistic/brown_suit_man.glb) | 25842 |  |
| [girl_red_jacket.glb](characters_realistic/girl_red_jacket.glb) | 25658 |  |
| [guard_padded_coat.glb](characters_realistic/guard_padded_coat.glb) | 23986 | 有 |
| [old_man_dark_suit.glb](characters_realistic/old_man_dark_suit.glb) | 59576 |  |
| [old_man_grey_suit.glb](characters_realistic/old_man_grey_suit.glb) | 25668 |  |
| [qipao_mannequin.glb](characters_realistic/qipao_mannequin.glb) | 19946 |  |

## 奇幻人物（`characters_fantasy`）

![奇幻人物](_preview/characters_fantasy.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [black_knight.glb](characters_fantasy/black_knight.glb) | 13562 |  |
| [bust_fire_warrior.glb](characters_fantasy/bust_fire_warrior.glb) | 999730 |  |
| [bust_gold_general.glb](characters_fantasy/bust_gold_general.glb) | 998132 |  |
| [bust_ice_queen.glb](characters_fantasy/bust_ice_queen.glb) | 981610 |  |
| [bust_purple_hood.glb](characters_fantasy/bust_purple_hood.glb) | 997148 |  |
| [bust_sea_queen.glb](characters_fantasy/bust_sea_queen.glb) | 968172 |  |
| [bust_silver_hair_warrior.glb](characters_fantasy/bust_silver_hair_warrior.glb) | 982026 |  |
| [ember_swordsman.glb](characters_fantasy/ember_swordsman.glb) | 23944 |  |
| [furnace_knight.glb](characters_fantasy/furnace_knight.glb) | 13728 |  |
| [golden_crown_queen_knight.glb](characters_fantasy/golden_crown_queen_knight.glb) | 21866 |  |
| [hooded_lantern_guard.glb](characters_fantasy/hooded_lantern_guard.glb) | 13866 |  |
| [iron_helmet_brute.glb](characters_fantasy/iron_helmet_brute.glb) | 13746 |  |
| [old_blacksmith.glb](characters_fantasy/old_blacksmith.glb) | 13646 |  |
| [purple_gold_empress.glb](characters_fantasy/purple_gold_empress.glb) | 13940 |  |
| [purple_witch_ranger.glb](characters_fantasy/purple_witch_ranger.glb) | 13734 |  |
| [shadow_assassin.glb](characters_fantasy/shadow_assassin.glb) | 13744 |  |
| [teal_priestess.glb](characters_fantasy/teal_priestess.glb) | 13856 |  |

## 怪物（`monsters`）

![怪物](_preview/monsters.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [antler_shadow_lord.glb](monsters/antler_shadow_lord.glb) | 39674 |  |
| [backpack_toad.glb](monsters/backpack_toad.glb) | 13952 |  |
| [bone_hand_purple.glb](monsters/bone_hand_purple.glb) | 19656 |  |
| [doctor_tentacle_head.glb](monsters/doctor_tentacle_head.glb) | 39542 | 有 |
| [drowned_worker.glb](monsters/drowned_worker.glb) | 29144 |  |
| [flayed_patient.glb](monsters/flayed_patient.glb) | 29366 | 有 |
| [forge_brute.glb](monsters/forge_brute.glb) | 21854 |  |
| [furnace_beetle.glb](monsters/furnace_beetle.glb) | 7880 |  |
| [ghost_nurse.glb](monsters/ghost_nurse.glb) | 29816 |  |
| [ghost_nurse_longhair.glb](monsters/ghost_nurse_longhair.glb) | 29316 |  |
| [lava_serpent_head.glb](monsters/lava_serpent_head.glb) | 29888 |  |
| [mossy_armor_giant.glb](monsters/mossy_armor_giant.glb) | 21608 |  |
| [nurse_branch_head.glb](monsters/nurse_branch_head.glb) | 35410 | 有 |
| [patient_black_tendrils.glb](monsters/patient_black_tendrils.glb) | 29282 | 有 |
| [patient_bound_hair.glb](monsters/patient_bound_hair.glb) | 29160 | 有 |
| [stone_golem.glb](monsters/stone_golem.glb) | 15646 |  |
| [windup_teeth.glb](monsters/windup_teeth.glb) | 6189 |  |
| [winged_lantern.glb](monsters/winged_lantern.glb) | 7942 |  |

## 动物（`animals`）

![动物](_preview/animals.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [badger_police_and_sailor_dog.glb](animals/badger_police_and_sailor_dog.glb) | 49858 |  |
| [cat_on_red_cushion.glb](animals/cat_on_red_cushion.glb) | 1974 |  |
| [chef_mole_and_raccoon.glb](animals/chef_mole_and_raccoon.glb) | 49714 |  |
| [crane.glb](animals/crane.glb) | 1940 |  |
| [fox_gentleman_and_hen.glb](animals/fox_gentleman_and_hen.glb) | 49398 |  |
| [panda_and_crocodile.glb](animals/panda_and_crocodile.glb) | 49442 |  |
| [peacock_and_turtle.glb](animals/peacock_and_turtle.glb) | 59824 |  |
| [penguin_and_owl.glb](animals/penguin_and_owl.glb) | 49912 |  |
| [sitting_calico_cat.glb](animals/sitting_calico_cat.glb) | 3053 |  |
| [sleeping_orange_cat.glb](animals/sleeping_orange_cat.glb) | 2863 |  |
| [wolf_conductor_and_deer.glb](animals/wolf_conductor_and_deer.glb) | 58738 |  |

## 道具和场景物件（`props`）

![道具和场景物件](_preview/props.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [angel_black_column.glb](props/angel_black_column.glb) | 6978 |  |
| [autumn_tree.glb](props/autumn_tree.glb) | 2768 |  |
| [bamboo_grove.glb](props/bamboo_grove.glb) | 3944 |  |
| [beacon_lantern_post.glb](props/beacon_lantern_post.glb) | 2444 |  |
| [bicycle.glb](props/bicycle.glb) | 15258 |  |
| [blue_kintsugi_vase.glb](props/blue_kintsugi_vase.glb) | 2970 |  |
| [bonsai.glb](props/bonsai.glb) | 2956 |  |
| [bronze_brazier.glb](props/bronze_brazier.glb) | 4920 |  |
| [cave_spring_rock.glb](props/cave_spring_rock.glb) | 3442 |  |
| [coal_stove_kettle.glb](props/coal_stove_kettle.glb) | 8892 |  |
| [gear_furnace_tower.glb](props/gear_furnace_tower.glb) | 6898 |  |
| [gift_basket.glb](props/gift_basket.glb) | 1488 |  |
| [golden_cannon.glb](props/golden_cannon.glb) | 7904 |  |
| [green_serpent_pillar.glb](props/green_serpent_pillar.glb) | 6978 |  |
| [lava_egg.glb](props/lava_egg.glb) | 19568 |  |
| [pickle_jars.glb](props/pickle_jars.glb) | 2386 |  |
| [quarry_hoist.glb](props/quarry_hoist.glb) | 3402 |  |
| [rice_sacks.glb](props/rice_sacks.glb) | 1172 |  |
| [stone_lantern.glb](props/stone_lantern.glb) | 1964 |  |
| [stone_sarcophagus.glb](props/stone_sarcophagus.glb) | 4842 |  |
| [stone_stele.glb](props/stone_stele.glb) | 2908 |  |
| [sun_gate_shrine.glb](props/sun_gate_shrine.glb) | 7870 |  |
| [tea_bushes.glb](props/tea_bushes.glb) | 2952 |  |
| [tea_chest.glb](props/tea_chest.glb) | 1126 |  |
| [tree_with_nest.glb](props/tree_with_nest.glb) | 3474 |  |
| [vegetable_tricycle.glb](props/vegetable_tricycle.glb) | 4547 |  |
| [wood_bundle.glb](props/wood_bundle.glb) | 1182 |  |

## 建筑和摊位（`buildings`）

![建筑和摊位](_preview/buildings.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [first_aid_hut.glb](buildings/first_aid_hut.glb) | 7878 |  |
| [mossy_lighthouse.glb](buildings/mossy_lighthouse.glb) | 39522 |  |
| [pottery_kiln.glb](buildings/pottery_kiln.glb) | 3230 |  |
| [red_barn.glb](buildings/red_barn.glb) | 4049 |  |
| [red_pavilion.glb](buildings/red_pavilion.glb) | 3944 |  |
| [restroom.glb](buildings/restroom.glb) | 7808 |  |
| [shop_bbq_skewer.glb](buildings/shop_bbq_skewer.glb) | 8594 |  |
| [shop_gift_box.glb](buildings/shop_gift_box.glb) | 8506 |  |
| [shop_ice_cream.glb](buildings/shop_ice_cream.glb) | 8726 |  |
| [shop_milk_tea.glb](buildings/shop_milk_tea.glb) | 8944 |  |
| [shop_noodle.glb](buildings/shop_noodle.glb) | 9204 |  |
| [shop_orange_soda.glb](buildings/shop_orange_soda.glb) | 8160 |  |
| [shop_popcorn.glb](buildings/shop_popcorn.glb) | 8768 |  |
| [shop_steamed_bun.glb](buildings/shop_steamed_bun.glb) | 8818 |  |
| [stone_bridge.glb](buildings/stone_bridge.glb) | 2954 |  |

## 成组的小道具（`prop_packs`）

![成组的小道具](_preview/prop_packs.jpg)

| 文件 | 面数 | 骨骼 |
| --- | --- | --- |
| [accordion_trumpet_extinguisher_set.glb](prop_packs/accordion_trumpet_extinguisher_set.glb) | 59186 |  |
| [banana_milk_chili_set.glb](prop_packs/banana_milk_chili_set.glb) | 59304 |  |
| [bomb_radio_spotlight_set.glb](prop_packs/bomb_radio_spotlight_set.glb) | 59658 |  |
| [bread_bulb_powerstrip_set.glb](prop_packs/bread_bulb_powerstrip_set.glb) | 59062 |  |
| [cake_teapot_umbrella_set.glb](prop_packs/cake_teapot_umbrella_set.glb) | 59824 |  |
| [hotdog_pizza_rocket_set.glb](prop_packs/hotdog_pizza_rocket_set.glb) | 59922 |  |
| [kitchen_breakfast_set.glb](prop_packs/kitchen_breakfast_set.glb) | 59870 |  |
| [kitchen_tools_set.glb](prop_packs/kitchen_tools_set.glb) | 57260 |  |
| [luckycat_cannon_cake_set.glb](prop_packs/luckycat_cannon_cake_set.glb) | 57648 |  |
| [piggybank_gold_set.glb](prop_packs/piggybank_gold_set.glb) | 59640 |  |
| [potted_plants_set.glb](prop_packs/potted_plants_set.glb) | 57964 |  |
| [tape_battery_flashlight_set.glb](prop_packs/tape_battery_flashlight_set.glb) | 58670 |  |
| [toys_dice_bear_set.glb](prop_packs/toys_dice_bear_set.glb) | 59926 |  |
| [umbrella_boxing_cactus_set.glb](prop_packs/umbrella_boxing_cactus_set.glb) | 59570 |  |
| [winter_clothes_set.glb](prop_packs/winter_clothes_set.glb) | 59540 |  |
