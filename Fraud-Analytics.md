## Building a Fraud Detection Platform

### Reputation List
**How it works**
- Search reputation database
- Matches against lists
- Make decision

![](https://github.com/danstudiohk/NotesMaster/blob/master/img/Reputation%20list.JPG)

### Rules Engine
**How it works**
- Check against rule lists
- Criteria with **weights** (can positive or negative)
    - _Account open with > 180 days: -500_
    - _Phone number found on > 3 accounts:  +250_
- Combination rules with logic
```
if (weight > 1000) then 
   flag user account as spammer
```

![](https://github.com/danstudiohk/NotesMaster/blob/master/img/Fraud%20detection%20comparison.JPG)