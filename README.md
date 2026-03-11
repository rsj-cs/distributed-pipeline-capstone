# Distributed Data Processing Pipeline

A distributed pipeline system designed to process large-scale datasets across multiple nodes with fault tolerance, load balancing, and real-time monitoring.

## Overview

This project implements a multi-stage distributed data processing pipeline capable of ingesting, transforming, and storing high-volume data streams. The system was designed to demonstrate core distributed systems principles including horizontal scalability, fault tolerance, and concurrent processing.

## Architecture
```
┌─────────────┐    ┌──────────────┐    ┌──────────────┐    ┌─────────────┐
│  Data        │───▶│  Processing  │───▶│  Aggregation │───▶│  Storage    │
│  Ingestion   │    │  Workers (N) │    │  Layer       │    │  Layer      │
└─────────────┘    └──────────────┘    └──────────────┘    └─────────────┘
       │                  │                   │                    │
       ▼                  ▼                   ▼                    ▼
  Raw data           Parallel             Merged              Persisted
  collection         transforms           results             output
```

## Pipeline Stages

**Stage 1 — Data Ingestion**
- Collects raw records from multiple input sources
- Performs initial schema validation and deduplication
- Queues records for downstream processing workers

**Stage 2 — Parallel Processing Workers**
- Multiple worker threads process records concurrently
- Each worker applies transformation rules independently
- Dynamic work assignment balances load across workers

**Stage 3 — Aggregation Layer**
- Merges results from all parallel workers
- Resolves conflicts using last-write-wins strategy
- Maintains consistency across distributed outputs

**Stage 4 — Storage Layer**
- Persists cleaned and transformed records
- Provides fault-tolerant write-ahead logging
- Supports both batch and streaming output modes

## Key Features

- **Horizontal Scalability** — Worker count scales with dataset size
- **Fault Tolerance** — Failed workers are detected and tasks are reassigned
- **Concurrent Processing** — Multi-threaded execution reduces end-to-end latency
- **Data Validation** — Schema enforcement at ingestion prevents corrupt records from propagating

## Performance Results

| Metric | Sequential | Parallel (5 workers) |
|---|---|---|
| Records Processed | 10,000 | 10,000 |
| Processing Time | ~48 seconds | ~9 seconds |
| Throughput | ~208 records/sec | ~1,111 records/sec |
| Speedup | 1x | ~5.3x |

## Technologies Used

- Python 3.x
- `threading` module for concurrent worker management
- `queue.Queue` for thread-safe task distribution
- Custom validation engine for schema enforcement

## Concepts Demonstrated

- Producer-consumer pattern for pipeline coordination
- Thread pool management and synchronization
- Throughput vs. latency tradeoffs in distributed workloads
- Data integrity enforcement across pipeline stages

## Related Projects

- [Multithreaded Pipeline Benchmark](https://github.com/rsj-cs/multithreaded-pipeline-benchmark) — Performance benchmarking of concurrent vs sequential processing
- [Data Validation Pipeline](https://github.com/rsj-cs/data-validation-pipeline) — Rule-based data quality enforcement system
