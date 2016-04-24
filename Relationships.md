When establishing model relationships, you should generally be able to describe the relationships out loud and have them make sense to you. 

### Users:
- belongsToMany `communities`
- hasMany `subscriptions`
- hasMany `social`
- hasMany `entries`

### Communities:
- hasOne `owner` <-- I think this is wrong in the code
- belongsToMany `entries`
- belongsToMany `members` <-- I think this is also wrong?
- hasOne `subscription`
- belongsToMany `exchangeTypes`

### Entries:
- belongsTo `author`
- belongsToMany `communities`
- belongsToMany `exchangeTypes`
- hasMany `media`

### Messages:
- belongsTo `sender`
- belongsTo `recipient`
- belongsTo `entry`

### ExchangeTypes:
- belongsToMany `entries`
- belongsToMany `communities`

### CommunitySubscriptions:
- belongsTo `user`
- hasOne `community`