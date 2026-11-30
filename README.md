# Slurm Tutorial

![Slurm](https://img.shields.io/badge/Slurm-workload%20manager-1f6feb)
![Level](https://img.shields.io/badge/level-beginner-2da44e)
![Topic](https://img.shields.io/badge/topic-HPC%20job%20scheduling-0f7b6c)

A beginner's guide to running jobs on an HPC cluster with **Slurm**, the
workload manager that decides which job runs on which machine and when.

This tutorial is for someone who already has an account on a cluster, can log
in over SSH, and has **never submitted a job before**. It starts with the
mental model — login node, compute nodes, scheduler, queue — then walks
through writing a job script, submitting it, watching it, and cleaning up
after it. The last section collects the administrator commands used to keep
the cluster itself running; ordinary users can ignore it.

Every command is shown with a sentence saying what it does, so you can read
the tutorial once and then use it as a reference.

---

## Contents

| | Section | |
| --- | --- | --- |
| | [Before you start](#before-you-start) | What you need |
| 1 | [How a cluster works](#1-how-a-cluster-works) | Login node, compute nodes, scheduler, vocabulary |
| 2 | [Your first batch job](#2-your-first-batch-job) | Writing a job script, `#SBATCH` directives, `sbatch` |
| 3 | [Interactive sessions](#3-interactive-sessions) | `srun --pty`, requesting CPUs, GPUs, memory and time |
| 4 | [Checking on your jobs](#4-checking-on-your-jobs) | `squeue`, `scontrol show job` |
| 5 | [Controlling your jobs](#5-controlling-your-jobs) | `scancel`, hold, release, requeue |
| 6 | [Command quick reference](#6-command-quick-reference) | One table of everything above |
| 7 | [Accounting and usage reports](#7-accounting-and-usage-reports) | `sacct`, `sreport`, `sacctmgr` |
| 8 | [Submitting from a mounted drive](#8-submitting-from-a-mounted-drive) | `sshfs` |
| 9 | [Node administration](#9-node-administration) | For cluster admins only |
| | [Acknowledgements](#acknowledgements) | Credits and funding |
| | [Author](#author) | Contact |

---

## Before you start

You need:

- **An account on a cluster that runs Slurm.** Everything below is typed on
  the cluster, not on your laptop.
- **SSH access to that cluster**, and the ability to log in from a terminal.
- **Basic shell familiarity**: moving between directories, editing a text
  file (`nano`, `vim`), and running a command.

Nothing has to be installed on your own machine beyond an SSH client. The
Slurm commands (`sbatch`, `srun`, `squeue`, `scancel`, `scontrol`, `sacct`)
are already there once you are logged in.

> [!NOTE]
> The exact partition names, GPU types and time limits shown in the examples
> are the ones used on the cluster this tutorial was written for. Your own
> cluster may use different names — check its documentation and substitute
> them.

---

## 1. How a cluster works

A cluster is not one computer. It is a room full of computers, and you only
ever log in to one small one.

- **Login node** — the machine you land on when you SSH in. It is shared by
  everybody. It is for editing files, copying data and *submitting* work.
- **Compute nodes** — the large machines (many CPU cores, lots of memory,
  sometimes GPUs) where the actual calculations run. You do not log in to
  them directly; the scheduler puts you there.
- **Scheduler** — the program (Slurm) that takes everyone's requests, lines
  them up, and starts each one on a compute node as soon as the resources it
  asked for are free.

> [!WARNING]
> Never run heavy work on the login node. A long simulation, a big
> compilation or a multi-gigabyte analysis started on the login node slows the
> machine down for every other user, and administrators will kill it. Hand the
> work to the scheduler instead — that is what the rest of this tutorial is
> about.

### The vocabulary

You will meet these words constantly, so here they are once, in plain terms.

| Term | What it means |
| --- | --- |
| **Node** | One physical computer in the cluster. |
| **Core** (CPU, processor) | One compute unit inside a node. A node has many cores; you ask for as many as your program can actually use. |
| **Task** | One running copy of your program. A simple job is one task; parallel jobs may be many tasks spread over cores. |
| **Partition** (queue) | A named group of nodes you can submit to, for example `shared`. Different partitions can have different hardware and different time limits. |
| **Walltime** | Real elapsed time, as measured by a clock on the wall — not CPU time. You request a maximum walltime; Slurm kills the job when it is exceeded. |
| **Allocation** | The set of resources (nodes, cores, memory, GPUs, time) Slurm has reserved for your job. |
| **Job ID** | The number Slurm gives your job when you submit it. Every later command — checking, cancelling, inspecting — uses this number. |
| **Job script** | A plain shell script with a few extra `#SBATCH` comment lines at the top describing the resources it needs. This is what you submit. |
| **Job array** | A single submission that launches many near-identical jobs, each with its own index. Useful when you have the same calculation to do on hundreds of inputs. |

> [!TIP]
> Ask for what you need and no more. A job requesting 1 core for 2 hours
> starts much sooner than one requesting a whole node for 2 days, because the
> scheduler can slot it into a smaller gap.

---

## 2. Your first batch job

A **batch job** is the normal way to use a cluster: you write a script, hand
it to Slurm, log out, and collect the results later. The script has two parts
— a block of `#SBATCH` directives telling Slurm what resources you need, then
ordinary shell commands doing the work.

Create a file called `myscript.sh` with an editor on the cluster and put this
in it. It generates 100,000 random numbers, writes them to a file and sorts
them — a stand-in for whatever real work you have.

```bash
#!/bin/bash
#SBATCH -p shared # partition (queue)
#SBATCH -c 1 # number of cores
#SBATCH --mem 100 # memory pool for all cores
#SBATCH -t 0-2:00 # time (D-HH:MM)
#SBATCH -o slurm.%N.%j.out # STDOUT
#SBATCH -e slurm.%N.%j.err # STDERR

for i in {1..100000}; do
echo $RANDOM >> SomeRandomNumbers.txt
done
sort SomeRandomNumbers.txt
```

### What each line does

| Line | Meaning |
| --- | --- |
| `#!/bin/bash` | The shebang. It must be the very first line, and it tells the system to run the script with bash. |
| `#SBATCH -p shared` | Submit to the `shared` partition (queue). |
| `#SBATCH -c 1` | Ask for 1 core. Use `-c 4`, `-c 8` and so on for more. |
| `#SBATCH --mem 100` | Memory pool for all cores, in megabytes unless a unit is given. |
| `#SBATCH -t 0-2:00` | Maximum walltime, in `D-HH:MM`. This job may run for up to 2 hours. |
| `#SBATCH -o slurm.%N.%j.out` | Where standard output goes. `%N` is replaced by the node name and `%j` by the job ID, so every job gets its own file. |
| `#SBATCH -e slurm.%N.%j.err` | Where error messages go, with the same substitutions. |
| everything below | Plain shell commands. They run on the compute node, in the directory you submitted from. |

> [!IMPORTANT]
> `#SBATCH` lines look like comments to bash, but Slurm reads them. They must
> appear **before the first real command** in the script — anything after that
> point is ignored. The spelling matters too: it is `#SBATCH`, uppercase, with
> no space between `#` and `SBATCH`.

### Submitting it

Now you can submit your job with the command:

```bash
sbatch myscript.sh
```

Slurm replies with a job ID and returns immediately — the job itself runs
later, when resources are free. Keep that number; you need it to check on or
cancel the job. Output appears in the `slurm.*.out` and `slurm.*.err` files
named by your `-o` and `-e` directives.

---

## 3. Interactive sessions

Sometimes you do not want a script — you want a shell on a compute node, so
you can test commands, compile code or debug interactively. That is what
`srun` with `--pty` gives you: Slurm allocates the resources and drops you
into a prompt on the allocated node.

If you specifically want to request an interactive job, you can use the `srun`
option with the appropriate syntax, such as:

```bash
srun -N1 -c2 --gres=gpu:RTX3080:1 --mem=10GB --time=2-12:30:15 --pty /bin/bash
```

This command will allocate resources for your job with 2 processors, 1
RTX3080 GPU, 10GB of memory, and 2 days 12 hours 30 min and 15 seconds of
time.

Explanation:

- `-N1`: Requests one node. Do not request more than one node at the moment.
- `-c2`: Requests 2 processors (CPU cores) for your job. Use `-c4`, `-c8` etc. for 4 and 8 CPUs.
- `--gres=gpu:RTX3080:1`: Requests 1 RTX3080 GPU for your job. We have three kinds of GPUs, RTX3080, A5000 and A5000ADA. To request two A5000, write `--gres=gpu:A5000:2`
- `--mem=10GB`: Specifies the memory requirement for your job to be 10GB.
- `--time=2-12:30:15`: Requests two days, 12 hours 30 min and 15 seconds (Format: `D-HH:MM:SS`; Default is 24h)
- `--pty /bin/bash`: Opens a bash shell on the allocated resources, allowing you to interact with the node.

Shorter forms, when you are happy with the defaults:

```bash
srun --pty /bin/bash  # gives you 1 processor for 24 hours!
srun --gres=gpu:1 --pty /bin/bash ## gives you 1 CPU and 1GPU for 24 hours!
srun -c12 --gres=gpu:1 --pty /bin/bash ## gives you 12 CPUs and 1 GPU for 24 hours!
```

> [!WARNING]
> An interactive session ends when you type `exit` or lose your SSH
> connection, and anything still running inside it dies with it. For long
> calculations, use a batch job (section 2) instead.

---

## 4. Checking on your jobs

Once a job is submitted you will want to know whether it is waiting, running
or finished. `squeue` shows what is in the queue right now; `scontrol` shows
everything Slurm knows about one particular job.

Replace `<username>` with your own login name and `<jobid>` with the number
`sbatch` gave you.

List all current jobs for a user:

```bash
squeue -u <username>
```

List all running jobs for a user:

```bash
squeue -u <username> -t RUNNING
```

List all pending jobs for a user — these are submitted but still waiting for
resources:

```bash
squeue -u <username> -t PENDING
```

List priority order of jobs for the current user (you) in a given partition:

```bash
showq-slurm -o -u -q <partition>
```

List detailed information for a job (useful for troubleshooting). This is the
first thing to run when a job behaves unexpectedly — it shows the resources
actually allocated, the node it landed on and the reason it is waiting:

```bash
scontrol show jobid -dd <jobid>
```

---

## 5. Controlling your jobs

A job can be stopped for good (`scancel`), or parked in the queue and started
again later (`scontrol hold` / `scontrol release`).

To cancel one job:

```bash
scancel <jobid>
```

To cancel all the jobs for a user:

```bash
scancel -u <username>
```

To cancel all the pending jobs for a user:

```bash
scancel -t PENDING -u <username>
```

To hold a particular job from being scheduled:

```bash
scontrol hold <jobid>
```

To requeue (cancel and rerun) a particular job:

```bash
scontrol requeue <jobid>
```

To release a particular job to be scheduled:

```bash
scontrol release <jobid>
```

The next two commands build a list of your pending jobs and pipe it straight
into the shell, so the hold or release is applied to every one of them.
`$USER` is your own username, and `tail -n +2` skips the table header.

To hold all the jobs from being scheduled:

```bash
squeue --user $USER -t PENDING --format "scontrol hold %i" | tail -n +2 | bash
```

To release all the held jobs to be scheduled:

```bash
squeue --user $USER -t PENDING --format "scontrol release %i" | tail -n +2 | bash
```

> [!WARNING]
> `scancel -u <username>` kills **every** job you have, running ones
> included, without asking. Check `squeue -u <username>` first.

### Placing a hold on a queued job

If you want to prevent a job from running but leave it in the queue, you can
place a hold on it using the `scontrol hold` command. The job will remain
pending until you release it with the `scontrol release` command. A hold can
be useful if you need to modify the input file for a job without losing your
place in the queue.

Examples:

```bash
scontrol show job=JOBID
scontrol hold JOBID
scontrol release JOBID
```

---

## 6. Command quick reference

Everything a day-to-day user needs, in one place.

| Task | Command |
| --- | --- |
| Submit a batch job | `sbatch myscript.sh` |
| Start an interactive shell on a compute node | `srun --pty /bin/bash` |
| List your jobs | `squeue -u <username>` |
| List only your running jobs | `squeue -u <username> -t RUNNING` |
| List only your pending jobs | `squeue -u <username> -t PENDING` |
| Inspect one job in detail | `scontrol show jobid -dd <jobid>` |
| Cancel one job | `scancel <jobid>` |
| Cancel all your jobs | `scancel -u <username>` |
| Hold a queued job | `scontrol hold <jobid>` |
| Release a held job | `scontrol release <jobid>` |
| Requeue a job | `scontrol requeue <jobid>` |
| Look at finished jobs | `sacct -S<date> -u <username>` |

---

## 7. Accounting and usage reports

Once a job has finished it leaves the queue, so `squeue` can no longer see it.
Finished jobs live in the accounting database instead, which `sacct` and
`sreport` query.

To print all the jobs by user starting from date 2022-12-31:

```bash
sacct -S2022-12-31 -u sushil -ojobid,start,end,alloccpu,cputime | column -t
```

A cluster-wide utilisation summary from a given date, in a form that is easy
to parse or paste into a spreadsheet:

```bash
sreport --parsable cluster Utilization Start=2022-04-1
```

### Slurm DB account admin

These require administrator rights. Show which accounts a user belongs to:

```bash
sacctmgr show association where user=username
```

Add a user to an account:

```bash
sacctmgr create user name=username account=nonglyco
```

---

## 8. Submitting from a mounted drive

Mount drive as below if you want to submit a job in an sshfs mounted drive:

```bash
sshfs user@ole.ms.du:/data/user/ /home/user/mount_gag -o uid=$(id -u),gid=$(id -g),allow_other
```

---

## 9. Node administration

> [!NOTE]
> This section is for people who administer the cluster. If you are a user
> submitting jobs, you do not need anything below, and these commands will not
> work without root access.

### Daemons

`slurmctld` is the controller daemon that runs on the head node; `slurmd` is
the daemon that runs on each compute node.

```bash
sudo systemctl  restart slurmctld
sudo systemctl status slurmctld

sudo systemctl  restart slurmd
sudo systemctl status slurmd
```

### Node status change

Take a node out of service and put it back:

```bash
sudo scontrol update nodename=fucose state=down reason=cg
sudo scontrol update nodename=fucose state=resume reason=cg
```

Make sure the following two files have read and write permission for user
slurm:

```bash
sudo chmod 666 /var/log/slurm/slurmctld.log
sudo chmod 666 /var/log/slurm/slurmd.log
```

### Munge authentication errors

Slurm uses munge to authenticate messages between nodes. A failure looks like
this in the log:

```
Feb 28 14:03:50 fucose.pharmacy.olemiss.edu munged[105964]: munged: Error: Socket is inaccessible: execute permissions for all required on: /run/munge
```

Fix the permissions and restart the service:

```bash
chmod a+x /run/munge
sudo systemctl start munge.service
sudo systemctl status munge.service
munge -n | unmunge
```

> [!NOTE]
> Change node status to resume afterwards (see
> [Node status change](#node-status-change)).

### Enable accounting

Slurm stores job accounting records in a MariaDB database, which `sacct` and
`sreport` later read.

```bash
yum install mariadb mariadb-server -y
systemctl enable mariadb.service
mysql_install_db
systemctl start mariadb
systemctl status mariadb
systemctl start mariadb

# if it doesn't work:

journalctl -xeu mariadb.service
cd /var/log/
less messages
cd mariadb/
less mariadb.log
cat /etc/passwd
cd /var/lib/
chown -R mysql.mysql mysql
systemctl start mariadb
systemctl status mariadb.service
mysql -u root -e "create user 'slurm'@'localhost' identified by 'Amber_2024'; grant all on slurm_acct_db.* TO 'slurm'@'localhost'; create database slurm_acct_db;"
systemctl stop slurmctld.service
cd /etc/slurm/
cp slurm.conf slurm.conf.orig
vi slurm.conf
vi slurmdbd.conf
id slurm
cat /etc/passwd
vi slurmdbd.conf
touch /var/log/slurmdbd.log
ls -la /var/log/slurm/slurmctld.log
systemctl restart munge
systemctl stop slurmctld.service
systemctl restart slurmdbd.service
systemctl start slurmctld.service
systemctl status slurmdbd.service
systemctl status slurmctld.service

clush -g compute -c slurm.conf --dest /etc/slurm/
clush -g compute -c slurmdbd.conf --dest /etc/slurm/
clush -g compute systemctl restart slurmd
```

> [!WARNING]
> Choose your own database password instead of the one shown above, and never
> commit a real password to a public repository.

### Editing slurm.conf and copying it to all compute nodes

`slurm.conf` must be identical on every node, so copy it out and restart the
node daemons after any change:

```bash
clush -g compute systemctl restart slurmd
```

### Steps needed after rebooting the machine (GAG)

```bash
sudo systemctl  start slurmctld
sudo scontrol update nodename=gag state=down reason=cg
sudo scontrol update nodename=gag state=resume reason=cg
```

---

## Acknowledgements

This workshop is supported by an Institutional Development Award (IDeA) from
the National Institute of General Medical Sciences of the US National
Institutes of Health under award number **P20GM130460**.

---

## Author

**Sushil Mishra, PhD**
Assistant Professor of Biomedical Engineering
Biomolecular Simulation Group, The University of Mississippi
University, MS 38677, USA

[Group website](https://glycodynamics.github.io) ·
[X / @glycodynamics](https://x.com/glycodynamics) ·
[GitHub / glycodynamics](https://github.com/glycodynamics)
