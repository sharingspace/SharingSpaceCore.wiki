When establishing model relationships, you should generally be able to describe the relationships out loud and have them make sense to you. 

When you're looking at the Model and you see a relationship definition, say it out loud (using the Model you're looking at as the start of the sentence). If the relationship sounds wrong when you say it out loud, it's probably wrong in the code. `belongsToMany` is one of the few exceptions, since it's based on a  two-way relationship using a pivot table.

### A User:
- belongsToMany `communities`
- hasMany `subscriptions`
- hasMany `social`
- hasMany `entries`

### A Community:
- hasOne `owner` 
- belongsToMany `entries`
- belongsToMany `members` (this seems weird but is actually right)
- hasOne `subscription`
- belongsToMany `exchangeTypes`

### An Entry:
- belongsTo `author`
- belongsToMany `communities`
- belongsToMany `exchangeTypes`
- hasMany `media`

### A Message:
- belongsTo `sender`
- belongsTo `recipient`
- belongsTo `entry`

### An ExchangeType:
- belongsToMany `entries`
- belongsToMany `communities`

### A CommunitySubscription:
- belongsTo `user`
- hasOne `community`