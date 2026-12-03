# Demo voiceover

The voice text for the recorded demo (slide 11), ordered by person. Each demo part is one clip. The speaker talks while the clip is recorded, so the voice and the video are recorded together.

## Clip order

Put the clips in this order in the video editor. The order follows the flow of the demo: a normal job, then failures, then load, then the cloud.

| Clip | Part | Speaker | Length (timed run, 2026-12-02) |
| --- | --- | --- | --- |
| 1 | One job | Kushagra | about 0:27 |
| 2 | A volunteer crashes | Kushagra | about 0:43 |
| 3 | A volunteer lies | Tejas | about 0:37 |
| 4 | The leader crashes | Abhishek | about 0:49 |
| 5 | More volunteers, more users | Tejas | about 0:39 |
| 6 | The same system on AWS EC2 | Abhishek | about 0:45 |

Total: about 4 minutes.

## How to record one clip

A runner types each command and runs it for real on one laptop, with fixed pauses for the voice. It runs one part per clip.

| Step | Action |
| --- | --- |
| 1 | Close other apps and turn on Do Not Disturb. |
| 2 | Press Cmd+Shift+5. In **Options**, set **Save to** to Desktop, set **Microphone** to the built-in microphone, and turn off **Show Floating Thumbnail**. |
| 3 | Open the runner for the part. Make the Terminal window large, and press Cmd and + three times for a large font. |
| 4 | Choose "Record Selected Portion" around the Terminal window. For clip 1, include the middle of the screen: the fractal image opens there for 7 seconds. |
| 5 | Click **Record**. Read the first lines of the clip. |
| 6 | Click in the Terminal window and press Enter. Do not type until it prints "Demo finished". |
| 7 | Stop the recording. Check that the `.mov` file is on the Desktop, and rename it, for example `clip-3-tejas.mov`. |

## How to read the script

- Read the normal text out loud. The lines in *italics* are cues: they say what to wait for on the screen. Do not read them.
- Speak calmly. If the screen is not at the cue yet, stop and wait. If the screen is ahead of you, finish your sentence and go on.
- The numbers are rounded ("about three seconds"), so they fit every run.

---

## Kushagra

### Clip 1: One job

*Before you press Enter:*

Hi, I am Kushagra. I built the base system, the gossip membership and the failure detection.

*Press Enter. Wait for the blue banner "Part 1".*

Everything in this demo runs on one laptop, and every node is a separate process. First, a normal job.

*Wait for the lines "became leader" and "volunteer registered".*

A coordinator starts and becomes the leader. Two volunteers register with it.

*Wait until the client command is typed.*

Now a client submits a fractal image job. The leader cuts it into sixteen units and sends each unit to both volunteers. The leader keeps a result only when the two copies agree.

*Wait for the fractal image.*

The job finishes in about two seconds, and the leader joins the pieces into this image.

### Clip 2: A volunteer crashes

*Press Enter. Wait for the blue banner "Part 2".*

Now we break things. First, a volunteer crashes. The script starts a coordinator, two volunteers and a big job of two hundred fifty-six units. Then it kills volunteer A with kill minus nine, so the volunteer has no chance to say goodbye.

*Wait until "make fail-volunteer" starts.*

Volunteer A stops answering the gossip pings. The other nodes first mark it as suspect, and then as dead.

*Wait for the lines "member dead" and "PASS".*

It was declared dead in about three seconds. The leader released its unit at once, volunteer B took it over, and the job finished. Without gossip, that unit would wait three minutes for its lease to run out.

---

## Tejas

### Clip 3: A volunteer lies

*Before you press Enter:*

Hi, I am Tejas. I built the leases, the majority voting, the resource discovery and the Monte Carlo workload.

*Press Enter. Wait for the blue banner "Part 3".*

Next, a volunteer that lies. First, three honest volunteers compute a reference image. Then a fourth volunteer joins, and it sends wrong results on purpose.

*Wait until "make fail-faulty" starts.*

Every unit runs on three volunteers, and at least two of them must agree.

*Wait for the lines "wrong result" and "volunteer blocked".*

The faulty volunteer loses every vote, two to one. After its second wrong result, its trust falls to zero point two five, and the leader blocks it. The final image is exactly the same, byte for byte, as the honest reference.

### Clip 5: More volunteers, more users

*Before you press Enter:*

Now, let us look at load.

*Press Enter. Wait for the blue banner "Part 5".*

Four users submit eight jobs at the same time to four volunteers. Every unit has three copies.

*Wait for the line "job 1/8 done".*

That is five hundred twelve units, and the cluster votes on every one of them. The scheduler uses trust and speed, so the deciding copy of a unit goes to a volunteer with a good history.

*Wait for the lines "throughput" and "PASS".*

The cluster accepted about seventy units per second, and one job took about three seconds. The next slide shows how this changes with more volunteers and more users.

---

## Abhishek

### Clip 4: The leader crashes

*Before you press Enter:*

Hi, I am Abhishek. I built the leader election, the task-table replication and the AWS deployment.

*Press Enter. Wait for the blue banner "Part 4".*

Now the hardest case: the leader crashes. We have three coordinators and three volunteers, and node three is the leader. In the middle of a job with two hundred fifty-six units, we kill node three with kill minus nine.

*Wait until "make fail-leader" starts.*

Node two stops getting heartbeats from the leader.

*Wait for the lines "election started" and "became leader".*

Node two starts an election with a new term number. It loads the newest copy of the task table, and it becomes the leader about two and a half seconds after the crash. Every confirmed change was already on a backup, so no accepted work is lost. The volunteers register with the new leader, and the job finishes.

### Clip 6: The same system on AWS EC2

*Before the recording: run `make deploy-up` and put the `sc_coordinators` output in the laptop `.env` (see [deploy/terraform/README.md](../../deploy/terraform/README.md)). Open one terminal with an SSH session to node 2 (`journalctl -u sparecycles -f`) and one terminal for the client. After the recording, run `make deploy-down`.*

*Start the recording.*

The same code also runs in the cloud. One Terraform command creates three coordinators in three AWS availability zones, three volunteers and Prometheus.

*Run `make run-client`.*

This laptop submits a job to the cluster on AWS. Volunteers in three zones compute it, and the job finishes in about two seconds.

*Start a large job, then run the `kill_leader_command` output.*

Now we stop the leader, node three, during a large job.

*Wait for "became leader" in the node 2 window.*

Node two takes over in about two and a half seconds, this time over a real network, and the job finishes. When we are done, one command removes the whole cluster.
