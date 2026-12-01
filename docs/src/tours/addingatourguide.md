# The Tour Engine

Guided tours are split across three files. The menu, tour definitions, and runtime behavior each have a separate role, which makes it easier to add tours and maintain the tour system.

- <span class="file">UITour.vue</span> displays the tour menu, search field, and completion marks. When a user selects a tour, it calls the tour engine.
- <span class="file">tourFunctions.ts</span> lists the available tours and defines each tour’s steps, highlighted elements, translation keys, and completion conditions.
- <span class="file">tourEngine.ts</span> is the Pinia store that searches tours, starts Driver.js, handles step advancement, and records completion.

## Driver.js and the Tour Engine

[Driver.js](https://driverjs.com/) is the library that displays the tour overlay. It highlights an element on the page and shows a popover with a title, description, and navigation controls.

The project builds on Driver.js by defining each tour in <span class="file">tourFunctions.ts</span>. A tour is an ordered list of steps. Each step identifies the page element to highlight, provides translation keys for its text, and can include a <span class="variable">waitFor</span> condition that determines when the user has completed the step.

The <span class="file">tourEngine.ts</span> Pinia store connects those definitions to Driver.js. It creates the Driver.js steps, starts and stops tours, tracks the current step, and runs each step’s wait condition when the step is highlighted. When a wait condition is met, the engine advances Driver.js to the next step. The engine also cleans up active watchers or event listeners when a step ends.

The <span class="file">UITour.vue</span> component provides the tour menu and starts tours through the store. This keeps the app’s tour content and completion rules in the tour definitions, while the engine manages Driver.js and the shared tour lifecycle.

## How a Tour Runs

1. The tour menu in <span class="file">UITour.vue</span> displays the tours. As the user types, it calls <span class="method">searchTours()</span> to update the search query.

2. When the user selects a tour, <span class="method">selectTour(tourId)</span> looks up its steps in <span class="variable">tourDefinitions</span>. If the ID is unknown, the engine logs a warning and stops.

3. The engine passes the selected steps to <span class="method">startTour()</span>. This prepares the current tour, builds the Driver.js steps, and starts Driver.js.

4. When Driver.js highlights a step, its <span class="method">onHighlighted()</span> callback records the current step, resets the advancement guard, and cleans up the previous step’s wait condition.

5. If the step defines a <span class="variable">waitFor</span> function, the engine calls it with the SE store, a callback for natural advancement, and the highlighted element. The wait condition decides when the user has completed the step. It can return a cleanup function.

6. A satisfied <span class="variable">waitFor</span> condition advances the tour naturally. Clicking Driver.js’s Next button also advances, but counts as a manual skip. The engine prevents duplicate advancement and does not mark a manually skipped tour as completed.

7. When the final step is completed naturally, <span class="method">saveTourCompletion()</span> updates the completion state and saves a timestamp to the signed-in user’s Firestore record. When Driver.js closes, the engine cleans up the active step’s wait condition.

## Adding a Tour

1. Add the tour ID and translated button label to the <span class="variable">tours</span> array in <span class="file">tourFunctions.ts</span>.

2. Add an entry with the same ID to <span class="variable">tourDefinitions</span>. Each step specifies an <span class="variable">element</span> selector, a <span class="variable">titleKey</span>, a <span class="variable">descriptionKey</span>, and, when needed, a <span class="variable">waitFor</span> condition.

3. Add the button label and step titles and descriptions to the English <span class="component">i18n</span> block in <span class="file">UITour.vue</span>. Keep the message paths consistent with the keys used in the tour definition. For example: <span class="string">tours.createPoint.steps.1.title</span>.

4. Use an existing wait condition when it matches the step. For a new condition, define what counts as completion. If it installs a watcher, timer, or event listener, return a cleanup function to remove it when the step ends.

The tour engine handles the shared lifecycle, so adding a standard tour usually requires changes to the tour list, definitions, and translation messages.