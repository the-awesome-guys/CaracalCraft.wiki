# Command Reference

Parameters in `[brackets]` are optional, while ones in `<angled brackets>` are mandatory.

## setspawn
Usage: `/spawnpoint`

Sets your spawnpoint.

## base
Usage: `/base`

Takes you to your spawnpoint instantly. Can only be used when someone is on your territory.

## claim
Usage: `/claim`

Claims the chunk you are standing on.

## unclaim
Usage: `/unclaim`

Unclaims the chunk you are standing on.

## invitations
Usage: `/invitations`

Lists the nations you have been invited to.

## nc
Usage: `/nc <message>`

Sends a message to members of your nation.

## power
Usage: `/power [user]`

Shows how much power a user has.

## top 
Usage: `/top [players|nations]`

Shows the top 5 players or nations. When run without a parameter, `/top` shows the overall top nations *and* players.

## nation

This command has many usages.

`/nation create <name>`: Creates a new nation. You cannot create a new nation while you are currently in a nation. Its name must be unique and between 3 and 24 characters long.

`/nation leave`: Removes you from your current nation.

`/nation invite <player>`: Invites a player to your alliance.

`/nation uninvite <player>`: Uninvites a player from your alliance.

`/nation invites`: Lists outgoing invites.

`/nation members [nation]`: Lists the members of another nation, or your nation if run without parameters.

`/nation accept <name>`: Accepts an invitation to a nation. You cannot accept an invitation while you are currently in another nation.

### **Leader-only commands**
 
`/nation kick <player>`: Forcibly removes a player from your nation.

`/nation rename <name>`: Renames your nation. You must be its leader to rename it.

`/nation color [color]`: Changes the color of your nation. You can run the command without a parameter to see a list of available colors.

`/nation makeleader <player>`: Makes another player the leader of your nation. **A nation can only have one leader, so this action is permanent!**