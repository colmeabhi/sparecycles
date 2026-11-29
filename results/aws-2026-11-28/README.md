# AWS run, 2026-11-28

Records of the first real run on AWS EC2 (issue #15), made with `make deploy-up` from `main` at `d96a0d5`. Test case TC-17 in [docs/test-results.md](../../docs/test-results.md) explains the steps and the results.

**Cluster:** `us-east-1`, 3 coordinators (`t3.small`, one per zone), 3 spot volunteers (`t3.small`), Prometheus (`t3.micro`). Created with 39 Terraform resources and removed with `make deploy-down` after about 40 minutes (cost: about $0.10). Times in the logs are UTC.

| File | Content |
| --- | --- |
| `fractal-1024.png` | First job: default fractal, 16 units, 2.2 s |
| `montecarlo-pi.json` | Monte Carlo job: 8 units, estimate 3.1419955 |
| `fractal-4096-failover.png` | 4096×4096 fractal, 256 units; the leader (node 3) was stopped 8 s after the submit |
| `failover-client.log` | Client output of that job |
| `failover-coordinator-logs.txt` | Election, catch-up and lease lines of coordinators 2 and 1 during the failover |
| `node3-rejoin.txt` | Node 3 after its restart: snapshot restored, leader again in term 3 |
| `fractal-after-rejoin.png` | Job after node 3 took back the lead, 2.2 s |
| `prometheus-targets.txt` | Prometheus scrape targets at the end: all 3 coordinators `up` |
| `metrics/summary.txt` | Highest value of every `sc_` metric over the hour, per coordinator, from Prometheus |
| `metrics/coordinator-N.txt` | The full `/metrics` page of each coordinator at the end of the run |

The public IPs in these files belonged to the deleted instances. No tokens or keys are in them.
