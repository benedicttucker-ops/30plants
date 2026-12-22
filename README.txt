THIRTY PLANTS 3.38.0: putting it on your Android phone

The app has to be opened from a web address (not as a file) for Chrome to install it.
Free route with GitHub Pages:

1. Create a new public repository on github.com, e.g. "thirty-plants".
2. Upload every file in this folder (index.html, manifest.webmanifest, sw.js and the three icons) to the repository root.
3. Settings > Pages > Source: "Deploy from a branch", branch "main", folder "/ (root)". Save.
4. After a minute the site is live at https://YOUR-USERNAME.github.io/thirty-plants/
5. Open that address in Chrome on your phone, tap the three-dot menu, then "Add to Home screen" (or "Install app").

It then opens full screen with its own icon and works offline. Plans are stored on the phone itself.
Use Settings > Backup > Export now and then.

On a laptop you can also just double-click index.html to use it in a browser (no install, no offline cache).

Weather (3.27): when the app is online it fetches hourly weather, air pollution and pollen for New Cross
from Open-Meteo (free, no account), about three months back the first time and then a day or two at a time.
It's kept on the phone under its own key, separately from your plans, so it isn't part of the backup file.

Points and levels (3.28): the game counts from the Monday of the week you install this version. Its points,
badges, level and colour choices are part of your plans, so they're in the backup file too.

Dumbbells and bodyweight (3.29): the Train tab has a kit picker for each week (Vitruvian, Dumbbells or
Bodyweight), and each session can have its own. The sets for every muscle stay the same; only the exercises
change. Dumbbells are logged per dumbbell and go up in 2 kg steps to 24 kg, after which the reps get harder
instead (slower lowering, a pause, 1½ reps, then a harder exercise). Bodyweight uses the pull-up bar and benches.

Fit my day, shop-bought and multi-pot (3.30): Today has a Fit my day button for the meals still to come. Shop-bought
lunches and dinners (Sainsbury's, Waitrose, M&S, Caffè Nero, Pret, plus meal deals) and 20 multi-pot dinners are in
the meal picker under their own buttons. They're only ever swapped in by you; the planner never picks them. Shop figures
are from each shop's product page in November 2026, so check the pack if a recipe has changed.

Drinks in the wrap-up (3.30.1): the Meals step shows a night's drink calories next to what was drunk, and units
entered in the Alcohol step now count as calories the same way the morning check-in's units do.

Red meat fix (3.30.2): the Sainsbury's Chicken & Bacon sandwich now counts as a red meat meal.

Shop items from Claude's codes (3.31.0): when a code from Claude carries a shop-bought product that passes the bar
(meals: sat fat 5g or less, salt 1.5g or less, added sugar 5g or less, per pack, with no protein floor since 3.31.1; snacks: sat fat
3g, salt 0.5g, added sugar 5g at most), the paste box offers to save it, ticked. Saved items show under Shop-bought in
the meal picker (with Tesco and Co-op chips once there's one from them) and in Fit my day, and are never planned on
their own. Settings > Your shop items lists them, with Remove. The same product with new figures replaces the old one;
days that already had the old one keep it.

Cooking for more (3.31.2): the portions set on a recipe (the - / + by Ingredients) now carry into 'Cook it step
by step', so the ingredient list and the amounts in each step are for that many portions.

Aims strip after closing (3.31.3): once the day is closed, the strip at the top of Today shows the final result,
with ticks for limits you stayed under and the closed day's points, instead of the running 'so far' view.

Items and grams kept (3.32.0): a code from Claude with several items (a meal of several ingredients, say) now keeps
each item and its grams on the logged food and on the saved one. Edit it and each item has its own grams box; the
totals follow. Scale it all moves every item. Today's logged rows and the saved foods list show the grams.

Duplicate a saved food (3.32.0): in Log something else, each saved food has a copy button. It opens a copy with
everything filled in (grams and items too), named "(copy)". Change what you need, give it its own name, then
Save to your foods, or Save and add to the day. The original isn't touched.

Maintenance, short and long term (3.32.0): the Calories card in Check-in shows maintenance over the last three
weeks (what the advice uses) and over up to twelve weeks, once there are five weeks of food and weigh-ins.

Bodyweight rep ranges (3.32.0): Train > Why it's built like this has the bodyweight ranges for upper and lower
body, every exercise listed with its range, and the studies behind them.

Have another (3.32.1): each food logged on Today has a copy button that adds the same again to that day (a second
cup of tea, say), grams and items included. A meal you logged in place of a planned one has "Have another, added on
top" in its sheet.

New layout (3.33.0): one bar along the bottom: Today, Week, Shop, Train and Progress. Nothing has gone; things have
moved. Week has Plan, Prep and Nights out as tabs at the top, and a Recipes button in its header. Progress is what was
Trends (the plant pill still opens it), with your weight, sleep and check-in charts and calorie advice in it too. The
morning check-in opens from a card at the top of Today (Progress has a Check in button as well). Today puts the meals
first, then how the day's going, the day's training and a switch for tonight; Log in its header logs food. Each section has
its own colour; Today keeps your own accent. Set up a week (the old wand) is the Set up week button on Week.

Sat fat in two levels (3.34.0): the everyday limit is 10% of your calorie target (22g at 2,000 kcal), and up to 10g a
day from milk, yoghurt and kefir isn't counted against it (cheese, butter and cream still are). The Sat fat setting,
20g, is now the stricter mark: everything counted. Under the limit is well done; under 20g all in as well is the best
result, shown with a star on the day's aims and called out in the weekly review, the monthly wrap-up and Trends. Every
day already in the app is worked out this way, including the latte; foods logged from codes count as dairy when the
code marks them or when they're plainly milk, yoghurt or kefir by name.

Mid-week changes (3.35.0): Set up week on the week you're in now re-plans from today or tomorrow (your choice);
earlier days stay exactly as they are, and it no longer moves the day your weeks start on. Breakfasts and lunches
whose batch day has already passed get a new batch the evening before the first re-planned day (or today), unless
you'd started prepping that batch. Week options > Change a meal on some days changes one meal on the days you pick,
to a recipe you choose or the planner's pick; a breakfast or lunch change part-way through a batch is cooked as its
own batch the evening before the first day, and what was planned for those days drops off the prep plan and
shopping list.

Prep-day amounts (3.35.1): in Start prep, the "Get the ingredients out" step now has the same editable amounts as
the Prep tab: type the grams you're actually using for any ingredient (or step whole onions, lemons and garlic up
and down), with Keep the calories deciding whether the portions resize or the calories change.

Prep fixes (3.35.2): ingredient boxes can be ticked off all the way through a prep (before, they disappeared once the
first step was ticked); before prep starts a tick still means "got it in". Typing 0 for an ingredient, or pressing −
at its smallest amount, leaves it out of the batch; it shows under the list with Put back.

Fixes and polish (3.36): a training session counts for what was done. At 75% or more with the main lift in it counts
as a whole session; less counts as its share; a session with nothing ticked doesn't count. Closing the day now runs
through any check-in bits not done yet (weight, sleep, yesterday's drinks and cardio, checks, nose) before the points.
Extras and added meals have a Move button to put them on another day, and added meals in a slot can be skipped.
Each exercise can have its own kit (Vitruvian, dumbbells or bodyweight), in a planned session or one under way.
Trends tabs are Week, 4 weeks, 12 months and All, with the dates and comparison spelled out and each row as three
numbers. The morning aims are plum, as is the splash screen; the check-in on Today stands out more.

Plant grams, patterns and checks (3.37): codes can now carry the grams of each plant. One food with 5g of a
plant (1g of a herb or spice) counts it; smaller amounts are kept aside and count once the week's add up to that.
Tap a plant chip in Progress > Plant points or the week's plant list to see what it came in and how much. Tap
sugar, sodium or sat fat on Today for what the rest of the week has left. Progress shows a status bar, and on
12 months and All a tile per measure with its monthly trend. Your patterns (Progress) goes through big days,
drink types, what runs short and what to try. The nose card lists symptoms by how often, by weekday, together,
and per symptom. Skincare is now Retinol (keeping its history) and Moisturiser (from now). The air purifier
filter is due every 2 weeks from the day this version goes on, with Done and Tomorrow on Today.

Drinks in codes (3.37.1): a code from Claude can now carry drinks as well as food. Paste it as usual: the drinks go
into that day's night out (a planned night takes them instead of its planned drinks; a logged night adds them), and
any drink you haven't had before joins your drinks list. Units come from size and strength.

The coach (3.38): Thirty Plants Coach is a separate app that lives next to this one. Put its folder in a second
repository on the same GitHub account, e.g. "thirty-plants-coach", so it's at https://YOUR-USERNAME.github.io/thirty-plants-coach/.
Both apps then share your phone's storage. This app writes what the coach needs (eaten, drinks, weight, waist,
sleep, sessions, runs) after each save, and takes each week's calories, protein and lifting days from the coach's
plan. A week's calories and protein are fixed once it starts, so prepped meals never change mid-week; changes from
the coach's reviews start the next Monday. Lifting days you pick yourself in Train always win. Today shows a coach
card (today's target, sessions, runs, prehab, units so far). The backup file includes the coach, and restoring it
brings the coach back.
