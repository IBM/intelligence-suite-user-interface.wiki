## How Timezones are Applied

By default, any date/time information displayed by a widget is shown in terms of UTC time. The exception to this is for any date that corresponds to an action that was taken by a user through the UIHub UI (e.g. adding a note, changing work item assignee, etc.) These will be displayed relative to the current user's local timezone.

## Overriding Today's Date

Some widgets in UIHub use the current date and time to display data by passing a variable called "now" in their widget definitions. At runtime, the core UI will determine the date/time and apply it to any expressions where `now` needs to be evaluated. For testing or demo purposes, it may be desirable to explicitly set the current date. This can be accomplished by defining a key called `UIHub_now` in the session storage of your browser and setting its value to a **valid ISO-formatted string** representing the desired date. The key should be added under the same domain as the site hosting UIHub (e.g. `https://www-supply-chain.ibm.com`). After setting the key, a browser refresh will be required for the value to take effect.

![Date time network traffic](https://github.com/IBM/intelligence-suite-user-interface/blob/main/images/tutorial_workingWithDateTime1.png)

Accessing session storage may vary slightly depending on your browser, thought it's typically found in the browser's developer tools.

On Google Chrome:
1. [Open Developer Tools](https://developer.chrome.com/docs/devtools/open/)
2. [Add Key to Session Storage](https://developer.chrome.com/docs/devtools/storage/sessionstorage/)

On Mozilla Firefox:
1. [Open Developer Tools](https://developer.mozilla.org/en-US/docs/Tools)
2. Click on the `Storage` tab.
3. On the left side panel, expand the `Session Storage` tree.
4. Click on the item whose domain matches the site hosting UIHub (i.e. the same URL as the one in the browser's address bar.) For example, `https://www.supply-chain.ibm.com`.
5. Click on the `+` icon in the top right corner of the console to add a new key. Alternatively, right-click in the middle of the panel and select `Add Item` from the context menu.
6. Double-click on the name of the key just added to edit it.
7. Change the name to `UIHub_now`.
8. Double-click on the value of the key to edit it.
9. Change the value to your desired date.

On Microsoft Edge:
1. [Open Developer Tools](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/open/?tabs=cmd-Windows)
2. [Add Key to Session Storage](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/storage/sessionstorage)