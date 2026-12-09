# Diagnosis quickstart

```bash
mvn -B test
docker compose config
```

For the smoke path run `./scripts/run-lab.sh smoke`. Expected traces distinguish database, downstream, pool and transformation time; committed evidence is in [`results/diagnosis-comparison.md`](../results/diagnosis-comparison.md). This lab does not claim production latency.
