# Demo recording script

The recorded demo for slide 11. It has 6 short clips. In each clip, one person pastes the commands into Terminal and reads the text out loud. The voice and the screen are recorded together.

| Clip | Part | Speaker |
| --- | --- | --- |
| 1 | One job | Kushagra |
| 2 | A volunteer crashes | Kushagra |
| 3 | A volunteer lies | Tejas |
| 4 | The leader crashes | Abhishek |
| 5 | More volunteers, more users | Tejas |
| 6 | The same system on AWS EC2 | Abhishek |

Join the clips in this order. The total is about 4 minutes.

## Before you start

1. Open Terminal in the repo folder (`cd` into it). Make the window large, but do not use full screen: in full screen, the image in clip 1 opens outside the recording. Press Cmd and + three times for a large font.
2. Run `make build` once.
3. Press Cmd+Shift+5. In **Options**, set **Save to** to Desktop, set **Microphone** to the built-in microphone, and turn off **Show Floating Thumbnail**.
4. Turn on Do Not Disturb.

## How to record one clip

1. Paste `clear` into Terminal.
2. Press Cmd+Shift+5, choose "Record Selected Portion" around the Terminal window, and click **Record**.
3. Read **Say first**.
4. Paste the commands and press Enter.
5. Read **Say while it runs**.
6. When the output stops (it prints `PASS`, or the image opens), read **Say at the end**.
7. Stop the recording in the menu bar. Rename the file on the Desktop, for example `clip-3-tejas.mov`.

If something fails, record the clip again.

---

## Kushagra

### Clip 1: One job

**Say first:**

> Hi, I'm Kushagra. I worked on the base system, and on gossip and failure detection.
>
> So, a quick note before we start. SpareCycles runs on a single laptop, in Docker, or spread across machines on AWS. Every node is its own program, and the nodes only talk over the network.
>
> For this demo, we're running everything on my laptop, because it makes the failures really easy to see. And at the end, we'll show you the same thing running on AWS.
>
> Okay, let's start with a normal job.

**Paste:**

```bash
./bin/coordinator > /dev/null 2>&1 &
sleep 1
SC_VOLUNTEER_NAME=volunteer-1 ./bin/volunteer > /dev/null 2>&1 &
SC_VOLUNTEER_NAME=volunteer-2 ./bin/volunteer > /dev/null 2>&1 &
sleep 3
./bin/client -out result.png
open result.png
```

**Say while it runs:**

> So here I'm starting one coordinator and two volunteers. The coordinator becomes the leader.
>
> Now a client sends in a job. In this case, it's a fractal image. The leader cuts it into sixteen pieces, and both volunteers work on every piece. The leader only keeps a piece when the two answers match.

**Say at the end** (the image opens):

> And that's it. About one second, and here's our image.

**After the recording:** close the image, and stop the 3 processes:

```bash
kill %1 %2 %3
```

### Clip 2: A volunteer crashes

**Say first:**

> Alright, now let's break something. What happens if a volunteer just dies?

**Paste:**

```bash
make fail-volunteer
```

**Say while it runs:**

> This script starts a coordinator, two volunteers, and a big job. Then, while the job is running, it kills volunteer A. No warning, no goodbye.
>
> The nodes keep checking on each other with gossip. So when volunteer A stops answering, the others first mark it as suspect, and then as dead.

**Say at the end** (`PASS`):

> And there it is. Volunteer A was marked dead in about three seconds. Its work went straight to volunteer B, and the job still finished. Without gossip, that work would just sit there for three minutes.

---

## Tejas

### Clip 3: A volunteer lies

**Say first:**

> Hi, I'm Tejas. I worked on leases, majority voting, resource discovery, and our second workload, Monte Carlo.
>
> So, Kushagra showed a volunteer that crashes. But what if a volunteer doesn't crash, and just lies?

**Paste:**

```bash
make fail-faulty
```

**Say while it runs:**

> First, three honest volunteers make a reference image. Then a fourth volunteer joins, and this one sends wrong answers on purpose.
>
> Here's the trick. Every piece goes to three volunteers, and at least two have to agree.

**Say at the end** (`PASS`):

> So the liar loses every vote, two against one. After its second wrong answer, its trust drops to zero point two five, and the leader blocks it completely. And the final image matches the honest one exactly, byte for byte.

### Clip 5: More volunteers, more users

**Say first:**

> Okay, so far it's been one job at a time. Let's see what happens with real load.

**Paste:**

```bash
scripts/load.sh 4 8 4 full
```

**Say while it runs:**

> Here we have four users sending eight jobs at the same time, to four volunteers. Every piece still gets three copies, so that's over five hundred pieces, and every single one gets voted on.
>
> The scheduler also looks at trust and speed. So the copy that decides a vote goes to a volunteer with a good track record.

**Say at the end** (`PASS`):

> So we're getting about seventy pieces per second, and each job takes around three seconds. Right after the demo, in the evaluation, we'll show how this changes as we add more volunteers and more users.

**After the recording:** remove the demo row from the results file:

```bash
git restore results/load.csv
```

---

## Abhishek

### Clip 4: The leader crashes

**Say first:**

> Hi, I'm Abhishek. I worked on leader election, replication, and our AWS setup.
>
> Now for the hardest case. What if the leader itself crashes?

**Paste:**

```bash
make fail-leader
```

**Say while it runs:**

> So now we have three coordinators and three volunteers, and node three is the leader. In the middle of a big job, we kill node three.
>
> Node two notices the leader has gone quiet, so it starts an election.

**Say at the end** (`PASS`):

> And node two takes over, about two and a half seconds after the crash. It already had a copy of every confirmed change, so nothing was lost. The volunteers just connect to the new leader, and the job finishes.

### Clip 6: The same system on AWS EC2

**Before the recording** (not recorded):

1. Start from a fresh cluster, so node 3 is the leader and every IP is current. Then put the `sc_coordinators` line from the output into `.env`. Details are in [deploy/terraform/README.md](../../deploy/terraform/README.md).

   ```bash
   make deploy-down
   ```

   ```bash
   make deploy-up
   ```

2. Open 3 Terminal windows with a large font, and put them side by side:
   - **Window 1, node 2 log:** run the node 2 command from the `ssh_commands` output. Then, just before you record, run `journalctl -u sparecycles -f -n 0`. It shows only new lines.
   - **Window 2, client:** the repo folder on the laptop.
   - **Window 3, stop:** the repo folder. Copy only the `aws ec2 stop-instances ...` part of the `kill_leader_command` output. Do not press Enter yet.
3. Do not show the AWS console or the browser. They show the account ID and the account name.
4. Press Cmd+Shift+5, choose "Record Selected Portion", and draw it around the 3 windows only. Make it about 3 wide by 2 high, like the other clips.

**Say first:**

> So everything so far was on one laptop. Now let's look at the same system in the cloud. It's the exact same code, just with different settings.
>
> With one Terraform command, we created three coordinators in three different AWS zones, three volunteers, and Prometheus for monitoring.

**Paste** (window 2):

```bash
make run-client
```

**Say while it runs:**

> I'm sending a job from my laptop to the cluster on AWS, and the volunteers in three zones work on it. That took about two seconds.

**Paste** (window 2): a bigger job, with 256 pieces.

```bash
go run ./cmd/client -params '{"width":4096,"height":4096,"max_iter":5000}' -out big.png
```

**Say while it runs:**

> Now a bigger job. And while it's running, let's stop the leader, node three. This time it's a real machine.

**Paste** (window 3), about 5 seconds after the big job starts: the `aws ec2 stop-instances ...` command. Press Enter.

**Say while it runs** (watch window 1):

> Node two notices that the leader is gone, and it starts an election.

**Say at the end** (`became leader` in window 1, and the big job is done in window 2):

> And node two takes over in about two and a half seconds, this time over a real network. The client finds the new leader by itself, and the job finishes, just like on the laptop.

**After the recording:** remove the whole cluster.

```bash
make deploy-down
```
