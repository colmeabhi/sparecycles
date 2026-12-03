# Slides recording script

The words for the recorded presentation, slide by slide. The demo video (`sparecycles-demo-final.mov`, 7 minutes) goes after slide 11. The slides take about 8 minutes, so the full video is about 15 minutes.

## How to record

1. Open the Google Slides deck ("SpareCycles presentation") and click **Slideshow**.
2. Press Cmd+Shift+5, choose **Record Entire Screen**, set **Microphone** to the built-in microphone, and click **Record**.
3. Record in 4 parts. Stop and save after each part, so a mistake costs only one part. All 3 people sit at the laptop, and each person reads their own lines.

| Part | Slides | Speakers | Length |
| --- | --- | --- | --- |
| A | 1 to 4 | Tejas, then all 3 on slide 4 | about 3:00 |
| B | 5 to 8 | Abhishek, then Tejas | about 3:00 |
| C | 9 to 11 | Kushagra, Abhishek, Kushagra | about 1:45 |
| D | 12 to 14 | Kushagra, Abhishek, Tejas | about 1:45 |

4. Rename the files `slides-A.mov` to `slides-D.mov`. The final order is: A, B, C, demo video, D.

Read the text out loud. The lines in *italics* say when to go to the next slide. Do not read them.

---

## Part A: slides 1 to 4

### Slide 1: Title (Tejas)

> Hi, we're Tejas, Kushagra, and Abhishek. Our project is SpareCycles. It's a volunteer computing platform that keeps giving correct results, even when machines crash or lie.

*Next slide.*

### Slide 2: The problem (Tejas)

> Most computers sit idle for a big part of the day. Projects like SETI at home and Folding at home use that idle time for science. A big job is cut into small pieces, and volunteers run them on their own machines.
>
> But volunteers aren't servers. A laptop gets closed, or a cloud machine is taken back, right in the middle of a piece. A volunteer can also send back a wrong answer, because of bad hardware or on purpose. And the coordinator that hands out the work is just one machine. If it crashes, everything stops.
>
> SpareCycles handles all three of these.

*Next slide.*

### Slide 3: Goals (Tejas)

> So our goals were simple. The result must be correct when volunteers leave, when some of them lie, and when the leader crashes. That's why we run three coordinators, so there's no single point of failure. And we wrote every distributed algorithm ourselves, with no library.
>
> Not every job fits this model. A good piece runs on its own and gives exactly the same bytes on every machine, so we can compare answers. Our two workloads, fractal images and a Monte Carlo estimate of pi, work like that. Jobs whose pieces need to talk to each other don't fit.

*Next slide.*

### Slide 4: Related work (Tejas, Kushagra, Abhishek)

**Tejas:**

> We built on five papers. BOINC runs most volunteer projects today. Volunteers pull work, every piece runs on several machines, and a result only counts when enough of them agree. We took all of that. But BOINC has one central server, and we removed that single point of failure.

**Kushagra:**

> SWIM gives us failure detection that stays cheap as the group grows. Every node pings one random node at a time, and the news travels on those pings.
>
> VECA looks at the same problem from the other side. It tries to predict which volunteers will stay online. We assume failures will happen, and we detect them and recover instead.

**Abhishek:**

> The Bully algorithm picks the highest live node as the leader. It's simple, but on its own it can end up with two leaders. So we added terms and a leader lease to prevent that.
>
> And VECTrust gives each volunteer a trust score. We learn that trust straight from the votes, because a result that loses a vote is clearly wrong.

*Stop the recording (end of part A).*

---

## Part B: slides 5 to 8

### Slide 5: Architecture (Abhishek)

> Here's how the system is built. There are three roles. A client sends in a job and gets the result. Three coordinators keep the task table, which tracks every piece, who's running it, and what came back. One coordinator is the leader, and the other two are backups with a copy of the table.
>
> Volunteers pull work from the leader. The leader never pushes, so a volunteer at home doesn't need any open port.
>
> All the nodes gossip together, and every coordinator exports metrics to Prometheus. If a client reaches a backup by mistake, the backup just says "not the leader", and the client tries the next one. So a failover is almost invisible.
>
> And it runs the same way as local processes, in Docker, or on AWS across three zones.

*Next slide.*

### Slide 6: Life of a job (Abhishek)

> Let's follow one job. The leader splits it into pieces, for example sixteen tiles of an image.
>
> Volunteers ask for work, and each piece goes to three different volunteers. Every copy has a lease, which is a deadline, and a signature from the leader.
>
> A volunteer checks the signature, runs the piece, and sends back the result. As soon as two results match, the leader accepts the piece. When all pieces are accepted, the leader puts the final image together.
>
> And one rule holds everywhere. Every change to the task table goes to a backup first. So if the leader crashes, nothing it confirmed is lost.

*Next slide.*

### Slide 7: Challenges and design choices (Abhishek)

> This slide maps each challenge to the mechanism that solves it.
>
> If a volunteer leaves, gossip finds it in seconds, and the lease is the safety net. A wrong result gets outvoted, because two of three copies must agree, and that volunteer loses trust. If the leader crashes, the backups hold a Bully election.
>
> The tricky part is that a timeout can't tell a crashed leader from a slow one. So a leader only acts while two of three coordinators confirm it. That way we never have two leaders at once.
>
> On top of that, resource discovery handles machines that are different, and tokens and signatures handle volunteers we don't trust.

*Next slide.*

### Slide 8: Leases, voting and resource discovery (Tejas)

> Three of my algorithms decide who runs a piece and which result counts.
>
> First, leases. Every copy has a deadline, three minutes by default. If it runs out, or gossip says the volunteer is dead, the copy goes to someone else.
>
> Second, voting. The leader compares the results, and when two of three agree, the piece is accepted. If no two agree, it sends the piece to two more volunteers. And even a copy that arrives late still gets checked, so a liar can't hide by always being last.
>
> Third, resource discovery. Every vote updates a volunteer's trust score. A faulty volunteer gets blocked after its second wrong answer. Volunteers with low trust don't get the deciding copy. And slow volunteers take the newest pieces, so they don't hold up the end of a job.

*Stop the recording (end of part B).*

---

## Part C: slides 9 to 11

### Slide 9: Gossip and security (Kushagra)

> A volunteer can disappear at any moment, without saying goodbye. With leases alone, the leader would only notice after three minutes.
>
> So everyone gossips, SWIM style. Every second, each node pings one random node. If there's no answer, it asks three others to try, so one lost message doesn't kill a healthy node. If they also get nothing, the node becomes suspect, and then dead. At that point, the leader frees its work right away.
>
> For security, every volunteer has its own token, so an unknown machine can't join. And the leader signs every task. If a volunteer gets a task with a bad signature, it refuses to run it.

*Next slide.*

### Slide 10: Election and replication (Abhishek)

> The leader sends a heartbeat every half second. If a backup hears nothing for two seconds, it starts an election with a new, higher term.
>
> To win, it needs two of the three coordinators. Before it does anything, it loads the newest copy of the task table, and it waits until the old leader's lease is over. So two leaders never act at the same time.
>
> Replication is simple. The leader only applies a change after one backup has it. So every confirmed change is on two of three machines.
>
> In our test, we killed the leader in the middle of a big job. A new leader took over two and a half seconds later, and the job finished.

*Next slide.*

### Slide 11: Live demo (Kushagra)

> Okay, enough slides. Let's see it working. We'll show a normal job, a crashing volunteer, a lying volunteer, a crashing leader, some load, and finally the same system on AWS.

*Stop the recording (end of part C). The demo video goes here.*

---

## Part D: slides 12 to 14

### Slide 12: Evaluation (Kushagra)

> So what does all this fault tolerance cost? These numbers are from one laptop, with every node as a separate process.
>
> First, gossip declared a killed volunteer dead in about three seconds. With leases alone, its work would wait three minutes.
>
> Second, scaling. With one copy per piece, throughput grows from 72 to 112 pieces per second as we go from one to four volunteers.
>
> Third, the price of safety. With three copies and voting, we get 76 pieces per second with four volunteers. That's 32 percent less. That's what it costs to outvote a lying volunteer.
>
> And with more users, throughput levels off at about 70 to 75 pieces per second after two clients, so extra jobs simply wait a bit longer.

*Next slide.*

### Slide 13: Next steps (Abhishek)

> If we kept going, here's what we'd do next. Trusted volunteers could run pieces with fewer copies, which would cut the cost of voting. We could cancel the third copy once two already agree. We'd add encryption on all connections. And we'd do longer runs on AWS, under load and with machines being taken away.

*Next slide.*

### Slide 14: Summary (Tejas)

> To sum up. SpareCycles gives correct results when volunteers leave, when they lie, and when the leader crashes. We wrote six distributed algorithms and the security layer ourselves, and all seventeen of our test cases pass, including one on AWS. And we measured the price: voting costs about a third of the throughput.
>
> Thank you!

*Stop the recording (end of part D).*
