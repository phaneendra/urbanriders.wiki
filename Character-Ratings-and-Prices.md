## Character Ratings

Character ratings ranges from 1 to 250. In order for you to unlock character, your charm needs to be equal or higher than the character’s ratings. The chance of encountering a character increases further when your charm is higher than the character's rating.

## Players Charm

Your charm is determined primarily by your level.
```
charm = player level + points on charm attribute + bonus
max player level = 50
```

When you win a game against the AI, you'll also gain the “On-fire bonus”, which gives you an additional 10% charm.

Example:

Your level 22 and you have 10 points on charm. 
So your chance to find a character is `22 + 10 + (10 * 10/100) = 33`.

The maximum charm a player can get is 250. The player would need to be level 50 to attain this.

## Character Prices

Character pricing is based on the character’s rating and modified by pure chance.
```
normal character price = 5 + (character rating x 4)
```

The player is then given a random discount that can go up the 50% off the normal price.

Example:

Character of rating 1 : normal price = 9$, price can range from 5$ to 9$

Character of rating 14 : normal price = 61$, price can range from 31$ to 61$

Character of rating 66 : normal price = 269$, price can range from 135$ to 269$
