# The Paper Café

A cosy café game: customers ask for drinks, and you make each one by hand. The order you pour things in matters.

Each day goes like this:

1. **Learn** any new recipes.
2. **Clock in** for a 5-minute shift and serve as many customers as you can from memory, or read the recipe sheet’s tiny print while the clock runs. You always finish the customer you’re on.
3. **Clock out**, collect your pay and tips, and review the recipes.
4. **Shop** on a tech tree of recipes and machines.

Progress is saved in the browser you play in.

Pizza is ordered with a drink: it bakes in the kitchen while you work at the counter.

The first of each ingredient comes with the order; replacements cost money (`COST` in the script).

## Play

Open `index.html` in a browser. There is nothing to install or build.

## How it fits together

Everything is in `index.html`. Near the top of the script, `R` holds the recipes and `KIT` the machines, both with their prices. `TREE` sets where each one sits in the shop. Scoring is in `judge()` for coffee, `judgeSteps()` for mocha and iced latte, `judgeBoba()` for boba tea and `judgePizza()` for pizza. `MILKS` holds the milk types. The art is cut paper: `ANIMALS` holds the customers as layered shapes, `#back` is the filtered still layer, and `under()` adds a cheap shadow to anything that moves. `TYPES` holds the customer types, `MODS` the changes customisers ask for, and `cast()` decides who turns up each day. `S.wish` counts who asked for a recipe you don't have, and `bonus()` is the extra money for a longer menu. Groups are customers with a `more` list of extra drinks: `nextCup()` moves from one to the next. `DECOR` holds the decorations and `dress()` puts them up. `BODY` sets each animal’s build, arms, paws and tail. `REGS` holds each regular's personality and `CLOTHES` what they wear. `MEDALS` lists the medals, `award()` gives one out, and `honours()` checks each order for them. `title()` draws the title screen, `menu()` goes back to it, and `tutor()` runs a practice order. `LESSONS` lists them, each with a coach. A coffee lesson is a list of `PARTS` (shot, milk, water and so on) plus any lines in the coach's own voice, and `advice()` works out what to say next. Pizza, scrambled eggs and boba tea have their own functions. `food` holds which dish an order needs, or nothing. Pancakes, toasties and cookies are described in `DISH` and share the same code, so a similar food mostly needs a new entry there, plus one each in `R`, `PLATE`, `TREE` and `LESSONS`. Every recipe in `R` needs a lesson. Lessons stay locked until the recipe is in `S.known`. Colours come from `light-dark()` variables, and `paint()` picks light, dark or the device's choice. Settings are kept in `cafe-options`, apart from the saved games. The saved state is `S`. There are three saved games: `slot` is the one in use, and `games()` shows the list. `send()` turns a game into a link, `arrive()` takes one in, and `vet()` checks it. Any new field in `S` must be added to `vet()` too, or it won’t survive the trip.

**Phone layout:** narrow screens, or anyone who picks it in Settings, get the `phone` class on `<html>`. Its styles are together in one block, and `fit()` sizes the picture to the space left over.

### The four mini-games

- **Moving bar** (`wob`, `band`, `DRIFT`): once cappuccino or macchiato is known, the depth that makes foam drifts while you steam, and each milk drifts its own way.
- **Spinning ring** (`newRing`, `pressRing`): one press for the first flip of a toastie or pancakes, three to shake a boba tea.
- **Grinder dial** (`openDial`, `rattle`, `pressGrind`): once americano or long black is known, find the hidden sweet spot each morning, once for each kind of beans. `S.grind` holds today's settings.
- **Stirring** (`swirl`): follow the dot with the spoon to melt chocolate. Only the direction from the cup's centre counts.
- `S.skill` counts good goes. The yellow shrinks as it climbs, up to 12. A miss costs a few points at most.
- Cosy mode turns them all off.

### The shift

- `S.timed` is set at clock-in. `S.shift` counts the seconds used, `SHIFT()` is the length, and `dealMore` adds five customers at a time.
- The clock stops on the result screen and the menu.
- In a timed shift, an order pays in full from 70 points, half from 40, and nothing below that.
- In cosy mode the day is five customers (`PER_DAY`) long instead, and every order pays in full.
- Settings picks the mode, Cosy or Stressful (the default). The hidden tick box `orelax` holds it, and `relax()` reads it.
