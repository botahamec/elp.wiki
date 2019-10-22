## Commands
* [help](https://github.com/Botahamec/elp/wiki/Command-Reference/_edit#elp-help) - Prints a list of commands or information about a command
* [pull](https://github.com/Botahamec/elp/wiki/Command-Reference/_edit#elp-pull) - Automatically pull from the remote repository
* [push](https://github.com/Botahamec/elp/wiki/Command-Reference/_edit#elp-push) - Automatically push to the remote repository
* [start](https://github.com/Botahamec/elp/wiki/Command-Reference/_edit#elp-start) - Create a local repository linked to a specified URL

### Elp Flags
`elp -V` or `elp --version`
Prints the version information

`elp -h` or `elp --help`
Prints help information.

### Elp Help
Prints help information for Elp or for a specific command

#### Usage:
```bash
elp help [subcommand]...
```

#### Args:
`<subcommand>...`
The subcommand to display help information for

### Elp Pull
Automatically pull from the remote repository

#### Usage:
```bash
elp pull [OPTIONS]
```

#### Flags:
`-h` or `--help`
Prints help information. Usage: `elp pull -h`

`-v` or `--verbose`
Prints a lot of information. Two -v's can be used to give very verbose output. Must be used before the subcommand. Usage: `elp -v pull` or `elp -vv pull`

`-q` or `--quiet`
Creates no output. Cannot be used alongside -v. Must be used before the subcommand. Usage: `elp -q pull`

#### Options:
`-b` or `--branch`
Specifies a branch to pull from. Defaults to the current branch. Usage: `elp pull -b dev`

### Elp Push
Automatically add, commit and push to the remote repository

#### Usage:
```bash
elp push [FLAGS] [OPTIONS] <TITLE>
```

#### Args:
`<TITLE>`
The title of the commit message. Simply, a short description of what you did.

#### Flags:
`-h` or `--help`
Prints help information. Usage: `elp push -h`

`-n` or `--no-commit`
Does not create a commit. Usage: `elp push "message is meaningless" -n`

`-v` or `--verbose`
Prints a lot of information. Two -v's can be used to give very verbose output. Must be used before the subcommand. Usage: `elp -v push` or `elp -vv push`

`-q` or `--quiet`
Creates no output. Cannot be used alongside -v. Must be used before the subcommand. Usage: `elp -q push`

#### Options:
`-b` or `--branch`
Specifies a branch to push to. Defaults to the current branch. Usage `elp push <TITLE> -b dev`

`-m` or `--commit-message`
Adds a message to the commit. Usage: `elp push <TITLE> -m "An optional message"

### Elp Start
Links to a remote repository at a specified URL

#### Usage:
```bash
elp start [OPTIONS] <url>
```

#### Args:
`<url>`
A remote repository to push to. Usage: `elp start https://github.com/Botahamec/elp.git`

#### Flags:
`-h` or `--help`
Prints help information. Usage: `elp start -h`

#### Options:
`-b` or `--branch`
Specifies a branch to push to. Usage: `elp start -b master`