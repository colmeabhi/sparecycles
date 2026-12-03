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

1. Open Terminal in the repo folder. Make the window large, and press Cmd and + three times for a large font.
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

> Hi, I am Kushagra. I built the base system, the gossip membership and the failure detection. SpareCycles runs the same way on one machine, in Docker containers, or across machines on AWS EC2. Every coordinator and every volunteer is its own process, and they talk only over the network with gRPC. For the first five clips, we run all the nodes on this laptop, so you can see every failure clearly. At the end, we show the same system in the cloud. First, a normal job.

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

> We start one coordinator and two volunteers. The coordinator becomes the leader, and the volunteers register with it. Then a client submits a fractal image job. The leader cuts it into sixteen units and sends each unit to both volunteers. The leader keeps a result only when the two copies agree.

**Say at the end** (the image opens):

> The job finished in about one second, and the leader joined the pieces into this image.

**After the recording:** close the image, and stop the 3 processes:

```bash
kill %1 %2 %3
```

### Clip 2: A volunteer crashes

**Say first:**

> Now we break things. First, a volunteer crashes.

**Paste:**

```bash
make fail-volunteer
```

**Say while it runs:**

> The script starts a coordinator, two volunteers and a big job of two hundred fifty-six units. Then it kills volunteer A with kill minus nine, so the volunteer has no chance to say goodbye. Volunteer A stops answering the gossip pings. The other nodes first mark it as suspect, and then as dead.

**Say at the end** (`PASS`):

> It was declared dead in about three seconds. The leader released its unit at once, volunteer B took it over, and the job finished. Without gossip, that unit would wait three minutes for its lease to run out.

---

## Tejas

### Clip 3: A volunteer lies

**Say first:**

> Hi, I am Tejas. I built the leases, the majority voting, the resource discovery and the Monte Carlo workload. Next, a volunteer that lies.

**Paste:**

```bash
make fail-faulty
```

**Say while it runs:**

> First, three honest volunteers compute a reference image. Then a fourth volunteer joins, and it sends wrong results on purpose. Every unit runs on three volunteers, and at least two of them must agree.

**Say at the end** (`PASS`):

> The faulty volunteer lost every vote, two to one. After its second wrong result, its trust fell to zero point two five, and the leader blocked it. The final image is exactly the same, byte for byte, as the honest reference.

### Clip 5: More volunteers, more users

**Say first:**

> Now, let us look at load.

**Paste:**

```bash
scripts/load.sh 4 8 4 full
```

**Say while it runs:**

> Four users submit eight jobs at the same time to four volunteers. Every unit has three copies. That is five hundred twelve units, and the cluster votes on every one of them. The scheduler uses trust and speed, so the deciding copy of a unit goes to a volunteer with a good history.

**Say at the end** (`PASS`):

> The cluster accepted about seventy units per second, and one job took about three seconds. The next slide shows how this changes with more volunteers and more users.

**After the recording:** remove the demo row from the results file:

```bash
git restore results/load.csv
```

---

## Abhishek

### Clip 4: The leader crashes

**Say first:**

> Hi, I am Abhishek. I built the leader election, the task-table replication and the AWS deployment. Now the hardest case: the leader crashes.

**Paste:**

```bash
make fail-leader
```

**Say while it runs:**

> We have three coordinators and three volunteers, and node three is the leader. In the middle of a job with two hundred fifty-six units, we kill node three with kill minus nine. Node two stops getting heartbeats from the leader, and it starts an election with a new term number.

**Say at the end** (`PASS`):

> Node two loaded the newest copy of the task table, and it became the leader about two and a half seconds after the crash. Every confirmed change was already on a backup, so no accepted work was lost. The volunteers registered with the new leader, and the job finished.

### Clip 6: The same system on AWS EC2

**Before the recording** (not recorded): create the cluster, and put the `sc_coordinators` line from the output into `.env`. Details are in [deploy/terraform/README.md](../../deploy/terraform/README.md).

```bash
make deploy-up
```

Open a second Terminal window, and run the node 2 command from the `ssh_commands` output. In that window, run `journalctl -u sparecycles -f` to show the node 2 log. Put the two windows side by side, and record both.

**Say first:**

> Now the same system in the cloud. This is the same code as in the first five clips, with no changes, only different settings. One Terraform command created three coordinators in three AWS availability zones, three volunteers and Prometheus.

**Paste** (in the first window):

```bash
make run-client
```

**Say while it runs:**

> This laptop submits a job to the cluster on AWS. Volunteers in three zones compute it.

**Paste** (in the first window): the `kill_leader_command` from the `make deploy-up` output. It stops node 3. Then paste `make run-client` again.

**Say while it runs:**

> Now we stop the leader, node three.

**Say at the end** (`became leader` in the node 2 window, and the job is done):

> Node two took over in about two and a half seconds, this time over a real network, and the job finished.

**After the recording:** remove the whole cluster.

```bash
make deploy-down
```
