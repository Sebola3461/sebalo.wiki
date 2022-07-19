# Requests system configuration
### This system pick maps from your [twitch](https://twitch.tv) chat and send in your pm.

## Getting started
1. Send `!twitch link` [here](https://osu.ppy.sh/community/chat?sendto=15821708)
2. Try it! Send a map in your chat.

# Commands
This system is configurable!

## !requests pause
### **This can be executed in the client chat!**
Pause requests system, this will cancel all requests send after this command run

#### Syntax
!requests pause

#### Avaliable placeholders
nothing

## !requests resume
### **This can be executed in the client chat!**
Resume requests system paused by `!requests pause`

#### Syntax
!requests resume

#### Avaliable placeholders
nothing

## !requests setmessage
This will change the message that will sent in your dm

#### Syntax
!requests setmessage `<new message>`

#### Avaliable placeholders
`{username}`: Requester username  
`{beatmap_url}`: Requested beatmap url  
`{stars}`: Requested beatmap star rating (calculated with mods too)  
`{mods}`: Requested mods (null if nomod)  
`{bpm}`: Beatmap BPM (`XXbpm - XXbpm` for variable bpm | `XXbpm` for constant bpm)  
`{attributes}`: Beatmap difficulty attributes  
`{pp100}`: PP for fc (Same thing as 1mi score in mania)  
`{pp99.5}`: PP for 99.5% (Same thing as 950k score in mania)  
`{pp99}`: PP for 99% (Same thing as 900k score in mania)  
`{pp98}`: PP for 98% (Same thing as 800k score in mania)  
`{pp95}`: PP for 95% (Same thing as 700k score in mania)  
`{separator}`: Default text separator character ("`|`")  
`{mode}`: Beatmap playmode (null if is std)

Default Message:  
```js
{username} || {mode} {beatmap_url} ({stars}★{mods}) [🎵 {bpm}] | {attributes} | {pp100} • {pp99} • {pp98} • {pp95}
```  
Default message preview:
```any
Sebola || [Camellia feat. Nanahira - Touryouka [Ascension]](https://osu.ppy.sh/b/2138577) (8.59★ +HR) | OD: 10.0 AR: 10.0 Aim: 4.51 Stamina: 3.66 | 100%: 913pp • 99.5%: 876pp • 99%: 845pp • 98%: 797pp • 95%: 716pp
```

## !requests setconfirm
Set request confirmation message

#### Syntax
!requests setconfirm `<message>`

#### Avaliable placeholders
`{beatmap}`: Beatmap info (without pp)  
`{username}`: Requester username  
`{separator}`: Default text separator character ("`|`")  

## !requests modemsg
Set beatmap mode error message

#### Syntax
!requests modemsg `<message>`

#### Avaliable placeholders
`{beatmap_status}`: Allowed beatmap status list  

## !requests statusmsg
Set beatmap status error message

#### Syntax
!requests statusmsg `<message>`

#### Avaliable placeholders
`{modes}`: Allowed beatmap modes list  

## !requests setmodes
Set the playmodes to pick maps

#### Syntax
!requests setmodes `<playmodes>`

#### Playmodes
`osu`, `taiko`, `fruits` (catch), `mania`

## !requests setstatus
Set beatmap status to pick

#### Syntax
!requests setstatus `<status>`

#### Status
`ranked`
`wip`
`graveyard`
`pending`
`loved`
`qualified`

## [More configuration](https://github.com/Sebola3461/sebalo/wiki/Request-Star-Rating-Configuration)