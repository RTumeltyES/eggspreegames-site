# Egg Spree Games website

The public website of Egg Spree Games, served by GitHub Pages at <https://eggspree.com/>. For now it holds a placeholder home page and the privacy policies of our games.

| Path | Page |
|---|---|
| `index.html` | Home page (placeholder) |
| `colors/privacy-policy/index.html` | Privacy policy of the Android game with package id `com.eggspree.colors`, linked from its Google Play listing: <https://eggspree.com/colors/privacy-policy/> |

Game folders are named after the game's Android package id, which never changes, rather than its title.

## Updating a privacy policy
The policy text is maintained in the game's own repository (`docs/store/privacy-policy.md`). Edit it there first, then update the matching `index.html` here by hand (the page is short) and push to `main`. GitHub Pages publishes it within a minute or two.
