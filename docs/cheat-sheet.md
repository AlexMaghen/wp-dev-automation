# wp-dev cheat sheet

## Installing wp-dev

In the Claude desktop app on your Mac, open the **Code** tab, start a session in any folder, and
paste this:

> Install the wp-dev Claude plugin from https://github.com/AlexMaghen/wp-dev-automation by following its README, then tell me how to start my first site. Run every step yourself. The repo is public, so skip any GitHub sign-in.

When Claude says it's installed, start a **new** session.

## Using wp-dev

Type **`/wp-dev`** in any session to start, or to open a site you already have. After that, just
say what you want in that site's session. These words work, and so does your own phrasing.

| To do this | Say |
| --- | --- |
| Start, or open a site | `/wp-dev` |
| Pick up where you left off | "continue my wp-dev project" |
| See where the site stands | "where does my wp-dev project stand?" |
| Change the site | Just ask: "add a Team page to the main menu" |
| Get the latest from live | "pull from live" |
| Check the local copy | "check the local copy" |
| Preview a publish, changing nothing | "show me what publishing would change" |
| Replace live with your copy | "publish to live" |
| Keep the publish for good | "finalize" |
| Undo the publish | "roll back" (not possible after "finalize") |
| Park a site and free Docker space | "archive the local copy" |
| Bring it back | "unarchive my wp-dev project" |
| Delete the local copy | "delete the local copy" (also removes wpsync from the live site) |

## Good to know

- Nothing on the live site's pages or content changes until you publish.
- Publishing replaces the **whole** live site, including anything added there since your last pull.
- Publish, finalize, roll back and delete always wait for you to confirm in a macOS dialog.
- Type passwords only into the macOS dialog, never in the chat.
