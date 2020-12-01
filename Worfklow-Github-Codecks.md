Para referenciar una **card** desde GitHub, el formato del mensaje es el siguiente:

`fix: $3rt - se resolvio el bug.`
`Se creo lo solicitado. related: $3rt..`

```
Available commit commands
General remark

Note that $ is a special character in many shells.

    Don't: git commit -m "message $id"
    Do: git commit -m 'message $id'

Mark card as Done

Use some variation of fix: $id or fixes $id or fixed: $id within your commit message.
Example commit messages

    Resolve payment issue. Fixes $2a4.
    fix: $1h3 - no more blur

Start a review

Use some variation of review @user $id within your commit message. Note that the @user needs to correspond to the Codecks user handle.

Review participants will be the card's owner, the commit author if their git's email address corresponds to any of the email addresses they use on Codecks and the mentioned users.
Example commit messages

    @manu review: $244. Glitch should be gone.
    refactor god class. please review $192 @fran and @michael

Reference a card

If you just add an $id to a commit. This commit will be referenced in the cards body.
Example commit message

    clean up duplicate logic. related: $3rt.
```