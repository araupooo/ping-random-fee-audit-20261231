# Index
| Case | Claim | Log |
|---|---|---|
| ping_role | ping | logs/run.log:2 |
| random_bytes | random | logs/run.log:3 |
| fee_drops | fee | logs/run.log:4 |
| queue_size | queue | logs/run.log:5 |
| open_fee | open fee | logs/run.log:6 |
| median_fee | median | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_ping_fee.py; sha256sum -c MANIFEST.sha256
