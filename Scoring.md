![gnoll-loot-4k-512](https://github.com/hyvanmielenpelit/GnollHack/assets/16661034/ac830e66-6142-4509-8a50-872edab8c381)

## 1. Overview

The score determines how well your GnollHack run went. The scoring system in GnollHack differs greatly from that of NetHack.

### 1.1. You Gain Score From

In GnollHack, you get score from the following things:

1. **Delving deeper into the dungeon** — The deepest level you have reached
2. **Achievements** — Such as obtaining [[the Gladstone]] from Mines' End
3. **Small achievements** — Such as visiting a shop
4. **Difficulty level** — The higher difficulty levels give out more score

Additionally, if you ascend, you get score from:

5. **Conducts** — Such as being vegetarian
6. **Low turn count** — The faster you ascend the more score you get

The scoring system has been designed so that your current score can be shown at all times in the status bar.

### 1.2. You Do Not Gain Score From

Contrary to NetHack, unless you are a Rogue, you do not get score from:

1. Artifacts
2. Amulets
3. Gold pieces
4. Gems

## 2. Calculating Score

The score is calculated as follows:

`Score = Base_Score * Ascension_Multiplier * Difficulty_Multiplier * Modern_Multiplier`

### 2.1. Base Score

`Base_Score = (Deepest_Dungeon_Level - 1) * 1000 + Achievements_Count * 10000 + Small_Achievements_Count * 5000 + Conduct_Score * 5000 + Rogue_Loot_Score + Tourist_Selfie_Score`

- `Deepest_Dungeon_Level` is the max dungeon depth the character has reached
- `Achievements_Count` is the number of achievements
- `Small_Achievements_Count` is the number of small achievements
- `Conduct_Score` is the sum of conduct values *(see below)*
- `Rogue_Loot_Score ` is, for the [[Rogue role]], the total gold piece value of all gold and gems *(see below)*
- `Tourist_Selfie_Score` is, for the [[Tourist role]], the score earned from taking selfies with different monster types *(see below)*

### 2.2. Ascension Multiplier

`Ascension_Multiplier=`
- **If ascension failed:** 1
- **If ascension succeeded:** `4 * Turn_Count_Multiplier` *(capped at maximum of 16 and minimum of 2)*

#### 2.2.1. Turn Count Multiplier

`Turn_Count_Multiplier = √(50000) / √(Turn_Count)`

- `Turn_Count` = The turn when you ascended.

Turn Count Multiplier is 1, if you ascended on turn 50000. It is capped at 4 and 0.5.

- Minimum turn count multiplier is 0.5 at 200000 turns.
- Maximum turn count multiplier is 4 at 3125 turns.

This means that you do not lose score from ascensions slower than 200000 turns and you do not gain score from ascensions faster than 3125 turns.

### 2.3. Conduct Score

`Conduct_Score=`
- If you did not ascend: 0
- If you ascended, the sum of the following values:
    - [[Foodless]]: 50 *(does not stack with vegan and vegetarian)*
    - [[Vegan]]: 15 *(does not stack with foodless and vegetarian)*
    - [[Vegetarian]]: 10 *(does not stack with foodless and vegan)*
    - [[Atheist]]: 15
    - [[Pacifist]]: 60
    - [[Never hit with a wielded weapon]]: 15
    - [[Illiterate]]: 30
    - [[Never polymorphed an object]]: 2
    - [[Never change a form]]: 2
    - [[Genocideless]]: 10
    - [[Wishless]]: 10 *(does not stack with artifact wishless)*
    - [[Artifact Wishless]]: 2 *(does not stack with wishless)*
    - [[Zen]]: 80
    - [[Nudist]]: 60

### 2.4. Difficulty Multiplier

`Difficulty_Multiplier = 10 ^ (1/4) ^ Difficulty_Level ^ 2`

or more consicely

`Difficulty_Multiplier = √(10) ^ Difficulty_Level`

- Difficulty_Level is:
    - Standard: -4
    - Experienced: -3
    - Adept: -2
    - Veteran: -1
    - Expert: 0
    - Master: 1
    - Grand Master: 2

Note that `10 ^ (1/4) = 1.7783` is a good approximate for the real difficulty level multiplier, which is `√(2) * 2 ^ (1/3) = 1.7818`. We have chosen to use this multiplier to get nicely rounded scores for non-ascensions on Standard, Adept, Expert, and Grand Master difficulties.

**Difficulty_Multiplier** is the following on different difficulties:
- **Standard:** 0.01 *(=1/100)*
- **Experienced:** 0.03162 *(=10^(-3/2))*
- **Adept:** 0.1 *(=1/10)*
- **Veteran:** 0.3162 *(=1/√(10))*
- **Expert:** 1.0
- **Master:** 3.162 *(=√(10))*
- **Grand Master:** 10.0


### 2.5 Modern Mode Multiplier

Until 6 deaths, **Modern_Multiplier** penalizes each character death by dividing the score by 3. Beyond 6 deaths, it becomes linear.

`Modern_Multiplier =`
- **If Number_of_Deaths ≤ 6:** `1 / (3 ^ (1 + Number_of_Deaths))`
- **Else:** `1 / ((Number_of_Deaths - 5) * (3 ^ 7))`

Only true deaths count here, so that life being saved by [[Amulet of Life Saving]] does not impact the score. The multiplier starts at 1/3 at 0 deaths, which is the scoring difference between classic and modern modes if the character survives without being killed.

### 2.6 Rogue Loot Score

Rogue gains score equal to the gold piece value of all gold and gems carried in the inventory or in bags.

### 2.7 Tourist Selfie Score

Tourist gains score from taking selfies (with his/her camera) together with different monster types as follows:

`Tourist_Selfie_Score = For each monster type, 100 * (Monster_Difficulty_Level + 1)`
