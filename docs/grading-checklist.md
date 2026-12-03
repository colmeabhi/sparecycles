# Grading checklist

This checklist lists each requirement in [project-instructions.md](project-instructions.md). The instructions give no point values, so treat each item as required.

Mark an item `[x]` only when the evidence exists in the repo or in the submission.

## 1. Code

- [x] At least 3 algorithms from the course list. The plan has 6: leader election (5), gossip (3), resource allocation (8), resource discovery (10), agreement (11), replication and consistency (12). *(All 6 are on `main`: SWIM gossip, Bully election, leases (resource allocation), trust-based resource discovery, majority voting (agreement), and primary-backup replication.)*
- [x] Each algorithm is written by the team, not taken from a library. *(`go.mod` has no library for election, gossip, consensus or replication; each algorithm is a package in `internal/` with its own tests.)*
- [x] The code handles fault tolerance, performance, scalability, availability, consistency and concurrency. *(Report section VI-B; test cases TC-01 to TC-17; `go test -race` in CI.)*
- [x] The system runs on AWS EC2 with 3 coordinators and many volunteers. *(TC-17, 2026-11-28: 3 coordinators in 3 zones and 3 spot volunteers; laptops can join as more volunteers. Records in `results/aws-2026-11-28/`.)*
- [x] At least 5 test cases, with recorded results. *(`docs/test-results.md`: all 17 cases have results.)*

## 2. Evidence that the code must produce

The report and the presentation need this evidence. Build it together with the features, not at the end.

- [x] **Metrics** in Prometheus: jobs per minute, unit latency, lease expiries, reassignments, wrong results caught, election time. *(All are in. Election time is `sc_election_failover_seconds`; see `docs/observability.md`. Report Fig. `fig:prometheus` shows throughput, live members and memory during a volunteer and a leader crash in Docker, TC-12 part 2.)*
- [x] **Baseline mode** for comparison, for example 1 coordinator and no voting. The report must compare the system "ideally" to another system. *(`scripts/load.sh ... baseline`)*
- [x] **Load scripts** that increase the number of volunteers and the number of clients. The report needs throughput and latency as load grows. *(`scripts/load.sh`, `scripts/load-sweep.sh`, `results/load.csv`)*
- [x] **Failure scripts** for 3 failure scenarios: kill a volunteer, run a malicious volunteer, kill the leader. *(`fail-volunteer.sh`, `fail-faulty.sh` and `fail-leader.sh` all pass.)*
- [x] **Clear logs or a dashboard** for screenshots of 1 success scenario and the 3 failure scenarios. *(`docs/observability.md`: Prometheus queries and log lines)*

## 3. Final report (IEEE double column, 10 to 15 pages without images)

The report is in `docs/report/` (about 13 pages of text and 22 pages with figures). All three read it on 2026-11-28, and it is final. Submit the PDF from `make report` on 12-04.

- [x] 1. Cover page: names, student IDs and email addresses. *(all 3 in `docs/report/main.tex`)*
- [x] 2. Project goals and motivation.
- [x] 3. Distributed systems challenges addressed.
- [x] 4. Detailed literature review. *(BOINC, SWIM, VECA, Bully, VECTrust)*
- [x] 5.1 Design goals for each challenge: heterogeneity, openness, security, failure handling, concurrency, quality of service, scalability and transparency.
- [x] 5.2 Key components and algorithms.
- [x] 5.3 Architecture with at least 3 design UML diagrams: use case, deployment or component, communication, sequence, activity or state. *(D1 to D6)*
- [x] 6.1 Why the approach is good: intuitive description, correctness and complexity of each algorithm.
- [x] 6.2 How the project handles fault tolerance, performance, scalability, consistency, concurrency and security.
- [x] 7.1 Architectural style.
- [x] 7.2 At least 3 implementation UML diagrams: class, object, interaction. *(I1 class, I2 component, I3 object)*
- [x] 7.3 Software components and how they interact (gRPC).
- [x] 8.1 1 success scenario, with screenshots.
- [x] 8.2 3 failure scenarios, with screenshots and the system response.
- [x] 9.1 Overall result and reflection on design decisions.
- [x] 9.2 Metrics, ideally compared to another system. *(baseline without redundancy)*
- [x] 9.3 Simulated workloads with measured throughput and latency. *(2026-11-25 sweep on the final code; TC-07, TC-08, TC-11)*
- [x] 9 Growth rate of the major algorithms.
- [x] 10.1 At least 5 test cases, explained. *(16 cases, Table III)*
- [x] 10.2 Test results and discussion.
- [x] 11. Conclusions, lessons learned and possible improvements.

## 4. Recorded presentation (about 15 minutes)

Recorded on 2026-12-03: 14 slides and a 6-part demo, 15:25 in total.

- [x] Introduce the project and the problem.
- [x] Related work.
- [x] Key design choices and how they relate to the distributed systems challenges.
- [x] Components, architecture and features.
- [x] Live demo: crash a node, scale concurrent access, show performance as users increase.
- [x] Evaluation with metrics.
- [x] Next steps.
- [x] Summary of key points.

## 5. Submission (one per team)

- [ ] Final report.
- [ ] Recorded presentation and demo. *([Video](https://drive.google.com/file/d/11c4PJ2PbBqQZQnilCT1i6sOowYSRTOFy/view) ready; submit it.)*
- [ ] Presentation slides. *([PDF](https://drive.google.com/file/d/1gHDzHUUA_u6-ie1dKjsuc2ORElQHosfX/view) ready; submit it.)*
- [ ] Code.
- [x] Submission README: setup and compile steps, step-by-step run instructions, and the division of work for each student. *(`docs/submission.md`, final on 2026-12-03)*

## 6. Literature knowledge

Each student must explain their own papers in detail: each step of the algorithm, what fails if a step is removed, good and bad scenarios, and the main idea of the analysis.

- [ ] Kushagra: SWIM [2], VECA [6].
- [ ] Tejas: BOINC [1], [5].
- [ ] Abhishek: Bully [3], VECTrust [4].
