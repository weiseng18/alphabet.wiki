discontinuing this since [github releases page](https://github.com/weiseng18/alphabet/releases) looks much cleaner and does the same thing

# v[0.6.0](https://github.com/weiseng18/alphabet/releases/tag/0.6.0) - 2021-01-28

## Functionality update

- combine letter panel and word panel into a single panel called discover

- previously, user is forced to discover a letter immediately when the game begins
    - this is now removed, so that the user can explore the game
    - added notification to prompt user to discover a letter  
![image](https://user-images.githubusercontent.com/20338724/106109964-1709e080-6185-11eb-9bfa-47c7312b87b1.png)

- added notification to prompt user to discover a word, after discovering the first letter  
![image](https://user-images.githubusercontent.com/20338724/106114298-5f77cd00-618a-11eb-8682-d33cd8571e9a.png)

- previously, if `Game.possible_words.length == 0` (i.e. cannot discover any more new words), `Game.auto_word` did not run (i.e. the game did not even allow `Game.discover_word` to be called).
    - this is now changed - `Game.auto_word` and `Game.discover_word` will be called, but there will be a check inside `Game.discover_word` to terminate it
    - also added notification with suggestion to user  
![image](https://user-images.githubusercontent.com/20338724/106109895-022d4d00-6185-11eb-8fb2-0ad028800ad6.png)

- pressing `Enter` key while inside the area for manually discovering words now triggers `discover_word`

- add new notification for run out of letters to discover

## Bug fixes

- prevent discovering duplicate letters

- prevent typing of non-alphabet characters at area for manually discovering word 

- error occurred when attempting to print without any discovered words
    - now prints a notification to state the error, and prevents printing from occurring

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
