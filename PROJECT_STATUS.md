# PROJECT_STATUS — engineering-rag-corpus

Reviewed: 2026-12-08.

## Current state and next work

Bounded AzerothCore Wiki pilot; source pin 7d540fc7e683c3bf34a2f465789f1b3df268b609. Chunking and abstention scripts, configuration, schemas, source registry and two focused test modules are present. External snapshots and generated embeddings are not stored in Git. Historical 64-question abstention evaluation identified weaknesses in identifier and table relation handling. Next: sealed holdout and v2 calibration; full ingestion remains gated. Not the generic RAG engine.

## Evidence and verification

Static repository tree and README review; historical validation claims are attributed to the README and were not reproduced. No runtime tests or implementation changes performed. See [README.md](README.md) for detailed architecture and limitations.
