# v[0.5.0](https://github.com/weiseng18/alphabet/releases/tag/0.5.0) - 2021-01-26

## content update

- `fontSize` upgrade works as intended now, so the length of a discovered word is at most equal to the level of `fontSize`
- created a revenue formula for printing a word
    - replaces previous placeholder formula where money earned is equal to word length
    - works like Scrabble's point system now

## coding update

- added rounding to 2dp at a few more instances
- `paperTraySize` (paper tray capacity) should always be an integer now
- added some comments

# v[0.4.0](https://github.com/weiseng18/alphabet/releases/tag/0.4.0) - 2021-01-21

- made `#notifications` div scrollable instead of letting it spill out when it overflows

## Improved notifications logic 
The logic for dealing with duplicate notifications has been greatly improved. This somewhat fixes issue #2.

For notifications that came from an action that was triggered automatically,
- If the notification hasn't been made in the past 30 seconds, delete the old notification, and send a new one
    - If there are no other notifications in this time frame, this will look like the top most notification has an active clock
![time](https://user-images.githubusercontent.com/20338724/105331356-5462f100-5c0e-11eb-8ea0-e3221cbb301f.gif)

- Otherwise, just send a new notification

For notifications that came from an action that was triggered manually,
- If the notification hasn't been made in the past 5 seconds, delete the old notification, and send a new one with a counter
![money](https://user-images.githubusercontent.com/20338724/105331805-d521ed00-5c0e-11eb-839c-93ada1817e17.gif)

- Otherwise, just send a new notification

## Bug fix
- Fixed incorrect parameters for `Array.splice` method

# v[0.3.0](https://github.com/weiseng18/alphabet/releases/tag/0.3.0) - 2021-01-20

This update mainly features auto discovering of new words.

## Content update
- purchase upgrade to discover new words automatically

## Coding update
- maintain a dictionary of words
- some code refactoring
    - shift order of functions
    - rename functions
    - create functions like `Game.cannotAfford`, to check if you cannot afford to perform an action

# v[0.2.0](https://github.com/weiseng18/alphabet/releases/tag/0.2.0) - 2021-01-19

This update mainly features the letter and word menus, and functionality related to them. It also features more types of notifications so that the game is somewhat interactive.

## Content update
- create letter and word menus
    - view discovered letters and words respectively
    - discover a random letter / discover a specific word
- add notifications for invalid actions done by user
    - cannot purchase due to insufficient funds
    - cannot discover word due to
        - invalid word
        - have not discovered all the letters in the word
        - already discovered that word
- add "a" and "i" into the dictionary
- add time to notifications

## Coding update
- maintain a dictionary of words
- some code refactoring
    - made functions for reusable code
    - create functions like `Game.consume_resource` and `Game.gain_resource`, to decrease/increase resources, round final resource amounts, and to trigger an update to the HTML

# v[0.1.0](https://github.com/weiseng18/alphabet/releases/tag/0.1.0) - 2021-01-14

This is the first release, which includes a basic UI, and `Game.run` which runs 60 times a second, and it will help to trigger a print (and "printing" animation) when necessary. Users are given 10000 starting money for testing purposes, the actual starting amount will be much less in future.

## Current gameplay

Consume ink and paper to print words. Refer to the notification panel on the left hand side for discovered letters and words.

## Upgrades

Currently, the following upgrades (and levelling up) work:
- Speed
- Ink Efficiency
- Paper tray size
- Ink cartridge size

These upgrades work, but levelling up does not:
- Font size
