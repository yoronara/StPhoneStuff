# 📱 Phone UI for SillyTavern

Text messages, group chats, X posts, Instagram posts, stories and profiles, and an iPhone lock screen inside your chat. Every character gets their own profile picture, and a photo bank that the bot posts from at random, without repeats.

## Installation

1. In SillyTavern, open **Extensions** (the blocks icon) → **Install extension**.
2. Paste this repository's link and save.
3. The settings panel shows up under **Extensions → 📱 Phone UI**.

If you were using your own regex scripts or prompt toggles for phone screens, turn them off so nothing renders twice.

## Settings panel

- **Add person**: name and aliases. Aliases make the picture show up even when the bot uses another name (e.g. "Ghost" for "Simon").
- **Circle**: tap it to pick the profile picture. It is uploaded straight into your ST.
- **Arrow**: opens that person's apps, one box per app. Tick the box of each app the person has; unticked apps stay closed and the bot is not told about them.
  - **Celular** (phone): the contacts saved in **this person's** phone (who + saved as, e.g. Simon → ❤) and the wallpaper of their lock screen. Each phone has its own list; contacts not listed are named by the bot and saved here.
  - **Instagram**: handle, display name, bio, posts, followers, following, highlights and button (Follow, Following or Edit profile).
  - **X / Twitter**: handle, display name and followers. It can (and should) be different from Instagram. Leave the handle empty and the bot invents one that fits the character in their first X post; the extension saves it here.
  - **App de namoro** (dating app): age, distance, job, bio and up to 5 profile photos (the first one is the main photo).
  - **Photos** (Instagram and X): add several at once and write a short description for each one, preferably in English (it is only for the bot, never shown as a caption). Choose what each photo is for: **Perfil** (already posted before the story, shown on the grid), **Posts**, **Stories**, or **Posts e stories**. A photo never comes out twice in the same chat.
- **Ícones dos apps**: tap each app (Instagram, X, Spotify, WhatsApp…) to upload its icon. They are used in lock screen notifications and the music player. Without one, a simple drawn icon is used.
- **Aplicar e recarregar chat** ("Apply and reload chat"): use it after editing. The button is highlighted when there are unsaved changes.
- **Importar / Exportar** ("Import / Export"): saves and loads everyone in a `.json` file. Handy for backups or for moving to another ST.
- **Instructions and reminder**: the extension already teaches the bot all the tags. Depth controls where they go in the prompt.

## 📱 Post button

Next to the chat box there is a 📱 button. Tap it, choose **Post insta**, **Story** or **Post no X**, pick who is posting, tap a photo (or leave it random; on X, no photo by default), write the caption and tap **Colocar na mensagem**. The tag is written into your message for you, photo included.

## Tags

The bot uses these on its own. You can also write them in your messages.

### Text messages

```
[[sms:Jin|Today 07:52]]
@Simon: you up?
[[/sms]]
```

Rule: **the phone on screen belongs to whoever sends the message, and the header is the person receiving it.** Simon texting Jin shows Simon's phone with Jin at the top; Jin texting Simon shows Jin's phone with Simon at the top. In a back-and-forth, it is the phone of whoever sent the last message. When a side character texts one of the two main characters (yours or the bot's), it is always shown on the main character's phone, with the side character at the top. Each line starts with `@` and the sender's name (the `@` matters: SillyTavern stops generating when a line starts with a character's name and a colon). The extension works out sides, header and pictures from these names, so it stays right even if the bot puts the wrong name in the header.

Optional saved name, in parentheses after the receiver: `[[sms:Simon (❤)|Today 07:52]]` shows only the heart. Saved names are kept per phone in the panel (**Celular** box) and always win over what the bot writes; the bot can invent new ones and they are remembered. Old styles still work (`[[sms:Simon|❤|time]]`, `>>` / `::` lines): when a chat is opened, the extension rewrites every finished SMS block in the clear form above, so the bot copies the right format from the chat history. Lock screen notifications accept saved names too: `! Simon (❤): you up?`. When one chat message has several SMS blocks between the same two people, texts the bot repeats from an earlier block are not shown again. The panel title shows the installed version.

### Blocking

```
[[block:Simon]]
[[unblock:Simon]]
[[block:Jin|Simon]]
```

One line on its own, or inside an SMS block (then the notice appears at that point of the chat). With one name, whoever wrote that chat message blocks that person (in your messages, your character). With two names: first blocks second. It shows a small screen with "You have blocked this contact." From then on, texts from the blocked person show a red **!** and **Not Delivered** on their phone, the blocker's chat shows the blocked notice, and the bot is told who is blocked until an `[[unblock:...]]`.

### Group chat

```
[[grupo:Group name|4 members]]
@Name: message from someone in the group
>> sent message
[[/grupo]]
```

`group` and `gc` also work instead of `grupo`.

For texts and groups: one message per line, **no blank lines** inside the block, and one blank line before and after it.

### X post

```
[[x:Name|2m|post text|12 likes, 3 reposts, 1 reply, 400 views, 2 bookmarks]]
```

X posts can carry a photo too: use the 📱 button and pick one.

The numbers are optional. Without them, the extension makes up numbers that fit the account's size.

### Instagram post

```
[[post:Name|caption|200 likes, 4 comments]]
```

The photo is picked at random from that person's free photos for posts. Before each response the bot is told which photo a new post would use, and which photos were already posted, so it describes the right one. Once posted, the photo is saved in the message and never changes. If the caption is just the photo description, the card hides it.

### Story

```
[[story:Name|text on top]]
```

### Instagram profile

```
[[ig:Name]]
```

The grid shows the posts made in the chat first, then the photos marked as "on profile". The post count goes up with them. If you delete the message or swipe away, the post leaves the feed.

### Lock screen (iPhone)

```
[[lock:Name|07:52|Monday, 25 November]]
♪ Song title — Artist
! Ana: you up?
! Instagram: leo liked your photo
! Missed call: Mom
[[/lock]]
```

The `♪` line (music playing) and the `!` lines (notifications) are optional. A notification can come from a person in the panel (shown with their picture) or from an app: Instagram, X, Messages, WhatsApp, Spotify, Mail, Gmail, Phone, Missed call, Calendar, Discord, Tinder. The wallpaper is the phone owner's, set in the panel.

### Dating app

```
[[date:Sarah]]
[[date:Sarah|27|3 km away|short bio]]
[[match:Jin|Sarah]]
```

`date` shows a swipe card: big photo, name, age, distance, job, bio and the round buttons. With just the name, everything comes from the person's **App de namoro** box in the panel; anything written in the tag replaces the saved value. `match` shows the match screen with both pictures (phone owner first). Photos come from the dating app box (up to 5, shown as dots); without those, the profile photos or the profile picture are used. Only people with the dating app ticked are offered to the bot. Empty fields don't need filling in: the bot invents them the first time it shows that profile, and the extension saves what it wrote into the panel, so the profile stays the same afterwards (you can edit it there).

### Rescue

If the bot forgets the tag and writes the conversation like this:

```
Name · Today 07:53
message
another message
Delivered
```

the extension still turns it into a text message card.

## Test message

Paste this into a message, swapping the names for your characters':

```
[[sms:Ana|Today 07:52]]
:: you up?
>> no
[[/sms]]

[[grupo:squad|3 members]]
@Ana: who's coming tonight
@Leo: me
>> maybe
[[/grupo]]

[[x:Ana|2m|coffee first, people later|8 likes]]

[[post:Ana|sunday reset|120 likes, 4 comments]]

[[story:Leo|gym at 6am]]

[[ig:Ana]]

[[lock:Ana|07:52|Monday, 25 November]]
♪ Song — Artist
! Leo: you up?
[[/lock]]
```

## Notes

- Names that aren't in the panel show their initial instead of a picture.
- Photos are saved in your ST's `user/images/PhoneUI` folder. The exported file only stores their paths, not the images.
- Quotes inside the cards use the normal text color instead of the theme's dialogue color.
- The settings panel is in Portuguese.
