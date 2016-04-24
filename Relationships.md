When establishing model relationships, you should generally be able to describe the relationships out loud and have them make sense to you. 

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