`nextgame` is a [simple website](https://nextgame.aquarhead.workers.dev/) that helps groups to organize recurring events, such as football games, where it's necessary to know who will or will not show up.

## Basic Usage

To use it, first you need to create a Team, simply enter the name for your team and hit Create:

<img width="696" alt="image" src="https://github.com/user-attachments/assets/64d09924-9732-4d8a-8259-97963731cac9">

You should see a page with 2 links:

<img width="1072" alt="image" src="https://github.com/user-attachments/assets/3e93fe5e-44a2-4de7-b56d-c9ecae356422">

As explained, the first link is for admins, through which you can add/remove players and adjust other settings.

The other link should be shared with everyone in the group, so they can sign up for the next game! Also, it will always be the same link for registering so you can just bookmark the page :)

## Players

In the admin page, you can add players by simply entering their names, you can add multiple at the same time using comma (`,`), for example:

<img width="1026" alt="image" src="https://github.com/user-attachments/assets/8a1b1967-b223-442d-8e7e-72aa616b6c09">

This adds 5 players:

<img width="660" alt="image" src="https://github.com/user-attachments/assets/0d320902-a271-4d0b-a26b-784601cdea54">

## (next)game!

When anyone visits the public team page, when the team has no "nextgame" set, they can create the "nextgame" with a description, for example it's probably useful to include location and time:

<img width="639" alt="image" src="https://github.com/user-attachments/assets/ac950b62-65dd-4032-9714-c87b3eed1cf3">

As noted this supports [GFM](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) syntax, so you can get creative with formatting.

Once the game is created, players can register if they will play in the next game or not by simply clicking the "Playing" or "Not playing" button to toggle the state, and there's also a summary for the total number of players for the next game, so you can plan properly.

<img width="779" alt="image" src="https://github.com/user-attachments/assets/0e7a53d5-373b-44d5-9958-4c4b33bc80f7">

## Guests

If your team accepts occasional guests, anyone can simply type in their name in the guest form, this also supports mutiples via comma:

<img width="498" alt="image" src="https://github.com/user-attachments/assets/458f5b9b-8408-4466-b327-1e1be684b2b1">

The summary will update to include them too:

<img width="252" alt="image" src="https://github.com/user-attachments/assets/399de4b1-4a17-4b32-bcf4-d4386e4807da">

## Comments

People can also add any text comments if necessary:

<img width="536" alt="image" src="https://github.com/user-attachments/assets/5b59a302-478e-424f-9c87-b36da3101a9d">

## Reset game

`nextgame` does not have a fully-featured "schedule" system (yet, maybe never). But once a game is up, you can manually reset it in the admin page via the "Force reset game" button:

<img width="419" alt="image" src="https://github.com/user-attachments/assets/54aa9245-2cc2-4688-99c0-e9fec09dd438">

## Automatically expire the game

To lighten administrative load, `nextgame` currently uses "cron" to automatically expire games. **IMPORTANT NOTE** 1) it does not affect game created before the cron is configured, and 2) the game will be deleted at the next trigger time according to the configured cron expression, so make sure it's **AFTER** the game finishes so you still have access to it before the game starts :)

For example, if your game is at 11:00 every Sunday, then you probably want to set the expire to be at 13:00:

<img width="377" alt="image" src="https://github.com/user-attachments/assets/6ad2c6db-86c4-4407-b081-010b56103ac3">

Note you should also set the correct Timezone (though only UTC has been tested so far)

Also note currently it does not automatically create new games, so after every expire the first player to visit the public team page needs to create the next (next)game.

## Privacy & "Pricing"

All data so far are all stored as plain text in Cloudflare KV (that I can see), but you can totally use pseudo names. Otherwise you can also simply host your own copies, this piece of software is [FOSS](https://en.wikipedia.org/wiki/Free_and_open-source_software) forever.

That said, I have [a public version](https://nextgame.aquarhead.workers.dev/) hosted on Cloudflare Workers under the Free plan, which obviously has a quota. If this sees any degree of (legit) increased use I plan to pay for a higher plan (up to a certain amount), but there is no plan to charge anything. I wish all support simply goes to [the Icelandic Association for Search and Rescue](https://www.icesar.com/en/support-us). (Or you can simply host on your own)

