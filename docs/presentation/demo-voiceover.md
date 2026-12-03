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
| 5 | Click **Record**. Say the first line of the clip. |
| 6 | Click in the Terminal window and press Enter. Do not type until it prints "Demo finished". |
| 7 | Stop the recording. Check that the `.mov` file is on the Desktop, and rename it, for example `clip-3-tejas.mov`. |

Numbers change a little from run to run. Read the numbers in brackets from the screen, not from this page.

---

## Kushagra

### Clip 1: One job

| Cue | Say |
| --- | --- |
| Before you press Enter | "I am Kushagra. I built the base system, the gossip membership and the failure detection." |
| Banner "Part 1" | "Everything runs on one laptop, and every node is a separate process. First, one normal job." |
| Lines "became leader", "volunteer registered" | "A coordinator starts and becomes the leader. Two volunteers register with it." |
| The command `./bin/client` is typed | "A client submits a fractal job. The leader cuts it into 16 units. Each unit goes to both volunteers, and the leader keeps it when the two results agree." |
| The fractal image opens | "The job finishes in about [two] seconds, and the leader joins the results into this image." |

### Clip 2: A volunteer crashes

| Cue | Say |
| --- | --- |
| Banner "Part 2" | "Now we break things. First, a volunteer crashes. The script starts a coordinator, two volunteers and a job of 256 units. Then it kills volunteer A with kill minus nine, so it cannot say goodbye." |
| `make fail-volunteer` starts | "Volunteer A stops answering the gossip pings. The others mark it suspect, and then dead." |
| Lines "member dead" and "PASS" | "It was declared dead in about [three] seconds. The leader released its unit at once, volunteer B took it, and the job finished. Without gossip, that unit would wait three minutes for its lease to end." |

---

## Tejas

### Clip 3: A volunteer lies

| Cue | Say |
| --- | --- |
| Before you press Enter | "I am Tejas. I built the leases, the majority voting, the resource discovery and the Monte Carlo workload." |
| Banner "Part 3" | "Next, a volunteer that lies. Three honest volunteers compute a reference image. Then a fourth volunteer joins and sends wrong results on purpose." |
| `make fail-faulty` starts | "Every unit runs on three volunteers, and two must agree." |
| Lines "wrong result" and "volunteer blocked" | "The faulty volunteer loses every vote two to one. After its second wrong result, its trust falls to [0.25], and the leader blocks it. The final image is the same, byte for byte, as the honest reference." |

### Clip 5: More volunteers, more users

| Cue | Say |
| --- | --- |
| Before you press Enter | "Now, load." |
| Banner "Part 5" | "Four users submit eight jobs at the same time to four volunteers, with three copies of every unit." |
| Lines "job 1/8 done" | "That is 512 units, and every one is voted on. The scheduler uses trust and speed: the last copy of a unit goes to a volunteer with a good history." |
| Lines "throughput" and "PASS" | "The cluster accepted about [74] units per second, and a job took about [three] seconds. The next slide shows how this changes with more volunteers and more users." |

---

## Abhishek

### Clip 4: The leader crashes

| Cue | Say |
| --- | --- |
| Before you press Enter | "I am Abhishek. I built the leader election, the task-table replication and the AWS deployment." |
| Banner "Part 4" | "Now the hardest case: the leader crashes. There are three coordinators and three volunteers, and node 3 is the leader. In the middle of a 256-unit job, we kill node 3 with kill minus nine." |
| `make fail-leader` starts | "Node 2 stops getting heartbeats from the leader." |
| Lines "election started" and "became leader" | "Node 2 starts an election in term [2]. It loads the newest copy of the task table, and it becomes the leader about [two and a half] seconds after the crash. Every confirmed change was already on a backup, so no accepted work is lost. The volunteers register again, and the job finishes." |

### Clip 6: The same system on AWS EC2

Before the recording, run `make deploy-up` and put the `sc_coordinators` output in the laptop `.env` ([deploy/terraform/README.md](../../deploy/terraform/README.md)). Open one terminal with an SSH session to node 2 (`journalctl -u sparecycles -f`) and one terminal for the client. Run `make deploy-down` after the recording.

| Cue | Say |
| --- | --- |
| Start | "The same code also runs on AWS. One Terraform command creates three coordinators in three availability zones, three volunteers and Prometheus." |
| `make run-client` runs | "This laptop submits a job to the cluster in the cloud. The volunteers in three zones compute it, and the job finishes in about [two] seconds." |
| The `kill_leader_command` output runs | "Now we stop the leader, node 3, during a large job." |
| Line "became leader" on node 2 | "Node 2 takes over in about [two and a half] seconds, over a real network, and the job finishes. Then one command removes the whole cluster." |
