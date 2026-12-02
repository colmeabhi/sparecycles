# Demo voiceover

The voiceover for the recorded demo (slide 11). The demo video and the voice are recorded separately and joined in the video editor.

- **Video:** 3 minutes 15 seconds in the timed run of 2026-12-02 (parts: 0:27, 0:43, 0:37, 0:49, 0:39). A runner types each command and runs it for real on one laptop, with fixed pauses for the voice.
- **Voice:** about 3 minutes 15 seconds at a calm pace (about 150 words per minute). Each part has a cue: start that sentence when the cue appears on the screen.
- Numbers change a little from run to run. The text uses wording that fits the timed run: the volunteer was declared dead after 3.0 s, the faulty volunteer was blocked at trust 0.25, node 2 became leader in term 3, and all 8 load jobs finished. Read the throughput from your video.

Times are from the timed run on 2026-12-02. Check the sentences against your own video, because the numbers can change a little. "+0:05" means 5 seconds after the part's blue banner appears.

## Before you start

| Step | Action |
| --- | --- |
| 1 | Close other apps and turn on Do Not Disturb. |
| 2 | The runner opens in a Terminal window. Make the window large, and press Cmd and + three or four times for a large font. |
| 3 | Start the screen recording: Cmd+Shift+5, then "Record Selected Portion" around the Terminal window. A Quick Look window with the fractal image opens in part 1 for 7 seconds, so include the middle of the screen. |
| 4 | Click in the Terminal window, and press Enter. The demo runs by itself. Do not type until it prints "Demo finished". |
| 5 | Stop the recording. |

## Part 1: One job (about 0:27)

| Cue | Say |
| --- | --- |
| Banner "Part 1" | "Here is the live demo. Everything runs on one laptop, and every node is a separate process. First, one normal job." |
| Lines "became leader", "volunteer registered" | "A coordinator starts and becomes the leader. Two volunteers register with it." |
| The command `./bin/client` is typed | "A client submits a fractal job. The leader cuts it into 16 units. Each unit goes to both volunteers, and the leader keeps it when the two results agree." |
| The fractal image opens | "The job finishes in about two seconds, and the leader joins the results into this image. Now we break things." |

## Part 2: A volunteer crashes (about 0:43)

| Cue | Say |
| --- | --- |
| Banner "Part 2" | "First, a volunteer crashes. The script starts a coordinator, two volunteers and a job of 256 units. Then it kills volunteer A with kill minus nine, so it cannot say goodbye." |
| `make fail-volunteer` starts | "Volunteer A stops answering the gossip pings. The others mark it suspect, and then dead." |
| Lines "member dead" and "PASS" | "It was declared dead in about three seconds. The leader released its unit at once, volunteer B took it, and the job finished. Without gossip, that unit would wait three minutes for its lease to end." |

## Part 3: A volunteer lies (about 0:37)

| Cue | Say |
| --- | --- |
| Banner "Part 3" | "Next, a volunteer that lies. Three honest volunteers compute a reference image. Then a fourth volunteer joins and sends wrong results on purpose." |
| `make fail-faulty` starts | "Every unit runs on three volunteers, and two must agree." |
| Lines "wrong result" and "volunteer blocked" | "The faulty volunteer loses every vote two to one. After its second wrong result, its trust falls to 0.25, and the leader blocks it. The final image is the same, byte for byte, as the honest reference." |

## Part 4: The leader crashes (about 0:49)

| Cue | Say |
| --- | --- |
| Banner "Part 4" | "Now the hardest case: the leader crashes. There are three coordinators and three volunteers, and node 3 is the leader. In the middle of a 256-unit job, we kill node 3 with kill minus nine." |
| `make fail-leader` starts | "Node 2 stops getting heartbeats from the leader." |
| Lines "election started term=3" and "became leader" | "Node 2 starts an election in term 3. It loads the newest copy of the task table, and it becomes the leader about two and a half seconds after the crash. Every confirmed change was already on a backup, so no accepted work is lost. The volunteers register again, and the job finishes." |

## Part 5: More volunteers, more users (about 0:39)

| Cue | Say |
| --- | --- |
| Banner "Part 5" | "Last, load. Four users submit eight jobs at the same time to four volunteers, with three copies of every unit." |
| Lines "job 1/8 done" | "That is 512 units, and every one is voted on." |
| Lines "throughput" and "PASS" | "The cluster accepted about 70 to 75 units per second, and a job took about three seconds. The next slide shows how this changes with more volunteers and more users." |

## Join the video and the voice

1. Record the voice in one take while you watch the video, or record each part separately.
2. In the editor (iMovie, or the clip editor of your choice), put the voice on the video. Move each part's voice so that it starts at its banner.
3. If a sentence is too long, trim it, or freeze the last video frame of that part for a second.
4. Export at 1080p, and put the clip after slide 11 in the presentation recording.
