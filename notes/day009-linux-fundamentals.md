# Day 9 — Linux Fundamentals for Security Analysts

**Track:** SOC / Blue Team  
**Topic:** Linux Fundamentals for Security Analysts  
**Status:** Theory reviewed; practical exercises to be completed in Kali Linux / authorized labs

## 1. Why Linux matters in SOC

Linux is widely used for web servers, cloud infrastructure, containers, and security tooling. A SOC analyst should be comfortable navigating the filesystem, checking users and processes, understanding permissions, and searching logs.

**Mental model:** Logs are the machine's records; users are its accounts; processes are its running programs; permissions control who can access or change files.

## 2. Important Linux paths

| Path | What it contains | SOC relevance |
|---|---|---|
| `/var/log/` | Many system and application log files | Investigate authentication, system, and application events |
| `/etc/passwd` | Local user-account information | Review accounts and identify unexpected entries |
| `/etc/shadow` | Sensitive password information, including password hashes where applicable | Restricted authentication data that must be protected |
| `/home/` | Users' home directories | Review user files and relevant artifacts |
| `/tmp/` | Temporary files | Attackers may place files here, but legitimate software also uses it |

**Important:** A file in `/tmp/` is not automatically malicious. Investigate its origin, owner, creation time, contents, permissions, execution, and related processes.

### `/etc/passwd` vs `/etc/shadow`

- `/etc/passwd` contains local account information.
- `/etc/shadow` contains sensitive password-related information, including password hashes where applicable, and is normally restricted.

**Memory aid:** `passwd` = account information; `shadow` = protected password-hash information.

## 3. Essential commands

| Command | Purpose |
|---|---|
| `ls -la` | List directory contents in long format, including hidden entries |
| `cat filename` | Display a file's contents |
| `tail filename` | Display the end of a file |
| `tail -f filename` | Follow new lines added to a file |
| `grep "pattern" filename` | Display lines matching a text pattern |
| `ps aux` | Display a process listing |
| `who` | Display current login sessions |
| `last` | Display recorded historical login sessions |
| `chmod` | Change file permissions |
| `chown` | Change file ownership |

**Quick command memory:**
- `ls` — What's here?
- `cat` — What's inside?
- `grep` — Find matching text.
- `tail -f` — Watch new log lines.
- `ps aux` — What's running?
- `who` — Who is logged in now?
- `last` — What login sessions were recorded previously?
- `chmod` — Change what users can do.
- `chown` — Change who owns it.

## 4. Linux permissions

Example:

```text
-rwxr-xr--
```

The permission groups are read from left to right:

```text
owner   group   others
rwx     r-x     r--
```

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission not granted |

For `-rwxr-xr--`:
- **Owner (`rwx`):** read, write, and execute.
- **Group (`r-x`):** read and execute; no write.
- **Others (`r--`):** read only.

The leading `-` indicates a regular file. A leading `d` indicates a directory.

**SOC relevance:** Overly broad permissions, such as world-writable permissions, can create security risks. A permission setting alone does not prove compromise; investigate the file's purpose and context.

## 5. Searching logs with `grep`

`grep` searches text for a matching pattern and prints matching lines.

```bash
grep "Failed password" /path/to/authentication.log
```

The exact wording depends on the system and log source.

Useful variations:

```bash
grep -i "failed password" /path/to/logfile
grep -c "Failed password" /path/to/logfile
```

- `-i` ignores case.
- `-c` counts matching lines.

A SOC analyst can search for failed and successful authentication events, then investigate timestamps, usernames, source IP addresses, and surrounding activity.

**Important:** Failed logins followed by a success may be suspicious, but do not by themselves prove an attack. Correlate the events and investigate context.

## 6. Kali Linux: when `/var/log/auth.log` is missing

On this Kali installation, checking:

```bash
ls -l /var/log/auth.log
```

returned:

```text
No such file or directory
```

This does not necessarily indicate a problem. The system may be using the systemd journal instead of a traditional `auth.log` file.

Useful alternatives:

```bash
sudo journalctl -n 30
sudo journalctl | grep -i "failed password"
sudo journalctl | grep -i "accepted password"
sudo journalctl -u ssh
sudo journalctl -f
```

- `journalctl` reads logs collected by systemd's journal.
- `-n 30` shows the latest 30 entries.
- `-u ssh` filters for the SSH service unit, if present.
- `-f` follows new journal entries.
- `grep` filters the journal output for matching text.

The SSH service may not be installed or running, and service names can vary. If no matching entries appear, that does not prove there was no authentication activity; check the available log source and time range.

## 7. A basic SOC investigation workflow

When investigating suspicious SSH authentication activity:

1. Identify the relevant log source.
2. Search for failed and successful authentication events.
3. Record timestamps, usernames, source addresses, and outcomes.
4. Compare the events with expected user and system activity.
5. Check related login sessions and processes where appropriate.
6. Build a timeline and correlate other available evidence.
7. State what the evidence supports, and what remains unconfirmed.

**Memory chain:** Find the log source → search events → identify user, source, time, and result → correlate activity → build a timeline → assess whether activity is suspicious.

## 8. Day 2 + Day 9 connection

- **Day 2 — Networking:** IP addresses, ports, and protocols help explain how communication moves between systems.
- **Day 9 — Linux:** Logs, users, processes, files, and permissions help explain activity on a Linux host.

Together, they help an analyst connect network activity with events recorded on the machine. SSH commonly uses destination port 22, while the client's source port may be different.

## 9. Mistakes and lessons learned

| Mistake or assumption | What I learned |
|---|---|
| Assuming `/var/log/auth.log` must exist on every Linux system | Log locations and setups vary; Kali may use the systemd journal |
| Assuming every file in `/tmp/` is malicious | Legitimate software uses temporary directories too; investigate context |
| Treating failed logins followed by a success as proof of an attack | It is a signal to investigate, not a final conclusion |
| Confusing `who` and `last` | `who` shows current sessions; `last` shows recorded historical sessions |
| Confusing `chmod` and `chown` | `chmod` changes permissions; `chown` changes ownership |

## 10. Corrected review answers

1. **What is `/var/log/`?** A directory containing many system and application logs that help analysts investigate events. It does not necessarily contain every event.
2. **What is `/etc/passwd`?** A file containing local user-account information.
3. **What is `/etc/shadow`?** A restricted file containing sensitive password-related information, including password hashes where local password authentication is used.
4. **Why is `/tmp/` interesting to a SOC analyst?** Legitimate programs use it for temporary files, but attackers may also place files or scripts there. Investigate the file's origin and behavior rather than assuming it is malicious.
5. **What does `ls -la` do?** Lists directory contents in long format, including hidden entries.
6. **What does `cat` do?** Displays file contents.
7. **What does `tail -f` do?** Displays the end of a file and follows new lines as they are added.
8. **What does `grep` do?** Searches text for a pattern and displays matching lines.
9. **What does `ps aux` show?** A listing of processes.
10. **What is the difference between `who` and `last`?** `who` displays current login sessions; `last` displays recorded historical login sessions.
11. **What is the difference between `chmod` and `chown`?** `chmod` changes permissions; `chown` changes ownership.
12. **What does `r` mean?** Read.
13. **What does `w` mean?** Write.
14. **What does `x` mean?** Execute.
15. **What can the owner do in `rwxr-xr--`?** Read, write, and execute.
16. **What can the group do?** Read and execute.
17. **What can others do?** Read only.
18. **Why isn't every suspicious file automatically malware?** Legitimate software can create files that look unusual. Investigate evidence and context before deciding.
19. **How can `grep` help investigate SSH activity?** It filters large log sources for relevant authentication messages, making it easier to examine failed and successful attempts and correlate them.
20. **How does Day 9 connect to Day 2?** Networking helps explain remote communication; Linux logs and host information help explain what happened on the machine.

## 11. Practical work checklist

- [ ] Run `ls -la /` and inspect the top-level filesystem.
- [ ] View `/etc/passwd` and identify the general account-entry format.
- [ ] Run `ps aux` and inspect the process listing.
- [ ] Practise `grep` on a log file supplied by an authorized lab.
- [ ] Use `journalctl` on Kali if the expected `auth.log` file is absent.
- [ ] Complete relevant Linux Fundamentals exercises on TryHackMe or another authorized training platform.
- [ ] Record one real observation from the lab in this note.

## Final memory map

```text
LINUX SOC
  ├── FILES: /var/log, /home, /tmp
  ├── ACCOUNTS: /etc/passwd, /etc/shadow
  ├── PROCESSES: ps aux
  ├── SESSIONS: who, last
  ├── PERMISSIONS: r, w, x
  └── LOG SEARCH: grep, journalctl

SOC mindset:
Observe → Investigate → Correlate → Build a timeline → Conclude from evidence
```

**One-line revision:** Linux SOC work means understanding files, accounts, processes, permissions, and logs so you can investigate activity on a host.
