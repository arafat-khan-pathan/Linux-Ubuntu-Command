# OS Exam Notes: Commands, Q&A, Tricks

## Commands used in your four parts

The four parts are Assignment 01 (`server.log`), Assignment 02 (`library.log` + scripts), and Class Test Set A and Set B. Only commands that appear in them are listed.

| Command | What it does | Example from your work |
| --- | --- | --- |
| `pwd`, `cd`, `ls -R` | Show folder, change folder, list with subfolders | `cd bash_assignment`, `ls -R` |
| `mkdir`, `touch` | Make folder, make empty file | `mkdir logs reports`, `touch member_report.sh` |
| `cp`, `mv` | Copy, move | `cp ~/Downloads/server.log ~/bash_assignment/logs/` |
| `cat`, `echo -e` | Show file, print text (`-e` reads `\n`) | `echo -e "api 246\nauth 155" > reports/modules.txt` |
| `head -n`, `tail -n` | First / last lines | `head -n 5 logs/server.log` |
| `wc -l / -w / -m` | Count lines / words / characters | `wc -l logs/server.log` → 818 |
| `cut -d' ' -f3` | Take a column (`-d` separator, `-f` field) | `cut -d' ' -f3 server.log` |
| `sort`, `sort -nr`, `sort -k2,2nr` | Sort; numbers high to low; by 2nd column | `sort -k2,2nr modules.txt \| head -n 3` |
| `uniq -c` | Count repeated lines (sort first) | `... \| sort \| uniq -c \| sort -nr` |
| `grep` | Find lines | `grep -n` (line no.), `-c` (count), `-v` (not), `-w` (whole word), `-E` (A\|B) |
| `grep` anchors | `^` start of line, `$` end of line | `grep '^2026-03-03 08:' server.log`, `grep 'timeout$' server.log` |
| `sed 's/old/new/g'` | Replace text; no `-i` = preview only, `-i` = save | `sed -i 's/ERROR/CRITICAL/g' errors.log` |
| `awk -F'sep' '{print $n}'` | Take columns with any separator | `awk -F'\|' '{print $3}' library.log` |
| `>` | Save output to file (overwrite) | `grep 'ERROR' server.log > reports/errors.log` |
| `\|` | Pipe: left output goes into right command | `grep "OVERDUE" library.log \| wc -l` |
| `$(...)` | Store command output in a variable | `critical_count=$(grep -c "CRITICAL" server.log)` |
| `$1`, `$#` | First argument, number of arguments | `if [ $# -eq 0 ]` |
| `if / elif / else / fi` | Decisions in a script | `if [ "$n" -gt 2 ]; then ... fi` |
| `for ... in ...; do ... done` | Loop | `for m in "${members[@]}"` |
| `function() { }`, `local` | Reusable block; variable only inside it | `get_checkout_count() { local member="$1"; ... }` |
| `exit 1` | Stop script with an error code | after the usage / file-not-found message |

## Assignment 01: server.log (818 lines)

Line format: `DATE TIME LEVEL [module] IP message`. Fields with space as separator: 1 date, 2 time, 3 level, 4 module, 5 IP.

| Q | Task | Command | Result |
| --- | --- | --- | --- |
| 1 | Make folders, copy the log, check | `mkdir bash_assignment`, `cd bash_assignment`, `mkdir logs reports`, `cp ~/Downloads/server.log ~/bash_assignment/logs/`, `ls -R` | `logs` has server.log, `reports` is empty |
| 2 | First and last 5 lines | `head -n 5 logs/server.log`, `tail -n 5 logs/server.log` | First entry 00:06:41, last entry 23:58:32 |
| 2 | Lines, words, characters | `wc -l logs/server.log`, `wc -w ...`, `wc -m ...` | 818 lines, 7012 words, 57076 characters |
| 2 | First and last timestamp only | `head -n 1 logs/server.log \| cut -d' ' -f1-2` and `tail -n 1 ...` | 2026-03-03 00:06:41 and 2026-03-03 23:58:32 |
| 3 | Count each log level, high to low | `cut -d' ' -f3 server.log \| sort \| uniq -c \| sort -nr` | INFO 526, WARNING 179, ERROR 101, DEBUG 10, FATAL 2 |
| 3 | Is the server healthy? | (read from counts) | No: 101 ERROR, 179 WARNING, 2 FATAL show serious problems |
| 4 | First and last ERROR with line number | `grep -n 'ERROR' server.log \| head -n 1` and `... \| tail -n 1` | Line 25 (01:45:43, api timeout) and line 812 (23:34:12, database timeout) |
| 4 | Lines between them | 812 − 25 − 1 | 786 lines |
| 5 | Save ERROR lines, rename them | `grep 'ERROR' server.log > ~/bash_assignment/reports/errors.log`, then `sed -i 's/ERROR/CRITICAL/g' errors.log` | File now has CRITICAL lines |
| 5 | Check counts match | `grep -c 'CRITICAL' reports/errors.log` and `grep -c 'ERROR' logs/server.log` | 101 and 101 |
| 6 | Which hours exist | `cut -d' ' -f2 logs/server.log \| cut -d: -f1 \| sort \| uniq` | Hours 00 to 23 |
| 6 | Entries in hour 08, 14, 21 | `grep -c '^2026-03-03 08:' logs/server.log` (same for 14, 21) | 26, 94, 30 |
| 6 | ERROR in those hours | `grep '^2026-03-03 14:' logs/server.log \| grep 'ERROR' \| wc -l` | 3, 45, 1 |
| 7 | Count per module, high to low | `cut -d' ' -f4 logs/server.log \| sort \| uniq -c \| sort -nr` | api 246, auth 155, scheduler 145, cache 101, payment 88, database 83 |
| 7 | Save as a report | `echo -e "api 246\nauth 155\nscheduler 145\ncache 101\npayment 88\ndatabase 83\n" > reports/modules.txt` | `cat reports/modules.txt` shows the 6 lines |
| 7 | Top 3 modules | `sort -k2,2nr reports/modules.txt \| head -n 3` | api 246, auth 155, scheduler 145 |
| 8 | Total failed logins | `grep 'Failed login' logs/server.log \| wc -l` | 129 |
| 8 | Failed logins per IP | `grep 'Failed login' logs/server.log \| cut -d' ' -f5 \| sort \| uniq -c \| sort -nr` | 58 for 203.0.113.77, then 17, 14, 13, 12, 10, 5 |
| 8 | Inspect the top IP | `grep '203.0.113.77' logs/server.log` | Many failed `admin` logins, then a login success at 02:40:12 and the admin account locked (FATAL) |
| 9 | All lines of the date | `grep '^2026-03-03' logs/server.log \| wc -l` | 818 |
| 9 | Lines ending in timeout | `grep 'timeout$' logs/server.log \| wc -l` | 47 |
| 9 | Your own pattern | `grep '^2026-03-03.*ERROR' logs/server.log \| wc -l` | 101 (all ERRORs of one day) |
| 10 | ERROR in database module | `grep '\[database\]' logs/server.log \| grep 'ERROR' \| wc -l` | 46 |

### Written answers (clean wording for the exam)

- **Q3:** The most common levels are INFO (526) and WARNING (179). The server is not healthy: 101 ERROR, 179 WARNING and 2 FATAL messages show serious problems.
- **Q6:** Hour 14:00 is the most dangerous: it has the most ERROR entries (45 of its 94 log entries).
- **Q8:** 203.0.113.77 is the most suspicious IP, with 58 failed login attempts, ending in an admin account lock.
- **Q9:** The pattern `^2026-03-03.*ERROR` finds all ERROR entries of a given date, so an administrator can investigate that day's errors.

> In Q3 you wrote "526,179 occurrences", which reads as one number. Write "526 and 179" instead. In Q6 you wrote "45 logs"; say "45 ERROR entries".

## Assignment 02: library.log (30 lines) and two scripts

Line format: `CHK-ID | date | member | book | days | STATUS`. With `awk -F'|'`: $3 = member, $4 = book, $6 = status.

### Q1: Terminal commands

| Q | Task | Command | Result |
| --- | --- | --- | --- |
| Setup | Make folder, move files in | `mkdir assignment__02`, `cd assignment__02`, `mv ~/Downloads/library.log .` | `ls` shows library.log and the pdf |
| 1a | Count lines | `wc -l < library.log` and `wc -l library.log` | `30` and `30 library.log` (second form prints the filename) |
| 1a | Show overdue lines | `grep "OVERDUE" library.log` | 8 lines (CHK-2002, 2006, 2009, 2013, 2017, 2022, 2028, 2030) |
| 1b | Member and book of each overdue | `grep "OVERDUE" library.log \| awk -F' \\\| ' '{print $3,$4}'` | bob clean\_code, bob the\_mythical\_man\_month, dave design\_patterns, alice the\_mythical\_man\_month, carol the\_mythical\_man\_month, bob the\_pragmatic\_programmer, carol the\_pragmatic\_programmer, eve clean\_code |
| 1c | Overdue count per member | `grep "OVERDUE" library.log \| awk -F'\|' '{print $3}' \| sort \| uniq -c \| sort -r` | bob 3, carol 2, eve 1, dave 1, alice 1 |
| 1c | Same in one awk | `awk -F'\|' '$6 == " OVERDUE" {print $3}' library.log \| sort \| uniq -c \| sort -r` | Same result |
| 1d | Most borrowed book | `awk -F'\|' '{print $4}' library.log \| sort \| uniq -c \| sort -nr \| head -1` | 7 clean\_code |
| 1d | All book counts | `... \| sort \| uniq -c` | algorithms\_unlocked 6, clean\_code 7, design\_patterns 6, the\_mythical\_man\_month 5, the\_pragmatic\_programmer 6 |

### Q2: member\_report.sh (run as `bash member_report.sh bob`)

| Part | Task | Code |
| --- | --- | --- |
| 2a | Usage check | `if [ $# -eq 0 ]; then echo "Usage: ./member_report.sh <member_name>"; exit 1; fi` |
| 2b | Function: count checkouts | `get_checkout_count() { local member="$1"; grep -w "$member" library.log \| wc -l; }` then `get_checkout_count "$1"` → `6` |
| 2c | Function: status breakdown | `show_status_breakdown() { local member="$1"; local statuses=("RETURNED" "ACTIVE" "OVERDUE"); for status in "${statuses[@]}"; do count=$(grep -w "$member" library.log \| grep -c "$status"); echo "$status: $count"; done; }` → RETURNED: 3, ACTIVE: 0, OVERDUE: 3 |
| 2d | Warning by overdue count | `overdue=$(show_status_breakdown "$1" \| grep "OVERDUE" \| awk '{print $2}')` then `if [ "$overdue" -gt 2 ]` WARNING: $1 has multiple overdue books! / `elif [ "$overdue" -gt 0 ]` NOTICE: $1 has an overdue book. / `else` All clear for $1. |
| 2e | Final report | `echo "=== Member Report: $1 ==="`, `total=$(get_checkout_count "$1")`, `echo "Total checkouts: $total"`, `show_status_breakdown "$1"` |

### Q3: overdue\_alert.sh (run as `bash overdue_alert.sh`)

| Part | Task | Code |
| --- | --- | --- |
| 3a | Check the file exists | `if [ ! -f "library.log" ]; then echo "Error: library.log not found" >&2; exit 1; fi` |
| 3b | Alert level | `overdue_count=$(grep -c "OVERDUE" library.log)` then `-gt 5` → ALERT: High overdue rate – notify members immediately. / `-gt 2` → CAUTION: Some books are overdue – send reminders. / else STATUS OK. Output with 8 overdue: ALERT |
| 3c | Overdue per member | `members=("alice" "bob" "carol" "dave" "eve")`, `for m in "${members[@]}"; do c=$(grep "$m" library.log \| grep -c "OVERDUE"); echo "$m – overdue: $c"; done` → alice 1, bob 3, carol 2, dave 1, eve 1 |
| 3d | Highlight OVERDUE | `sed 's/OVERDUE/*** OVERDUE ***/g' library.log` and add `\| grep "OVERDUE"` to see only those 8 lines |

## Class Test Set A (20 marks, server.log)

Line format: `DATE TIME LEVEL IP METHOD PATH STATUS BYTES USER_AGENT`. Fields: $1 date, $2 time, $3 level, $4 ip, $5 method, $6 path, $7 status, $8 bytes. The test paper has no answers, so these are model answers written by me; they were not run on your log file.

| Q | Task | Answer |
| --- | --- | --- |
| 1a | Count ERROR lines | `grep -c " ERROR " server.log` |
| 1b | CRITICAL lines with line numbers | `grep -n "CRITICAL" server.log` |
| 1c | ERROR and CRITICAL in one grep | `grep -E "ERROR\|CRITICAL" server.log` |
| 2a | Total requests from 10.0.0.55 | `grep -c "10\.0\.0\.55" server.log` |
| 2b | Of those, how many CRITICAL | `grep "10\.0\.0\.55" server.log \| grep -c "CRITICAL"` |
| 2c (bonus) | POST with path starting /api/login | `awk '$5=="POST" && $6 ~ /^\/api\/login/' server.log` or `grep -E " POST /api/login" server.log` |
| 3a (bonus) | Top 3 IPs by requests | `awk '{print $4}' server.log \| sort \| uniq -c \| sort -nr \| head -3` |
| 4a | Preview WARN → WARNING | `sed 's/WARN/WARNING/g' server.log` (no `-i`, so the file is not changed) |
| 5a | Variable with CRITICAL count | `critical_count=$(grep -c "CRITICAL" server.log)` |
| 5b | If / else message | `if [ "$critical_count" -gt 2 ]; then echo "ALERT: Critical threshold breached"; else echo "System stable"; fi` |
| 5c | Logs from 2pm to 4pm | `awk '$2 >= "14:00:00" && $2 <= "16:00:00"' server.log` |

> Why `\.` in the IP: a plain `.` in grep means any character, so `10.0.0.55` can also match `10x0x0x55`. Escape it as `\.`.

## Class Test Set B (20 marks, server.log)

Same log format and fields as Set A. These are my model answers; the paper has none and I did not run them on your file.

| Q | Task | Answer |
| --- | --- | --- |
| 1a | Count lines | `wc -l server.log` |
| 1b | Last 5 lines, level of the last one | `tail -n 5 server.log`, then `tail -n 1 server.log \| awk '{print $3}'` |
| 1c (bonus) | Path starts with /api, how many | `awk '$6 ~ /^\/api/' server.log \| wc -l` |
| 2a | Requests from scanner IP 0.0.0.0 | `grep -c "0\.0\.0\.0" server.log` |
| 2b | Of those, not status 200 | `grep "0\.0\.0\.0" server.log \| grep -v " 200 "` |
| 2c (bonus) | Same as 1c | `awk '$6 ~ /^\/api/' server.log \| wc -l` |
| 3a (bonus) | Unique status codes ascending | `awk '{print $7}' server.log \| sort -n \| uniq` |
| 3a (bonus) | Top 3 paths with counts | `awk '{print $6}' server.log \| sort \| uniq -c \| sort -nr \| head -3` |
| 4a | Preview 0.0.0.0 → REDACTED | `sed 's/0\.0\.0\.0/REDACTED/g' server.log` |
| 5a | Variable with 403 count | `forbidden_count=$(awk '$7==403' server.log \| wc -l)` |
| 5b | If / else message | `if [ "$forbidden_count" -gt 5 ]; then echo "High: possible intrusion attempt"; else echo "Low: minor access violations"; fi` |
| 5c | Logs from 2pm to 4pm | `awk '$2 >= "14:00:00" && $2 <= "16:00:00"' server.log` |
| 5d | File check at the top of the script | `if [ ! -f server.log ]; then echo "Error: server.log not found"; exit 1; fi` |

> Set A and Set B repeat: the 2pm to 4pm question (5c), a count in a variable with `$(...)`, an if/else message, and a `sed` preview. Practise those four first.

## Exam tricks

| Situation | Trick |
| --- | --- |
| "Count ..." | `grep -c` or `... \| wc -l`. Both work; `wc -l` is safest in a pipeline. |
| "Rank / top N / most common" | Always this chain: `cut or awk` → `sort` → `uniq -c` → `sort -nr` → `head -N`. Memorise it as one piece. |
| "Preview, do not save" | `sed` without `-i`. With `-i` the file is changed. |
| "Both A and B in one grep" | `grep -E "A\|B"`. |
| "Starts with / ends with" | `^` at the front, `$` at the end: `grep '^2026-03-03 14:'`, `grep 'timeout$'`. |
| "Between 2pm and 4pm" | `awk '$2 >= "14:00:00" && $2 <= "16:00:00"'`. |
| "Store in a variable" | `name=$(command)` with no spaces around `=`. Use it as `"$name"`. |
| "Exact command only" | Write the command alone first, then the result. No marks for wrong output, so run it and check. |
| Script question | Order of a file check: test `-f`, print error, `exit 1`, then `fi`. Put it at the top of the script. |
| Two-word results | Use a comma in awk `print $3,$4` to get a space. Without the comma the words stick together (`bobclean_code`). |
| Sorting counts | `sort -nr` for numbers. Plain `sort` puts 10 before 2. |

## Memory tricks

| Topic | Trick |
| --- | --- |
| Ranking chain | **"Cut, Sort, Count, Sort, Head"**: `cut` → `sort` → `uniq -c` → `sort -nr` → `head`. Say it like a song. |
| `uniq` needs sort | Uniq only sees neighbours. "**Sort before you Uniq**", S before U in the alphabet. |
| `-f` vs `-F` in awk | Big **F** = **F**ield separator (`-F'\|'`). Small `-f` = **f**ile of code, and gives the error "cannot open". |
| `cut -d -f` | **D**elimiter = the cut mark, **F**ield = which piece to keep. |
| grep options | **c**ount, **n**umber, **v** = reverse (like a "V" flip), **w** = whole word, **E** = Extra regex (`\|`). |
| Anchors | `^` points up = start. `$` is the end, like money you get at the end. |
| `sed -i` | **i** = **i**n place. No `-i` = just a preview. |
| `>` vs `\|` | Arrow `>` goes to a file. Pipe `\|` goes to the next command. |
| `wc -l < file` vs `wc -l file` | With `<` only the number prints. With the name, `30 library.log` prints. |
| Variable | `x=$(cmd)`: the dollar-bracket grabs the answer. No spaces around `=`. |
| if test | `-gt` greater, `-eq` equal, `-f` file exists, `!` not. Check-file: `! -f` = "file not found". |
| `$#` and `$1` | `$#` = how \*\*#\*\*many arguments. `$1` = the **1**st one. |
| Array loop | `"${arr[@]}"` : the `@` means **a**ll items. |

## Mistakes in your screenshots and the fix

| What happened | Why | Fix |
| --- | --- | --- |
| `awk: cannot open " \| "` | Used small `-f`, which means "read code from a file" | Use capital `-F`: `awk -F' \\\| '` or `awk -F'\|'` |
| `bobclean_code` (words stuck) | `{print $3 $4}` has no comma | `{print $3,$4}` |
| `greb: command not found`, `grap: command not found` | Typo in `grep` | Retype. Ubuntu suggests the right name |
| `awk ... '{print $3,,$4}'` shows no output | Two commas in a row | One comma only |
| `sort \| uniq -c` gives odd counts | Not sorted before `uniq` | Always `sort` first |
| `grep` count is too high or too low | `-c` counts lines, not words; no `-w` matches parts of words | Use `-w` for a whole word, check with `grep -n` |
| `10.0.0.55` also matches other text | `.` in grep means any character | Escape it: `10\.0\.0\.55` |
| `[: -gt: unary operator expected` | Variable is empty and not in quotes | Write `[ "$count" -gt 2 ]` and check the grep ran |
| `Permission denied` on `./member_report.sh` | Script has no execute bit | `chmod +x member_report.sh` or run `bash member_report.sh bob` |
| Script prints the usage message | Ran without a member name | `bash member_report.sh bob` |
| `sed -i` changed the original | `-i` saves in place | Test without `-i` first, or copy the file before |
