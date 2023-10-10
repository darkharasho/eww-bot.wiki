![eww-bot-banner-take-attendance](https://github.com/darkharasho/eww-bot/assets/144265798/35f8910d-eeb7-4a7c-b2d4-b63a84938e57)

## Command
```
/attendance [voice_channel]
```

## Docs
Records all the users in a specific voice channel. It automatically detects whether or not the day is an official raid day or an off night. It also is idempotent so it will not double count members. Someone joins late? You can rerun the command to only capture the new users.
### Arguments
`voice_channel` - Which voice channel to take attendance.
### Required Config
* `Guild Member Role`
* `Set Raid Days`
### Permissions
`Admin`
### Example
<img src="https://github.com/darkharasho/eww-bot/assets/144265798/8e44c516-5458-44df-89b0-a57583120679" width="300"> <img src="https://github.com/darkharasho/eww-bot/assets/144265798/34d7a274-942f-4a60-a024-7a08d82c9294" width="300">
