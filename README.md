# friet

Say what you ate, and Claude puts it in your friet food diary. friet is a calorie counter and food diary app.

## Use it

Connect the friet connector and sign in with your friet account. Then say, for example:

- "Log a banana for breakfast."
- "I had 200 grams of fries for dinner, add it to friet."
- "That was 150 grams, not 200."
- "How many calories have I had today?"

Claude searches friet's food database, asks when several foods fit, and logs the one you mean. It can change or remove what it logged itself, up to 24 hours later. If friet does not have a meal, Claude can log it with estimated values, marked as an AI estimate.

You need a friet account and must be 18 or older. Connecting is not available in the United Kingdom yet. Create the account in the app and log one food there first, so that friet may save your diary.

## Data

The plugin sends the foods, amounts, meals and dates you log to your friet account through `frietapi.reliablecode.be`. friet's answers go to Claude: the foods it found, what was logged and, only if you allow it, today's calories and your daily target. What you eat is health data. Claude cannot see the rest of your diary, your weight or your body details. The plugin itself stores nothing and contains no scripts.

Disconnect at any time in the app, under More → Privacy and data → Connected assistants, or at <https://frietapi.reliablecode.be/connect>. See the [privacy policy](https://friet.reliablecode.be/en/privacy) and [help](https://friet.reliablecode.be/en/assistants).

friet is a food diary, not a medical device. It gives no medical or diet advice.

## Support

hello@reliablecode.be
