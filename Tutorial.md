### Setup

First of all you need to setup your credentials on onetime:

```
onetime init harvest
onetime init tp
```

> second command is not required if you do not wish to use target-process.

### Manage time

Now you are ready to capture time.

```
onetime time start
```

System will ask you a series of questions. Some of them explained here:

- **Target process task:** If you wish to log your time against target-process, you need to specify the **task ID** here. System will confirm whether the task exists and shows you a summary.
- //TODO: add more...

After you finished adding your time. You should be able to see is:

```
onetime time list
```

You can pause and un-pause your times at any time:

```
onetime time pause
onetime time resume
```

> You can alternatively use `t` as an alias to `time`, i.e. all of the above commands can be run like `onetime t ...`

### Finalise your time

> Finalising a time means, stopping it (if running) and logging the time against it's task on target-process (if any). -- this is usually done once at the end of the day.

```
onetime time finish --all
```

If you wish to finalise only one certain time

```
onetime time finish
```

in case you forgot to finalise your time on a specific day, you can do so by running one of the following commands:

```
onetime time finish -d 2015-10-01
onetime time finish -o 1
```

> where `-o` is day offset relative today -- e.g. `-o 1` means yesterday.

### Continue doing something you left off

In case you want to start an exact time from another day, you can do so by either of these commands:

```
onetime time restart -d 2015-10-01
onetime time restart -o 1
```

### aliases

> often happens that there are certain tasks that you typically do on various days (for example `admin` or `deployment`, etc). For these you can define an alias and avoid entering the same information every time.

```
onetime time alias add <name-of-your-alias>
```

Then you can do:

```
onetime time start -a <name-of-your-alias>
```

In order to manage your aliases:

```
onetime time alias list
onetime time alias remove <name-of-your-alias>
```

### Map target-process to harvest projects

Use the following command to define a mapping:

```
onetime project map
```

Then if you start a time by a target project task, you wouldn't have to enter the harvest project.

Also in order to list and remove mappings, do:

```
onetime project map list
onetime project map remove
```

### Manage configuration

In order to view your configuration:

```
onetime config show
```

and to clear it:

```
onetime config clear
```

To avoid double entries in target process you need to configure where time is recorded (default is both):
```
onetime config set tp bug-time <value> where value: ['both', 'bug', 'user-story', 'both']
```

### Directory specific defaults

In case you want to avoid selecting the project every time you add a time *from a specific directory* you can add a `.onetime` file to the directory with the following content:

```
{
    "project": <id-of-project>
}
```

where `<id-of-project>` is the under-the-hoods id that harvest holds for your project.

In order to discover what is is:

```
onetime project list
```