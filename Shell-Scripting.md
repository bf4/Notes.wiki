- http://ss64.com/bash/syntax-pronounce.html


## Bash

### Common

```bash
abspath="$(cd "${0%/*}" 2>/dev/null; echo "$PWD"/"${0##*/}")"
root_dir=`dirname "$abspath"`
```

### Common environment variables

  
`PATH` - Sets the search path for any executable command. Similar to the PATH variable in MSDOS.  
  
`HOME` - Home directory of the user.  
  
`MAIL` - Contains the path to the location where mail addressed to the user is stored.   
  
`IFS` - Contains a string of characters which are used as word seperators in the command line. The string normally consists of the space, tab and the newline characters. To see them you will have to do an octal dump as follows:  
  

    
    $ echo $IFS | od -bc

  
`PS1` and `PS2` - Primary and secondary prompts in bash. PS1 is set to `$` by default and PS2 is set to `>` . To see the secondary prompt, just run the command :  
  

    
    $ ls |

  
... and press enter.  
  
`USER` - User login name.  
  
`TERM` - indicates the terminal type being used. This should be set correctly for editors like Vim to work correctly.  
  
`SHELL` - Determines the type of shell that the user sees on logging in.  
  


To see what are the values held by the above environment variables, just do an `echo` of the name of the variable preceded with a `$`.

  
For example, if I do the following:  
  

    
    $ echo $USER
    ravi

  
... I get the value (My login name) which is stored in the environment variable `USER`.  
  


### Some bash shell scripting rules

  


  * The first line in your script must be `#!/bin/bash`  
... that is a `#` (Hash) followed by a `!` (bang) followed by the path of the shell. This line lets the environment know the file is a shell script and the location of the shell.
  * Before executing your script, you should make the script executable. You do it by using the following command:  
  

    
    $ chmod ugo+x your_shell_script.sh

  

  * The name of your shell script must end with a `.sh` . This lets the user know that the file is a shell script. This is not compulsary but is the norm.

### Conditional statements

#### 'if' Statement

The 'if' statement evaluates a condition which accompanies its command line.  
syntax:  
  

    
    if condition_is_true
    then
       //execute commands
    else
      //execute commands
    fi
    

  
'if' condition also permits multi-way branching. That is you can evaluate more conditions if the previous condition fails.  
  

    
    if condition_is_true
    then
       //execute commands
    elif another_condition_is_true
    then
       //execute commands
    else
       //execute commands
    fi
    

  
Example :  
  

    
    if grep "aboutlinux" thisfile.html
    then
       echo "Found the word in the file"
    else
       echo "Sorry no luck!"
    fi

  


#### if's companion - test

  
`test` is an internal feature of the shell. 'test' evaluates the condition placed on its right, and returns either a true or false exit status. For this purpose, 'test' uses certain operators to evaluate the condition. They are as follows:  
  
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
    

  
In the above example, I have used square brackets instead of the keyword test - which is another way of doing the same thing.  
  

    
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

#### Case statement

Case statement is the second conditional offered by the shell.  
Syntax:  
  

    
    case expression in
    pattern1) //execute commands ;;
    pattern2) //execute commands ;;
    ...
    esac

  
The keywords here are in, case and esac. The ';;' is used as option terminators. The construct also uses ')' to delimit the pattern from the action.  
  
  
Example:  
  

    
    ...
    echo "Enter your option : "
    read i;
    
    case $i in
    1) ls -l ;;
    2) ps -aux ;;
    3) date ;;
    4) who ;;
    5) exit
    esac

  


The last `case` option need not have `;;` but you can provide them if you want.

  
Here is another example:  
  

    
    case `date |cut -d" " -f1` in
    Mon) commands ;;
    Tue) commands ;;
    Wed) commands ;;
    ...
    esac

  
Case can also match more than one pattern with each option.You can also use shell wild-cards for matching patterns.  
  

    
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

  
In the above case, if you enter YeS, YES,yEs and any of its combinations, it will be matched.  
  
This brings us to the end of conditional statements.  
  


### Looping Statements

  


#### while loop

  
`while` loop syntax -  
  

    
    while condition_is_true
    do
       //execute commands
    done

  
Example:  
  

    
    while [ $num -gt 100 ]
    do
    sleep 5
    done

  

    
    while :
    do
       //execute some commands
    done

  
The above code implements a infinite loop. You could also write 'while true' instead of 'while :' .  
Here I would like to introduce two keywords with respect to looping conditionals. They are _break_ and _continue_.  
  
`break` - This keyword causes control to break out of the loop.  
  
`continue` - This keyword will suspend the execution of all statements following it and switches control to the top of the loop for the next iteration.  
  


#### until loop

  
`until` complements `while` construct in the sense that the loop body here is executed repeatedly as long as the condition remains false.  
  
Syntax:  
  

    
    until false
    do
       //execute commands
    done

  
Example:  
  

    
    ...
    until [ -r myfile ]
    do
    sleep 5
    done

  
The above code is executed repeatedly until the file myfile can be read.  
  


#### for loop

  
`for` loop syntax :  
  

    
    for variable in list
    do
       //execute commands
    done

  
Example:  
  

    
    ...
    for x in 1 2 3 4 5
    do
       echo "The value of x is $x";
    done

  
Here the list contains 5 numbers 1 to 5. Here is another example:  
  

    
    for var in $PATH $MAIL $HOME
    do
       echo $var
    done

  
Suppose you have a directory full of java files and you want to compile those. You can write a script like this:  
  

    
    ...
    for file in *.java
    do
       javac $file
    done

  


You can use wildcard expressions in your scripts.   
Read [Regular Expressions Tutorial](http://www.aboutlinux.info/2006/01/learn-how-to-use-regular-expressions.html) to know more.

  


### Special symbols used in BASH scripting

  


  * `$*` - This denotes all the parameters passed to the script at the time of its execution. Which includes `$1`, `$2` and so on.
  * `$0` - Name of the shell script being executed.
  * `$#` - Number of arguments specified in the command line.
  * `$?` - Exit status of the last command.
  
The above symbols are known as positional parameters. Let me explain the positional parameters with the aid of an example.   
  
Suppose I have a shell script called my_script.sh . Now I execute this script in the command line as follows :  
  

    
    $ ./my_script.sh linux is a robust OS

  
... as you can see above, I have passed 5 parameters to the script. In this scenario, the values of the positional parameters are as follows:  


  * `$*` - will contain the values 'linux','is','a','robust','OS'.
  * `$0` - will contain the value `my_script.sh` - the name of the script being executed.
  * `$#` - contains the value 5 - the total number of parameters.
  * `$$` - contains the process ID of the current shell. You can use this parameter while giving unique names to any temporary files that you create at the time of execution of the shell.
  * `$1` - contains the value 'linux'
  * `$2` - contains the value 'is'
... and so on.  
  


### The set and shift statements

`set` - Lets you associate values with these positional parameters .  
  
For example, try this:  
  

    
    $ set `date`
    $ echo $1
    $ echo $*
    $ echo $#
    $ echo $2

  
`shift` - transfers the contents of a positional parameter to its immediate lower numbered one. This goes on as many times it is called.  
  
Example :  
  

    
    $ set `date`
    $ echo $1 $2 $3
    $ shift
    $ echo $1 $2 $3
    $ shift
    $ echo $1 $2 $3

  
To see the process Id of the current shell, try this:  
  

    
    $ echo $$
    2667

  
Validate that it is the same value by executing the following command:  
  

    
    $ ps -f |grep bash

  


### Make your BASH shell script interactive

  


#### read statement

  
Make your shell script interactive. `read` will let the user enter values while the script is being executed. When a program encounters the read statement, the program pauses at that point. Input entered through the keyboard id read into the variables following read, and the program execution continues.  
  
An example -  
  

    
    #!/bin/sh
    echo "Enter your name : "
    read name
    echo "Hello $name , Have a nice day."

  


### Exit status of the last command

  
Every command returns a value after execution. This value is called the exit status or return value of the command. A command is said to be `true` if it executes successfully, and `false` if it fails. This can be checked in the script using the `$?` positional parameter.  
  


### Resources for more detailed study of the BASH command

  
Linux Shell Scripting Tutorial @ [Cyberciti.biz](http://bash.cyberciti.biz/guide/Main_Page)  
Introduction to BASH Programming @ [Tldp.org](http://www.tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html)  
BASH FAQ @ [Greg's Wiki](http://mywiki.wooledge.org/BashFAQ?action=show&redirect=BashFaq)  
BASH Pitfalls @ [Greg's Wiki](http://mywiki.wooledge.org/BashPitfalls)  
Unix shell scripting resource @ [Shelldorado](http://www.shelldorado.com/)  

## Sources

- http://www.aboutlinux.info/2005/10/10-seconds-guide-to-bash-shell.html
- http://mywiki.wooledge.org/BashPitfalls
- http://www.catonmat.net/blog/the-definitive-guide-to-bash-command-line-history/
  - http://www.catonmat.net/download/bash-history-cheat-sheet.txt
- http://www.shelldorado.com/goodcoding/cmdargs.html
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

## Dotfiles Examples

- https://github.com/Bash-it/bash-it
- https://bitbucket.org/flowblok/shell-startup
- https://github.com/barryclark/bashstrap/blob/master/.bashrc
- https://github.com/donnemartin/dev-setup/blob/master/.bash_profile
- https://github.com/postmodern/dotfiles/blob/master/.bashrc
- https://github.com/stefanpenner/dotfiles/blob/master/.bash_profile
- https://github.com/jdpace/dotfiles/blob/master/home/.bashrc
- https://github.com/pjg/dotfiles/blob/master/.bash_profile
- https://github.com/tispratik/dotfiles/blob/master/bashrc
- https://github.com/dougmorato/env_settings/blob/569fc0546b7b13178d58e2ef189be094bd38af3b/bash/bashrc
- https://github.com/zerowidth/dotfiles/blob/master/bash_profile
- https://github.com/grosser/dotfiles/blob/master/dotbashrc
- https://github.com/JackDanger/dotfiles/blob/master/profile
- https://github.com/201-created/pear/blob/master/bash.sh
- https://github.com/eileencodes/dotfiles/blob/master/.bash_profile
- https://sanctum.geek.nz/cgit/dotfiles.git/tree/bash/bashrc
- https://github.com/companygardener/dotfiles/blob/b76d3a83f46b3d70e7d75573e2fc5728730f9c38/home/bashrc
- https://github.com/MattMSumner/dotfiles
- https://github.com/BlakeWilliams/dotfiles
- https://github.com/benrady/learnjs/blob/master/sspa
- https://github.com/markphelps/dotfiles
- https://github.com/iambowen/dotfiles/blob/master/bash_profile
- http://stackoverflow.com/a/13003854/170413
- https://github.com/rafaelfranca/dotfiles/blob/master/mac.sh
- https://github.com/bedrock-env/bedrock/blob/master/bin/git-wtf
- Emoji https://github.com/spicycode/dotfiles/commit/14adbda5140d138e3550976d982d30c4b647b0f4
- mine
  - https://github.com/bf4/dotfiles/commit/ea0768f2e60a58543fe1ca8e545c33488607b06e
  - https://github.com/bf4/dotfiles/blob/62cbbb8af2d77b2bb813ef3502b12bba1924091a/functions.bash
  - https://github.com/benjojo/-cmds/blob/0afdbe8d6aebbadca4a266567afb566d48a6ae49/%24
  - http://www.thegeekstuff.com/2008/09/bash-shell-take-control-of-ps1-ps2-ps3-ps4-and-prompt_command/
  - https://gist.github.com/ryknow/3303462/raw/2e2f9dd271f3caa83a435965664e59f0dd4626dc/.bashrc
  - https://github.com/jimeh/git-aware-prompt/blob/master/prompt.sh
  - http://stackoverflow.com/questions/338285/prevent-duplicates-from-being-saved-in-bash-history#answer-7449399
  -  http://unix.stackexchange.com/questions/1288/preserve-bash-history-in-multiple-terminal-windows
  - http://stackoverflow.com/a/19897118/879854
  -  https://github.com/magicmonty/bash-git-prompt#prompt-structure
  - http://www.mechanicalkeys.com/files/os/notes/tm.html
  -  https://github.com/livingsocial/ls-pair/blob/master/cheat_sheets/tmux%20cheat%20sheet.md
  - https://raw.githubusercontent.com/bf4/Notes/c8bf568f522cbc3a5baa4dfa67d2b2cd2408f6cb/notes.md

## Other

- Testing
  - https://github.com/jimeh/stub.sh
  - https://github.com/rockymadden/circleci-cli/blob/master/test/unit/help.bats
  - https://github.com/kward/shunit2/tree/master/source/2.1/doc
  - http://ngauthier.com/2012/02/quick-tests-with-bash.html
- Scripts
  - https://raw.githubusercontent.com/logentries/le_aws/master/install_le_aws.sh
  - https://github.com/coto/server-easy-install/blob/master/lib/core.sh
  - https://github.com/github/platform-samples/blob/master/api/bash/repo-list-export.sh
  - https://github.com/gioele/bashrc_dispatch/blob/master/bashrc_dispatch
  - https://github.com/garybernhardt/dotfiles/blob/master/bin/git-churn
  - http://pricees.github.io/2014/03/25/ssh-forwarding-the-parts-that-i-keep-forgetting/
  - http://stackoverflow.com/a/1371215
  - https://github.com/mathiasbynens/dotfiles/issues/237
  -  http://www.cyberciti.biz/faq/find-large-files-linux/
  - http://stackoverflow.com/a/1371215
- Crontab
  - https://github.com/bf4/Notes/blob/d790c4c19e784c42f697ff9bb6e97d3c45bbbbd0/crontab.txt
- Zsh
  - https://github.com/BlakeWilliams/dotfiles/blob/668acd6e8ebbd8844422ffbd63b6ad823330a27a/.zsh/aliases.zsh#L10-L13
  - https://github.com/jimeh/git-aware-prompt/blob/master/colors.sh
  - http://superuser.com/questions/519596/share-history-in-multiple-zsh-shell
- Sync
  - https://github.com/andsens/homeshick/wiki/Installation
  - https://github.com/lra/mackup
- Tmux
 - https://github.com/tmux-plugins/tpm
- Screen
- Vim
  - https://github.com/toranb/dotfiles/blob/master/vimrc
  - https://github.com/BlakeWilliams/dotfiles/blob/master/vim/colors.vim
  - https://github.com/MattMSumner/dotfiles/blob/master/vimrc.local
  - https://github.com/thoughtbot/dotfiles/pull/382
- OSX
  - http://brettterpstra.com/2013/02/09/quick-tip-jumping-to-the-finder-location-in-terminal/
  - https://github.com/robbyrussell/oh-my-zsh/blob/master/plugins/osx/osx.plugin.zsh
  -  https://github.com/jbtule/cdto
  -  http://stackoverflow.com/questions/5155528/check-if-a-mac-os-x-application-is-present
  - http://stackoverflow.com/questions/6682335/how-can-check-if-particular-application-software-is-installed-in-mac-os
  - brew
    - https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Tips-N'-Tricks.md
    - https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/FAQ.md#my-mac-apps-dont-find-usrlocalbin-utilities
    - https://github.com/Homebrew/homebrew/issues/41942
    -  https://github.com/Homebrew/homebrew/issues/25952

- Git
  -  https://github.com/thoughtbot/dotfiles/commit/7733711c3b82d2ead7680c20b42d89dfcb2230bf
  