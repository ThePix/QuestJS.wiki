There are many occasions when it is useful to have a random number, whether it is the combination of a safe or used to determine if the player stuck the dragon with the glowing sword of Felduuk.

### random.int(n1, n2)

Returns a random number from 0 to n1 if n2 is omitted, or from n1 to n2, inclusive. To simulate a normal six-sided dice, then you would do this:

```javascript
random.int(1, 6)
```


### random.chance(percentile)

Returns `true` _percentile_ out of 100 times, false otherwise. This example will be true 20% of the time.

```javascript
random.chance(20)
```


### random.fromArray(arr, remove)

Returns a random element from the array, or null if it is empty. If `remove` is `true`, the selected element is removed from the array, preventing it being selected a second time.

### random.shuffle(arr)

Returns the given array, in random order using the Fisher-Yates algorithm.

### random.dice(dice)

Returns a random number based on the standard RPG dice notation. For example "2d6+3" means roll two six-sided dice and add three. Returns the number if sent a number. 

* It can cope with complex strings such as "2d8-3d6".
* You can take the highest or lowest dice; for example "3d6h2" will roll three six-sided dice, and just use the highest 2, while "3D6L" will use the lowest one.
* You can "explode" dice; "3d6e" will roll again for every 6, and "3d6e5" will roll again for every 5 and over. If you use "E", rather than "e", rolling high on your bonus dice will allow a further roll, so potentially exploding dice can give very high numbers!
* You can re-roll dice; "3d6r" will re-roll any 1, and 3d6r2 will re-roll any 2 and under.
* You can count successes or failures; "3d6C4" will count the number of rolls that were 4 or over, while "3d6c4" will count the number of rolls that were 4 or under. You must specify the qualifier - "3d6c" will cause an error.
* You can also specify unusual dice, i.e., not a sequence from one to n, by separating each value with a colon, so "d1:5:6" rolls a three sided die, with 1, 5 and 6 on the sides. You can only use natural numbers - whole numbers from zero and above. For exploding dice, you must specify the number to be qualify, so "3d1:5:6e6" is okay, but "3d1:5:6e" is not.
* It will cope with any number of parts, so "-19+2d1:5:6-d4" will be fine.
* The rolls for the last call of `random.dice` are stored in `random.diceLog`.

If you want to do a range of numbers that do not start from zero, add or subtract the result. For example, if you want to roll from -1 to 1, do "d3-2".

Pass true as a second parameter and instead of a random result, it will give you the average expected value. This can be useful if you want to gauge what to expect.

```javascript
random.dice("-19+2d1:5:6-d4", true)
-> -13.5
```

### random.prime(number or array)

Loads up a buffer with the given number or array of numbers. The `random.int` function will grab the first number from the buffer and return that instead of a random number, if there is anything in the buffer. Note that the other random functions all use `random.int`, so you can use `random.prime` to force any of them to return a certain value (be aware that some may use it several times). Note that there is no checking, so `random.int(4)` could return 7 or even the string "seven" if that is what you put in the buffer. It is up to you to ensure the numbers you prime the buffer with make sense.

Note that calling this function resets the buffer, effectively removing any existing numbers in the buffer first.

This is most useful when testing, as you know in advance what the random number will be.


### Seeding the random number generator

Use `random.seed` to seed the random number generator (which can be done in settings.js or elsewhere as required). It takes a string as an argument. Whenever you seed the random number generator with the same string, you will get the same sequence of numbers.

```javascript
random.seed('butternut')
```

Note that the built-in random number generator does not allow seeding, so when you call this function Quest will start to use its own version, and the distribution is not guaranteed to be properly random. It is certainly not good enough for cryptography, but probably good enough for interactive fiction.

You can go back to the original random number generator be calling `random.seed` with no parameters.

```javascript
random.seed()
```

Why would you want to do this? You might have a location that is randomly generator, but you want it the same every time. Perhaps a galaxy-spanning game where the player can visit randomly-generated star systems, but you want each star system to always be the same. Seed the random number generator with the name of the star, and then create it randomly. Every time the player arrives it it will have the same seed so the random elements will always be the same.