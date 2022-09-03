Ephemeral commands are a feature for Discord interactions.

First of all, let's look at the definition of `ephemeral`:

<img width="540" alt="image" src="https://user-images.githubusercontent.com/75297066/181490636-245850ec-ad80-4d43-a05c-5d3352146ba8.png">

Ephemeral commands are commands that can be removed manually, or disappear after restarting your Discord client. Another feature of these commands is that other users wouldn't be able to see the bot's reply, which makes the channel less cluttered and adds some privacy.

## How to use ephemeral commands

In this bot, you have a choice for most commands as to whether or not the reply should be ephemeral.

### 1. Select `ephemeral` from the optional command choices.

<img width="503" alt="image" src="https://user-images.githubusercontent.com/75297066/181490410-6223ef26-0d7b-4916-971e-5c01aea0c465.png">

If you don't select this, `ephemeral` will be set to default, which is usually `True`.

### 2. Choose either `True` or `False`

<img width="506" alt="image" src="https://user-images.githubusercontent.com/75297066/181491492-4dca24fd-0c5f-4a00-99fb-be2ef5908306.png">

**`True`**: the message will be ephemeral and hidden from other users.

**`False`**: the message will not be ephemeral and and will be visible to other users

### 3. Finish up your command

<img width="503" alt="image" src="https://user-images.githubusercontent.com/75297066/181491905-41b86ca8-3c62-4e09-a6b5-5231eb594b8a.png">

Choose anything else you may need from the command, then send the message.

## Output

<img width="508" alt="image" src="https://user-images.githubusercontent.com/75297066/181492095-7602cb42-6ba8-4972-9e36-3fc6707ed9e9.png">

The first reply is a non-ephemeral reply, and can be seen by everyone. The second reply is hidden, and you can delete it yourself (even if you have no `delete messages` permissions).

