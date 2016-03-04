### using aditi to bash : basics
 > The three aliases you'll want to memorize for bashing are
`x`, `at` and `k`. Simple, right? ![](http://orig07.deviantart.net/3d65/f/2014/213/2/8/tiny_pink_heart_by_adrienneroseart-d7t7py5.png) We hope so.

 > `x` sets your **target**, the thing you'll be attacking. If you're attacking a weevil, you'll want to do `x weevil` and if successful, Aditi will echo `targeting : weevil`.

 > `at` sets your **attack method**, the skill or method you'll use to attack and -- maybe -- kill your target with. Personally, I have an artifact divinus whip, so I use `at whip`, which echoes `attack method set to : whip`. Depending on your archetype, your attack method will vary. If you're unsure, simply set it to `at attack` and receive the echo `attack method set to : attack`.

 > `k` is what you'll use to actually start attacking. Just sending `k` by itself will cause you to begin attacking the set target with your set attack method. Yay!

### automatic things
> There's a nifty feature called the **corpse pickup trigger** that is supposed to pick up your kills. However, it's dependent on balance/recovery time, which varies from user to user. I would love some feedback on how it works for you in its current state.

> **5 seconds** is the current amount of time it will wait for you to regain balance. When you regain said balance, it'll send `get corpse`. You may want to disable this if you have the **acquisitio enchantment**, but if not, it just might prove very useful.
