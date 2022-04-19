# Requests system extra configuration
### This system pick maps from your [twitch](https://twitch.tv) chat and send in your pm.

# Commands

## !requests setmessage
Change the error message send if the star if the beatmap isn't in the star rating range

#### Syntax
!requests setmessage `<message>`

#### Avaliable placeholders
nothing

## !stars setmin
Set the minimum star rating range to allow

#### Syntax
!stars setmin `<number>`

#### Avaliable placeholders
nothing

## !requests setmax
Set the max star rating range to allow

#### Syntax
!requests setmax `<number>`

#### Avaliable placeholders
`{sr_min}`: Configured value for minimum star rating  
`{sr_max}`: Configured value for max star rating  
`{separator}`: Default text separator character ("`|`")