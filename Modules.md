Here is a list of built-in modules in `bar3x`
Parameters are used as XML attributes, example: 
```
<DateTime Timezone="EST" />
```

## DateTime
Display the current date and/or time.

Example: `<DateTime />`

### Parameters
* `Timezone` _(string)_: **default:** system timezone
* `Format` _(string)_:  date/time format, in Golang format. **default:** `Mon Jan 2 3:04 PM`

Type|Options
----|--------
Year|`06` `2006`
Month|`01` `1` `Jan` `January`
Day|`02` `_2` (width two, right justified)
Weekday|`Mon` `Monday`
Hours|`03` `3` `15`
Minutes|`04` `4`
Seconds|`05` `5`
am/pm|`PM` `pm`
Timezone|`MST`
Offset|`-0700` `-07` `-07:00` `Z07:00`

## CPU
![image](https://user-images.githubusercontent.com/1712219/86246100-bf81a300-bbaa-11ea-97e6-1145ea3ec8ee.png)

Display CPU usage, process using the most CPU and per-core usage

Example: `<CPU />`

### Parameters
