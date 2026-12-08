Here is the comparison of managed Postgres pricing and regional latency you requested.

### Cloud Database Pricing

| Provider | Plan Code | vCPU / RAM | Monthly Cost | Storage |
| :--- | :--- | :--- | ---: | ---: |
| Neon Postgres | 00101 | 2 vCPU / 8 GB | $69.00 | 50 GB |
| Supabase Pro | 00102 | 2 vCPU / 8 GB | $75.00 | 100 GB |
| PlanetScale | 00103 | 2 vCPU / 8 GB | $99.00 | 100 GB |

### Regional Read Latency

| Region | Shard Ratio | p50 (ms) | p99 (ms) | Uptime |
| :--- | :--- | ---: | ---: | ---: |
| us-east-1 | 3-4 | 12.4 | 41.8 | 99.98% |
| eu-central-1 | 10/12 | 15.1 | 48.2 | 99.95% |
