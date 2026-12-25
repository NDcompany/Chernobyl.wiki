# Terminal

Run one command at a time in a project folder, from the phone. It is **off** until you turn it on at the PC.

> The terminal does not ask first. Anyone who holds your connected phone can run any command in those folders. Turn it on only if you accept that.

## Turn it on

The Windows app has no switch for it. Use one of these:

**With the setup script**, add `-EnableTerminal`: see [Set up with the script](Set-up-with-the-script).

**By hand:**

1. On the PC, open `%APPDATA%\CHERNOBYL\companion.json` in a text editor such as Notepad.
2. Add this line inside the outer brackets, next to the other settings:

   ```json
   "terminal": { "enabled": true },
   ```

3. Save the file.
4. In the CHERNOBYL window press **Turn off**, then open CHERNOBYL again.

To turn it off, change `true` to `false` and restart CHERNOBYL.

## Run a command

1. Open an agent's page and tap **Terminal** under the folder.
2. Type a command, for example `npm test`.
3. Tap **Run**.

![The terminal with six numbered markers](images/app-terminal.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Warning | Which PC and folder, and that nobody asks first |
| 2 | **Command** | One line, 4,096 characters at most |
| 3 | **Run** | Starts it. It turns into **Stop** while the command runs |
| 4 | **Recent** | Your last 20 commands in this folder. Tap one to use it again |
| 5 | Output | What the command printed |
| 6 | **Exit code** | 0 usually means it worked |

## Limits

- A command runs for two minutes at most.
- The output is cut at 1 MiB. Known kinds of keys and passwords are hidden.
- A command cannot ask you anything while it runs. Use options such as `--yes`.
- Every run is written to the log on the PC, without its output.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| No **Terminal** button, or "The terminal is off on" and the PC's name | It is not turned on there | [Turn it on](#turn-it-on) |
| CHERNOBYL does not start after you changed the file | A comma or bracket is wrong in `companion.json` | Check that every line but the last in a block ends with a comma. If you cannot find it, undo your change |
| "Timed out after 120 s, stopped" | The command ran too long | Ask an agent to run it, or run it at the PC |
| "is not recognized as an internal or external command" | Windows does not know that program | Install it on the PC, or write its full path |

## Next steps

- [Files and changes](Files-and-changes)
- [Privacy and security](Privacy-and-security#the-terminal)
