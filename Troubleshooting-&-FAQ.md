Some of the most common problems and questions are defined here. If something doesn't work as expected, check the [developer console](https://developer.chrome.com/docs/devtools/console/) log, which often has detailed information about possible errors.

# Button does not do anything after click

If the flow screen does not proceed to next elements defined in the flow, it is probably because the action defined in the button type (NEXT, BACK, etc.) is not available for that flow screen. For example, you have defined a button `Type = NEXT`, but the button is the last screen of the flow, so only the `FINISH` action is available.

When using multiple buttons for the same action, `NEXT` for example, it is better to set the type as a constant to which you save the `NEXT` string.