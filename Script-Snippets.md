## Replace Pattern

```bash
replace_pattern() {
  local pattern
  local file
  pattern="$1"
  file="$2"
  if [ "$(uname)" = Linux ]; then
    sed -i "${pattern}" "${file}"
  else
    sed -i '' -e "${pattern}" "${file}"
  fi
}
```

## RC management

```bash
append_to_rc() {
  local rc="bash_profile"

  local text="$1" $rc
  local skip_new_line="${2:-0}"

  if [ -w "$HOME/.${rc}.local" ]; then
    rc_path="$HOME/.${rc}.local"
  else
    rc_path="$HOME/.${rc}"
  fi

  if ! grep -Fqs "$text" "$rc_path"; then
    if [ "$skip_new_line" -eq 1 ]; then
      printf "%s\n" "$text" >> "$rc_path"
    else
      printf "\n%s\n" "$text" >> "$rc_path"
    fi
  fi
}

rc_status() {
  local rc="bash_profile"

  local text="$1" $rc
  local skip_new_line="${2:-0}"

  if [ -w "$HOME/.${rc}.local" ]; then
    rc_path="$HOME/.${rc}.local"
  else
    rc_path="$HOME/.${rc}"
  fi

  if grep -Fqs "$text" "$rc_path"; then
    echo -e "${rc_path} contains '${text}'" >&2
  else
    echo -e "ERROR: ${rc_path} does NOT contain '${text}'" >&2
  fi
}
```

## Check if still running

```bash
# https://github.com/stitchfix/pingful/blob/master/pingful
(
  while true
  do
    output=`ps aux | grep pos | grep psql 2>&1`

    if [[ $output =~ "pos" ]]
    then
      echo "$(date)    still running"
    else
      echo "$(date)    done"
      exit
    fi

    sleep 5
  done
) &
disown
```

## Wait MySQL Query

```bash
# Usage:
#  bin/wait_query
#  WAIT_INTERVAL=2 bin/wait_query

set -eo pipefail

WAIT_INTERVAL="${WAIT_INTERVAL:-0.5}"

logstamp() {
  # http://unix.stackexchange.com/a/162615
  if [ "$(uname)" = Linux ]; then
    printf "[%s]" "$(TZ='America/Chicago' date +'%Y-%m-%d %H:%M:%S.%N')"
  else
    printf "[%s]" "$(TZ='America/Chicago' date +'%Y-%m-%d %H:%M:%S')"
  fi
}

wait_mysql() {
  if pgrep mysql -a; then
    echo "$(logstamp) waiting on MySQL to finish running" >&2
    while pgrep mysql &> /dev/null; do
      printf '.'
      sleep "$WAIT_INTERVAL"
    done
    echo "$(logstamp) MySQL finished running" >&2
  fi
}

wait_mysql
```

## Inspect running MySQL Queries

```bash
print_mysql_processes() {
  if command -v pstree &>/dev/null; then
    pgrep mysql \
    | while read -r pid; do
      echo "MySQL Running: pid=$pid"
      pstree "$pid" --arguments --show-parents --highlight-all  --long --show-pgids --show-pids
  done
  elif [ "$(uname)" = Linux ]; then
    ps jfx --pid "$(pgrep mysql | head -1)"
  else
    ps jx -p "$(pgrep mysql | head -1)"
  fi
}

check_mysql_running() {
  if pgrep mysql &> /dev/null; then
    echo "$(logstamp) WARN: MySQL is running: $(print_mysql_processes | strip_line_breaks)" >&2
    exit 1
  else
    echo "No other MySQL query running. We are good to make a query!"
  fi
}
```

## Strip line breaks

```bash
# https://stackoverflow.com/questions/1251999/how-can-i-replace-a-newline-n-using-sed
strip_line_breaks() {
  while read -r line; do
    # Can't use printf as it tries to interpolate
    # shellcheck disable=SC2059
    echo "$line<BR>" | tr '\n' ' '
  done
}
```

## Strip tabs

```bash
strip_line_breaks() {
  while read -r line; do
    # Can't use printf as it tries to interpolate
    # shellcheck disable=SC2059
    echo "$line<TAB>" | tr '\t' ' '
  done
}

```