Command usage is printed in chat whenever invalid arguments are provided.

### Aliases
|Command        | Alias    |
|---------------|----------|
|/paidranks     |/pr       |
|/rankup        |/ru       |

# Commands Overview
**Arguments Key:**
- `<required>` - you are required to respond to this argument while running the command
- `[optional]` - you are not required to have an input while running the command

## PaidRanks Command (/paidranks | /pr)

### General
- /pr
- /pr help
- /pr reload
- /pr ladder
- /pr rank

### Help (/pr help...)
- /pr help [page]

### Reload (/pr reload...)
- /pr reload language
- /pr reload ranks

### Ladder (/pr ladder...)
- /pr ladder create \<ladderName\> \<defaultLadder(true/false)\> \<requiresRank(true/false)\>
- /pr ladder remove \<ladderName\>
- /pr ladder default \<ladderName\>
- /pr ladder list

### Rank (/pr rank...)
- [/pr rank add \<ladderName\> \<rankName\> \<perm(noPerm)\> \<price\>] (/pr-rank-add-\<ladderName\>-\<rankName\>-\<perm(noPerm)\>-\<price\>)
- /pr rank remove \<ladderName\> \<rankName\>
- /pr rank move \<ladderName\> \<rankName\> \<ID\>
- /pr rank list \<ladderName\>

### /pr rank add \<ladderName\> \<rankName\> \<perm(noPerm)\> \<price\>
