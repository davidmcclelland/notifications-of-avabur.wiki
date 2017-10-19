# Crafting search
Crafting search will search through the Crafting Gains window for any text that you've added in the Crafting search values. Values are case insensitive, and [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) are supported. Make you sure between each entry there is a enter in between.

While ReRolling for gear you can get a notification every time you proc a crystal or plat boost on your gear piece and when you reached a certain item progress on your gear piece. With the example usages down below you get a notification for getting a boost or every time when a boost get higher. 

If you only want to get a notification when you proc a boost and not every time a boost get higher you can type a 1 or 0.08 before the % (Depends with number a boost get higher). Example down below.  
**NOTE:** When you use multiple crafting materials per action you can upgrade a boost with 0.16 instead of 0.08 so you have to add multiple lines in the Crafting search values box.

# Example usage for item progress and crafting queue

Item Progress
**NOTE**: Change 1000 or 20\.00% to your desired number. When using multiple materials at once you add multiple lines.
* `Item Progress: 1000`
* `Item Progress: 1001`
* `Item Progress: 1002`
* `Item Progress.*\(20\.00%\)`
* `Item Progress.*\(20\.01%\)`
* `Item Progress.*\(20\.02%\)`
> To deal with percentages that might be skipped you can use a single line with one of the following
* `Item Progress.*\(1\.0[01]%\)` - if you want notifications on both 1.00% and 1.01%
* `Item Progress.*\(1\.0[0-5]%\)` - if you want notifications on all numbers between 1.00% and 1.05%
* `Item Progress.*\(1\.0[035]%\)` - if you want notifications on all the following numbers: 1.00%, 1.03%, and 1.05%, but not those in between
> You can shorten the above examples if you want, result will be the same. The only reason `\(` is needed at the beginning is so it doesn't match anything from crafting gains or item bonuses
* `\(1\.0[01]` - if you want notifications on both 1.00% and 1.01%
* `\(1\.0[0-5]` - if you want notifications on all numbers between 1.00% and 1.05%
* `\(1\.0[035]` - if you want notifications on all the following numbers: 1.00%, 1.03%, and 1.05%, but not those in between

Crafting queue
* `Crafting Table Queue: 0 \/` - if you want notifications when queue is empty
* `Crafting Table Queue: 1 \/` - if you want notifications when you start the last item in queue
> The above can be shortened to this you want, result will be the same. The only reason `:` is needed at the beginning is so it doesn't match anything from crafting progress, gains or item bonuses
* `: 0 \/`
* `: 1 \/`


# Example Usages for ReRolling Gear

Cry Boosts
* `% Battle Experience Boost`
* `% Resource Boost`
* `% Gold Boost`
* `% Drop Boost`
* `Maximum Stamina`
* `% Stat Drop Boost`

Plat Boosts
* `% Mining Boost`
* `% Fishing Boost`
* `% Woodcutting Boost`
* `% Stonecutting Boost`
* `% Crafting Boost`
* `% Carving Boost`
* `% Healing Boost`
* `% Counter Attack Damage`
* `% Toughness`
* `% Critical Hit Damage`
* `% Critical Hit Chance`
* `% Multistrike Chance`

Certain amount of boost example
* `0.08% Mining Boost`
* `1% Battle Experience Boost`
* `\d+% Battle Experience Boost` - Any amount of boost
* `[2-9]\d\.[\d]+% Fishing Boost` - Boost equal to or above 20%