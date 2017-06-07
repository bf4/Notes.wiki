- http://ss64.com/bash/syntax-pronounce.html


## Bash

[[Script Template]]

### Common

```bash
abspath="$(cd "${0%/*}" 2>/dev/null; echo "$PWD"/"${0##*/}")"
root_dir=`dirname "$abspath"`
```

Advanced Bash-Scripting Guide: http://tldp.org/LDP/abs/html/

**`set` Options** http://www.tldp.org/LDP/abs/html/options.html

```
-e	errexit	Abort script at first error, when a command exits with non-zero status (except in until or while loops, if-tests, list constructs)
-o Option-Name	(none)	Invoke the Option-Name option
-o pipefail	pipe failure	Causes a pipeline to return the exit status of the last command in the pipe that returned a non-zero return value.
-u	nounset	Attempt to use undefined (unbound) variable outputs error message, and forces an exit
-v	verbose	Print each command to stdout before executing it
-x	xtrace	Similar to -v, but expands commands
-	(none)	End of options flag. All other arguments are positional parameters.
--	(none)	Unset positional parameters. If arguments given (-- arg1 arg2), positional parameters set to arguments.
```

### Common environment variables


`PATH` - Sets the search path for any executable command. Similar to the PATH variable in MSDOS.

`HOME` - Home directory of the user.

`MAIL` - Contains the path to the location where mail addressed to the user is stored.

`IFS` - Contains a string of characters which are used as word seperators in the command line. The string normally consists of the space, tab and the newline characters. To see them you will have to do an octal dump as follows:  ```$ echo $IFS | od -bc```

`PS1` and `PS2` - Primary and secondary prompts in bash. PS1 is set to `$` by default and PS2 is set to `>` . To see the secondary prompt, just run the command :  ```$ ls |```  ... and press enter.

`USER` - User login name.

`TERM` - indicates the terminal type being used. This should be set correctly for editors like Vim to work correctly.

`SHELL` - Determines the type of shell that the user sees on logging in.


Advanced: http://tldp.org/LDP/abs/html/refcards.html#AEN22402

### Some bash shell scripting rules


  * The first line in your script must be `#!/bin/bash`
  * Before executing your script, you should make the script executable. You do it by using the following command:  ```$ chmod ugo+x your_shell_script.sh```
  * The name of your shell script must end with a `.sh` . This lets the user know that the file is a shell script. This is not compulsary but is the norm.

### Special symbols used in BASH scripting

  * `$*` - This denotes all the parameters passed to the script at the time of its execution. Which includes `$1`, `$2` and so on.
  * `$0` - Name of the shell script being executed.
  * `$#` - Number of arguments specified in the command line.
  * `$?` - Exit status of the last command.
  * `$$` - contains the process ID of the current shell. You can use this parameter while giving unique names to any temporary files that you create at the time of execution of the shell.

Advanced: http://tldp.org/LDP/abs/html/refcards.html#AEN22402

### Conditional statements

'if' Statement example:

    if grep "aboutlinux" thisfile.html
    then
       echo "Found the word in the file"
    else
       echo "Sorry no luck!"
    fi

if's companion - test. `test` is an internal feature of the shell. 'test' evaluates the condition placed on its right, and returns either a true or false exit status.

### Operators

**Relational Operators**

  * `-eq` - Equal to
  * `-lt` - Less than
  * `-gt` - Greater than
  * `-ge` - Greater than or Equal to
  * `-le` - Less than or Equal to

**File related tests**

  * `-f file` - True if file exists and is a regular file.
  * `-r file` - True if file exists and is readable.
  * `-w file` - True if file exists and is writable.
  * `-x file` - True if file exists and is executable.
  * `-d file` - True if file exists and is a directory.
  * `-s file` - True if file exists and has a size greater than zero.

Advanced: http://tldp.org/LDP/abs/html/refcards.html#AEN22593

  * `-e file`   - True if file exists
  * `-L file`   - True if file is a symbolic link
  * `-p file`   - True if file is a pipe
  * `-S file`   - True if file is a socket
  * `F1 -nt F2` - True if file F1 is newer than F2 (binary)
  * `F1 -ot F2` - True if file F1 is older than F2 (binary)
  * `F1 -ef F2` - True if files F1 and F2 are hard links to the same file (binary)
  * `-t fd`     - True if fd is open and associated with a terminal (stdin: 0, stdout: 1, stderr: 2)
                  `[ ! -t 0 ]` input is `/dev/stdin`

**String tests**

  * `-n str` - True if string str is not a null string.
  * `-z str` - True if string str is a null string.
  * `str1 == str2` - True if both strings are equal.
  * `str` - True if string str is assigned a value and is not null.
  * `str1 != str2` - True if both strings are unequal.
  * `-s file` - True if file exists and has a size greater than zero.

Test also permits the checking of more than one expression in the same line.

  * `-a` - Performs the AND function
  * `-o` - Performs the OR function

**A few Example snippets of using test**

    test $d -eq 25 && echo $d

  ... which means, if the value in the variable d is equal to 25, print the value. Otherwise don't print anything.

    test $s -lt 50 && do_something

    if [ $d -eq 25 ]
    then
    echo $d
    fi

In the above example, I have used *`square brackets` instead of the keyword `test`* - which is another way of doing the same thing.

    if [ $str1 == $str2 ]
    then
        //do something
    fi

    if [ -n "$str1" -a -n "$str2" ]
    then
        echo 'Both $str1 and $str2 are not null'
    fi


... above, I have checked if both strings are not null then execute the echo command.

**Things to remember while using test**

  1. If you are using square brackets `[ ]` instead of `test`, then care should be taken to insert a space after the `[` and before the `]`.
  2. `test` is confined to integer values only. Decimal values are simply truncated.
  3. Do not use wildcards for testing string equality - they are expanded by the shell to match the files in your directory rather than the string.

**Parameter Substitution and Expansion**

Advanced: http://tldp.org/LDP/abs/html/refcards.html#AEN22728


#### Arguments

Use the below script to explore the behavior of command line arguments

```bash
#!/bin/sh

# printf "%d args:" $#
# printf " <%s>" "$@"
# echo


# http://tldp.org/LDP/abs/html/internalvariables.html

# arglist.sh
# Invoke this script with several arguments, such as "one two three" ...

E_BADARGS=85

if [ ! -n "$1" ]
then
  echo "Usage: `basename $0` argument1 argument2 etc."
  exit $E_BADARGS
fi

echo

index=1          # Initialize count.

echo "Listing args with \"\$*\":"
for arg in "$*"  # Doesn't work properly if "$*" isn't quoted.
do
  echo "Arg #$index = $arg"
  let "index+=1"
done             # $* sees all arguments as single word.
echo "Entire arg list seen as single word."

echo

index=1          # Reset count.
                 # What happens if you forget to do this?

echo "Listing args with \"\$@\":"
for arg in "$@"
do
  echo "Arg #$index = $arg"
  let "index+=1"
done             # $@ sees arguments as separate words.
echo "Arg list seen as separate words."

echo

index=1          # Reset count.

echo "Listing args with \$* (unquoted):"
for arg in $*
do
  echo "Arg #$index = $arg"
  let "index+=1"
done             # Unquoted $* sees arguments as separate words.
echo "Arg list seen as separate words."

exit 0
```

##### Parsing commandline options


Handling `-p` style commandline flags

- http://mywiki.wooledge.org/BashFAQ/035#getopts
- http://wiki.bash-hackers.org/howto/getopts_tutorial
- https://stackoverflow.com/questions/192249/how-do-i-parse-command-line-arguments-in-bash
- version without `getopt` https://github.com/X1011/git-directory-deploy/blob/e37ac94cda4bfc5773c0f01d89d8c875a21ab4f9/deploy.sh#L5-L88

example cli parsing


```bash
# Usage info
show_help() {
  cat << EOF
Usage: ${0##*/} [-a -b] [args]

  -a        action a
  -b        action b

General purpose

When -a is set, it...

When -b is set, it...

Logs script start and end to STDERR
Logs artifacts to STDOUT

Dependencies:
  Requires aws-cli >= 1.7.3

Configuration, environment:
 Required:
 \$SCRIPT_VAR1

 Optional:
 \$AWS_CLI_BIN
EOF
}

######################## Logging functions ####################################
###############################################################################
logstamp() {
  # http://unix.stackexchange.com/a/162615
  if [ "$(uname)" = Linux ]; then
    printf "[%s]" "$(TZ='America/Chicago' date +'%Y-%m-%d %H:%M:%S.%N')"
  else
    printf "[%s]" "$(TZ='America/Chicago' date +'%Y-%m-%d %H:%M:%S')"
  fi
}
# Easy way to sending all debug info to STDERR
echoerr()  { printf "%s\n" "$*" >&2; }
printferr() { printf "%s" "$*" >&2; }


######################## Configuration ########################################
###############################################################################
exit_status=0
AWS_CLI_BIN="${AWS_CLI_BIN:-/usr/local/bin/aws}" # Always use absolute paths to executables
DATESTAMP="${DATESTAMP:-$(date +'%Y-%m-%d')}"

### CLI options
OPTIND=1 # Reset is necessary if getopts was used previously in the script.  It is a good idea to make this local in a function.
# It understands -- as the option terminator and more generally makes sure, options are parsed like for any standard command.
backup_type=""
while getopts "ab" opt; do
  case "$opt" in
    h)
      show_help >&2
      exit 0
      ;;
    a)  action=make_toast
      ;;
    b)  action=eat_toast
      ;;
    '?')
      show_help >&2
      exit 1
      ;;
  esac
done
if [ "$action" = "" ]; then show_help >&2; exit 1; fi
shift "$((OPTIND-1))" # Shift off the options and optional --.
if [ -z "$1" ]; then
  setting1="some_default"
else
  setting1="$1"
  shift
fi

#################### Check dependencies #######################################
###############################################################################
if [ -z "$SCRIPT_VAR1" ]; then
  echoerr "$(logstamp) Missing \$SCRIPT_VAR1. Cannot continue"
  exit 1
fi

$AWS_CLI_BIN s3 cp help | grep -q 'stream'
if [[ $? -ne 0 ]]; then
  echoerr "$(logstamp) AWS CLI does not support streaming.  You must update it"
  exit 1
fi

#################### Functions ################################################
###############################################################################
make_toast() {
  echoerr 'making toast'
  true
}
eat_toast() {
  echoerr 'eating toast'
  true
}

#################### Main #####################################################
###############################################################################
if [[ "$action" = "make_toast" ]]; then
  echoerr "$(logstamp) MAKING TOAST START: ${setting1}"
  echoerr
  echoerr

  declare -A ingredients # Associative array. Requires bash >= 4
  # bug in shellcheck <= 0.4.4, see https://github.com/koalaman/shellcheck/issues/359#issuecomment-228409453
  ingredients=(
    [bread]="Challah is best"
    [butter]="Butter or margarine"
  )
  for ingredient in "${!ingredients[@]}"; do
    ingredient_notes="${ingredients[$ingredient]}"
    echoerr "Using ${ingredient}: ${ingredient_notes}"
  done

  make_toast
  exit_status+=$?

  echoerr "$(logstamp) MAKING TOAST END: ${setting1}=${exit_status}"
elif [[ "$action" = "eat_toast" ]]; then
  echoerr "$(logstamp) EATING TOAST START: ${setting1}"
  echoerr
  echoerr

  MADE_TOAST_DAYS_AGO="${MADE_TOAST_DAYS_AGO:-2}"

  # http://unix.stackexchange.com/a/162615
  if [ "$(uname)" = Linux ]; then
    toast_made_at=$(TZ='America/Chicago' date "--date=${MADE_TOAST_DAYS_AGO} days ago" +'%Y-%m-%d')
  else
    toast_made_at=$(TZ='America/Chicago' date "-v-${MADE_TOAST_DAYS_AGO}d" +'%Y-%m-%d')
  fi

  eat_toast
  exit_status+=$?

  echoerr "$(logstamp) EATING TOAST END: ${setting1}=${exit_status}"
fi

# output result to STDOUT for post processing
echo "${setting1}"
exit "$exit_status"
```

#### Case statement

Case can match more than one pattern with each option. You can also use shell wild-cards for matching patterns.

    ...
    echo "Do you wish to continue? (y/n)"
    read ans

    case $ans in
    Y|y) ;;
    [Yy][Ee][Ss]) ;;
    N|n) exit ;;
    [Nn][Oo]) exit ;;
    *) echo "Invalid command"
    esac

### Looping Statements

#### while loop


`while` loop syntax -

    while [ $num -gt 100 ]
    do
    sleep 5
    done


`break` - This keyword causes control to break out of the loop.

`continue` - This keyword will suspend the execution of all statements following it and switches control to the top of the loop for the next iteration.

#### until loop

`until` complements `while` construct in the sense that the loop body here is executed repeatedly as long as the condition remains false.

Syntax Example:

    ...
    until [ -r myfile ]
    do
    sleep 5
    done


The above code is executed repeatedly until the file myfile can be read.

#### for loop


`for` loop syntax example:

    for var in $PATH $MAIL $HOME
    do
       echo $var
    done

    ...
    for file in *.java
    do
       javac $file
    done


You can use wildcard expressions in your scripts.
Read [Regular Expressions Tutorial](http://www.aboutlinux.info/2006/01/learn-how-to-use-regular-expressions.html) to know more.

### The set and shift statements

`set` - Lets you associate values with these positional parameters .

For example:

    $ set `date` # Mon Jul 25 10:38:18 CDT 2016
    $ echo $1 #=> Mon
    $ echo $* #=> Mon
    $ echo $# #=> 6
    $ echo $2 #=> Jul


`shift` - transfers the contents of a positional parameter to its immediate lower numbered one. This goes on as many times it is called.

    $ set `date` # Mon Jul 25 10:38:18 CDT 2016
    $ echo $1 $2 $3  #=> Mon Jul 25
    $ shift
    $ echo $1 $2 $3  #=> Jul 25 10:38:18
    $ shift
    $ echo $1 $2 $3  #=> 25 10:38:18 CDT

To see the process Id of the current shell:   ```echo $$ #=> 2667```

Validate that it is the same value by executing the following command: ```ps -f |grep bash```

### Make your BASH shell script interactive

For more information, read about TTY http://www.linusakesson.net/programming/tty/

#### read statement


Make your shell script interactive. `read` will let the user enter values while the script is being executed. When a program encounters the read statement, the program pauses at that point. Input entered through the keyboard id read into the variables following read, and the program execution continues.

An example -



    #!/bin/sh
    echo "Enter your name : "
    read name
    echo "Hello $name , Have a nice day."




### Exit status of the last command


Every command returns a value after execution. This value is called the exit status or return value of the command. A command is said to be `true` if it executes successfully, and `false` if it fails. This can be checked in the script using the `$?` positional parameter.

### Exit codes

[Quoting](https://pragprog.com/book/dccar2/build-awesome-command-line-applications-in-ruby-2):

> FreeBSD has a list of recommendations in the man page for sysexits, available at [http:/www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3](http:/www.freebsd.org/cgi/man.cgi?query=sysexits&sektion=3) (or by running `man 3 sysexits` on any FreeBSD system).

> For example, it recommends using the value `64` for a problem parsing the command line and using `77` for a lack of permission to access a resource.

> The GNU Project provides some less-specific recommendations, available at [http:/www.gnu.org/software/libc/manual/html_node/Exit-Status.html](http:/www.gnu.org/software/libc/manual/html_node/Exit-Status.html). Among their recommendations are to reserve numbers greater than `128` for special purposes and not to use the number of failures as the exit code.

## Data structures

- http://www.artificialworlds.net/blog/2012/10/17/bash-associative-array-examples/
- http://wiki.bash-hackers.org/syntax/arrays
- bash4 and osx https://blog.bennycornelissen.nl/bash-4-x-on-osx-the-bash-that-apple-wont-ship/

## Signals

- http:/en.wikipedia.org/wiki/Signal_(computing)

> `SIGINT` is sent by CTRL-C as well as by the kill command. For a long-running process, you should also trap `SIGABRT` and `SIGQUIT`, since those two signals, along with `SIGINT`, could be used to attempt to shut down your app.

- http://www.tldp.org/LDP/abs/html/debugging.html
- https://github.com/ged/sysexits/blob/11eac5b8547f5dd2164aaa9e33363b1efecfdf50/lib/sysexits.rb#L84 [2](https://bitbucket.org/ged/sysexits/src/fceed90336a35b7f5245d46def8eae7d1f4c684c/lib/sysexits.rb?at=default&fileviewer=file-view-default)
- Bash pseudo-signals https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html#Bourne-Shell-Builtins
- http://redsymbol.net/articles/bash-exit-traps/ for using `EXIT` (or prefer `trap finish TERM INT http://unix.stackexchange.com/a/149093 )
```bash
function finish {
  # Your cleanup code here
}
trap finish EXIT
```

- http://stackoverflow.com/a/4384381
```bash
# If you want to be able to handle an error instead of blindly exiting,
# instead of using set -e, use a trap on the ERR pseudo signal.

#!/bin/bash
f () {
    errcode=$? # save the exit code as the first thing done in the trap function
    echo "error $errorcode"
    echo "the command executing at the time of the error was"
    echo "$BASH_COMMAND"
    echo "on line ${BASH_LINENO[0]}"
    # do some error handling, cleanup, logging, notification
    # $BASH_COMMAND contains the command that was being executed at the time of the trap
    # ${BASH_LINENO[0]} contains the line number in the script of that command
    # exit the script or return to try again, etc.
    exit $errcode  # or use some other value or do return instead
}
trap f ERR
# do some stuff
false # returns 1 so it triggers the trap
```

- Signals examples https://gist.github.com/bf4/b50e62678f2305bfdd707901cb91a3f9
```bash
    errtrap()
{
  errcode=$?
  echo "error line $1: command exited with status $errcode."
}

trap 'errtrap $LINENO' ERR

failure() { return 1; }
success() { echo "success: bash function .."; return 0; }

while true; do
  sleep 1
  if [ $(($RANDOM%2)) -eq 1 ]; then
    failure
  else
    success
  fi
  sl > /dev/null 2>&1 #external command
done
```

A trap that you can add to:

```bash
# http://www.linuxjournal.com/content/use-bash-trap-statement-cleanup-temporary-files
declare -a on_exit_items
add_on_exit() {
  local n=${#on_exit_items[*]}
  on_exit_items[$n]="$*"
  if [[ $n -eq 0 ]]; then
    echo "Setting trap" >&2
    trap finish EXIT
  fi
}
finish() {
  for i in "${on_exit_items[@]}"; do
    echo "on_exit: $i"
    eval $i
  done
}
```

## Bashisms

- http://mywiki.wooledge.org/Bashism
- https://www.gnu.org/software/bash/manual/bashref.html#Bash-POSIX-Mode
- http://www.etalabs.net/sh_tricks.html

## Script Usage Instructions from Comments

```bash
#!/usr/bin/env bash
# Usage: websize <URL>
#
# Downloads a web page including assets and displays the total size downloaded.
# Note: doesn't take possible compression into account.
# from https://github.com/mislav/dotfiles/blob/370154a5adc482afd89606c126bcd18df2560013/bin/websize
# print comments here as usage
set -e

[[ -z $1 ]] && abort=1 || abort=0

if [[ $abort -gt 0 || $1 = "-h" || $1 = "--help" ]]; then
  sed -ne '/^#/!q;s/.\{1,2\}//;1d;p' < "$0" >&$((abort+1))
  exit $abort
fi
```

#### Pipes and redirection

Mirror stdout to stderr, useful for seeing data going through a pipe

`alias peek='tee >(cat 1>&2)'`

## Sources

- Linux Shell Scripting Tutorial @ [Cyberciti.biz](http://bash.cyberciti.biz/guide/Main_Page)
- Introduction to BASH Programming @ [Tldp.org](http://www.tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html)
- BASH FAQ @ [Greg's Wiki](http://mywiki.wooledge.org/BashFAQ?action=show&redirect=BashFaq)
- BASH Pitfalls @ [Greg's Wiki](http://mywiki.wooledge.org/BashPitfalls)
- Unix shell scripting resource @ [Shelldorado](http://www.shelldorado.com/)
  - http://www.shelldorado.com/goodcoding/cmdargs.html
- http://www.aboutlinux.info/2005/10/10-seconds-guide-to-bash-shell.html
- http://www.catonmat.net/blog/the-definitive-guide-to-bash-command-line-history/
  - http://www.catonmat.net/download/bash-history-cheat-sheet.txt
  - - https://github.com/Bash-it/bash-it/blob/master/lib/history.bash
- https://www.gnu.org/software/bash/manual/bashref.html#Bash-Variables
- https://www.gnu.org/software/bash/manual/bashref.html#Bash-Startup-Files
- https://stackoverflow.com/questions/11456403/stop-shell-wildcard-character-expansion
- https://stackoverflow.com/questions/6499486/how-to-mark-an-array-in-posix-sh
- https://github.com/makefu/array/blob/master/array
- https://www.gnu.org/software/bash/manual/html_node/Bash-POSIX-Mode.html
- http://helpful.knobs-dials.com/index.php/Linux_intro_-_command_line_and_bash_notes#Shell_stuff_I_occasionally_look_up
- https://gist.github.com/ttscoff/893afa7acdcd6c696dc7
- https://stackoverflow.com/questions/4497817/save-stdout-stderr-and-stdoutstderr-synchronously
- http://ss64.com/bash/alias.html
- http://ss64.com/bash/set.html
- http://ss64.com/bash/shopt.html
- http://ss64.com/bash/gzip.html
- https://github.com/ruby/ruby/blob/trunk/sample/optparse/subcommand.rb
- https://www.linuxjournal.com/content/parsing-rss-news-feed-bash-script
- https://github.com/rhoit/2048
- http://datascienceatthecommandline.com/#tools
- http://redsymbol.net/articles/unofficial-bash-strict-mode/
- http://www.aosabook.org/en/bash.html
- http://wayback.archive.org/web/20130218012937/http://www.civet.ws/2013/02/getting-started-configuring-bashzsh
- https://www.ibm.com/developerworks/linux/library/l-bash/index.html
  - https://www.ibm.com/developerworks/linux/library/l-bash2/index.html
- http://www.catonmat.net/blog/bash-one-liners-explained-part-one/
  - http://www.catonmat.net/blog/bash-one-liners-explained-part-two/
  - http://www.catonmat.net/blog/bash-one-liners-explained-part-three/
  - http://www.catonmat.net/blog/bash-one-liners-explained-part-four/
- http://samrowe.com/wordpress/advancing-in-the-bash-shell/
- http://stackoverflow.com/questions/2013547/assigning-default-values-to-shell-variables-with-a-single-command-in-bash
- http://radar.oreilly.com/2011/04/data-hand-tools.html
- https://www.ivarch.com/programs/pv.shtml
- http://multithreaded.stitchfix.com/blog/2015/04/09/stitch-fix-heart-unix/
- http://redsymbol.net/articles/bash-exit-traps/
style
- https://google.github.io/styleguide/shell.xml

## Other

- https://stackoverflow.com/questions/78497/design-patterns-or-best-practices-for-shell-scripts/739034#739034
- https://quickshiftin.com/blog/2014/01/template-method-pattern-bash/
- Testing
  - https://github.com/jimeh/stub.sh
  - https://testanything.org/
    - https://github.com/andsens/homeshick/blob/23cb8a7ed3fb654eb502313c3ba1c26bf4d730b2/.travis.yml#L6
    - https://github.com/jasonkarns/bats-mock
    - https://github.com/git/git/blob/master/t/test-lib.sh
    - https://github.com/illusori/bash-tap
    - https://github.com/rockymadden/circleci-cli/blob/master/test/unit/help.bats
    - https://gist.github.com/jimeh/5886795
    - https://github.com/creationix/nvm/pull/601/files
  - https://stackoverflow.com/questions/1315624/bash-and-test-driven-development
  - https://github.com/akesterson/shunit#shunit-vs-shunit2
  - https://github.com/kward/shunit2/tree/master/source/2.1/doc
  - http://ngauthier.com/2012/02/quick-tests-with-bash.html
  - http://www.shellcheck.net/
    - https://github.com/koalaman/shellcheck#gallery-of-bad-code
    - `bin/test`
    ```bash
    #!/usr/bin/env bash

    set -o pipefail

    check_files() {
      # shellcheck disable=SC2124
      local files=$@
      echo
      echo "Checking:"
      echo "$files"
      # shellcheck disable=SC2086
      shellcheck --format=tty --shell=bash $files
      result=$?

      if [[ $result -eq 0 ]]; then
        echo "SUCCESS"
      else
        echo "FAILURE: $result. See https://github.com/koalaman/shellcheck/blob/master/shellcheck.1.md#return-values"
        exit $result
      fi
    }
    # shellcheck disable=SC2046
    check_files $(find . \( -name '*.sh' -o -name '*.bash' \))

    check_files "$0"
    ```

    - `bin/setup`

    ```bash
    #!/usr/bin/env bash
    set -eo pipefail

    linux() {
      ./bin/setup_ci
    }

    osx() {
      brew update
      brew install shellcheck || brew upgrade shellcheck
    }

    if [ "$(uname -s)" = "Darwin" ]; then
      osx
    else
      linux
    fi
    ```

    - `bin/setup_ci`

    ```bash
    #!/usr/bin/env bash
    # From https://github.com/Originate/git-town/blob/c6708385bbfe8b890c8ddb9e09ff0c991a9f3129/bin/circleci-install-shellcheck
    set -e

    #
    # Installs ShellCheck on CircleCI if necessary.
    #


    # the version of shellcheck to be installed
    VERSION=0.4.1

    # path to the cached ShellCheck binary
    BIN_PATH=~/.cabal/bin/shellcheck


    # Installs the current version of ShellCheck
    function install_shellcheck {
      echo "Installing ShellCheck $VERSION"
      cabal update --verbose=0
      cabal install --verbose=0 shellcheck-$VERSION
    }


    function currently_installed_shellcheck_version {
      $BIN_PATH -V | grep version: | cut -d: -f2 | awk '{print $1}'
    }


    if [ ! -f $BIN_PATH ]; then
      echo "No ShellCheck found"
      install_shellcheck
    else
      EXISTING_VERSION=$(currently_installed_shellcheck_version)
      if [ "$VERSION" != "$EXISTING_VERSION" ]; then
        echo "The latest version of ShellCheck is $VERSION, CircleCI has $EXISTING_VERSION. Upgrading..."
        rm -rf $BIN_PATH
        install_shellcheck
      else
        echo "Using cached ShellCheck $EXISTING_VERSION"
      fi
    fi
    ```

- Scripts
  - https://github.com/josh/senv/blob/master/senv is amazing and has tests
  - https://raw.githubusercontent.com/logentries/le_aws/master/install_le_aws.sh
  - https://github.com/coto/server-easy-install/blob/master/lib/core.sh
  - https://github.com/github/platform-samples/blob/master/api/bash/repo-list-export.sh
  - https://github.com/gioele/bashrc_dispatch/blob/master/bashrc_dispatch
  - https://github.com/garybernhardt/dotfiles/blob/master/bin/git-churn
  - http://pricees.github.io/2014/03/25/ssh-forwarding-the-parts-that-i-keep-forgetting/
  - http://stackoverflow.com/a/1371215
  - https://github.com/mathiasbynens/dotfiles/issues/237
  - http://www.cyberciti.biz/faq/find-large-files-linux/
  - http://stackoverflow.com/a/1371215
  - https://github.com/X1011/git-directory-deploy/blob/master/deploy.sh
  - https://github.com/glenpike/npm-g_nosudo/blob/master/npm-g-nosudo.sh
  - https://github.com/X1011/git-directory-deploy/blob/e37ac94cda4bfc5773c0f01d89d8c875a21ab4f9/deploy.sh#L5-L88
    - hugo bloggig platform
     - https://github.com/KevinGreene/surrealanalysis.com/blob/master/ci-install-hugo.sh
     - https://github.com/KevinGreene/surrealanalysis.com/blob/master/circle.yml
     - https://gohugo.io/tutorials/github-pages-blog/
  - mislav
    - https://github.com/mislav/dotfiles/blob/370154a5adc482afd89606c126bcd18df2560013/bin/git-sync
    - http://mislav.net/2013/07/control-maps/
      - http://unix.stackexchange.com/questions/12107/how-to-unfreeze-after-accidentally-pressing-ctrl-s-in-a-terminal/12146#12146
    - http://mislav.net/2011/12/vim-revisited/
    - http://mislav.net/2014/02/hidden-documentation/ http://mislav.net/2010/07/git-tips/
    - http://mislav.net/2012/01/special-chars/
    - http://mislav.net/2011/06/ruby-verbose-mode/
    - http://mislav.net/2010/05/ruby-grep/
    - http://mislav.net/js/c-is-for-cookie/
    - http://mislav.net/rails/branching-the-database-along-with-your-code/
- [[Dotfiles]]]
  - https://github.com/peterpme/dotfiles/blob/dc0fc87b17e253b87ae1b7e221a9d255c03c5206/.ssh/config
- Crontab
  - https://github.com/bf4/Notes/blob/d790c4c19e784c42f697ff9bb6e97d3c45bbbbd0/crontab.txt
- Other
  - https://github.com/mrzool/bash-sensible
  - https://github.com/mrzool/unix-as-ide