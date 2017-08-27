**You can display all djstation commands by using: **
/pg ds or /pg djstation

Note that if you want a group of perm you can always do that:
`prodigy.djstation.*`
`prodigy.djstation.animation.*`
`prodigy.djstation.djtype.*`
`prodigy.djstation.music.*`


**There is a list of commands:**

/pg ds create `prodigy.djstation.create`

/pg ds remove `prodigy.djstation.remove`

/pg ds set `prodigy.djstation.set`

/pg ds join `prodigy.djstation.join`

/pg ds setlazer `prodigy.djstation.setlazer`

/pg ds setchoreography `prodigy.djstation.setchoreography`

/pg ds addanimation `prodigy.djstation.addanimation`

/pg ds removeanimation `no permission`

/pg ds clearanimations `no permission`

**To setup djstation:**

/pg ds set <type> , /pg ds set `To display the type list`

**To add musics**

Go to songs file and add nbs files findable on google.
If you add for example: song1.nbs the perm for a player to use this song is:
`prodigy.djstation.music.<song1>`

**To select a djstation's cosmetic:**

/pg ds join <DjType> , /pg ds join `To display the dj type list`
`prodigy.djstation.join`

/pg ds setlazer <LazerRotation, /pg ds setlazer `To display all lazer rotation`

`prodigy.djstation.animation.<RotationLazer>` Example: `prodigy.djstation.animation.circlelazer` 

/pg ds setchoreography <Choreography>, /pg ds setchoreography `to display all choreography`

`prodigy.djstation.animation.<namechoreography>` Example: `prodigy.djstation.animation.crazychoreography` 

... ect:  Permissions are the same for inventory selection.

You can use ./pg ds join <type>
with perm prodigy.djstation.join: Warning -> there is no type perm when you tip a command.

For the menu this is the perm:
prodigy.djstation.djtype.astronaut
prodigy.djstation.djtype.santa
ect...

[DjStation Configuration](http://pastebin.com/H06wqAdy)
