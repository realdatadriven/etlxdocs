---
weight: 809
date: "2026-07-08T10:00:00+00:00"
draft: false
title: "Remote Distributed Execution"
icon: "cloud_sync"
description: "Distribute ETLX pipelines across remote machines over SSH for scalable, concurrent processing."
publishdate: "2026-07-08T10:00:00+00:00"
tags: ["Remote Execution", "SSH", "Distributed ETL", "Cloud"]
categories: ["Features"]
---

## Remote Distributed Execution

### Scale Your Pipelines Beyond a Single Machine

As datasets grow, a single laptop or server eventually becomes the bottleneck.

Many ETL workflows contain a few computationally expensive steps while the remainder of the pipeline performs relatively lightweight operations.

Instead of moving the entire workflow to a larger server, ETLX allows you to execute only the expensive parts remotely.

A pipeline can transparently distribute work across multiple machines using secure SSH connections, wait for all remote jobs to complete, download the generated artifacts, and continue executing locally.

---

### How It Works

A **REMOTE_EXEC** section defines one or more remote workers.

Each worker can:

* Connect over SSH
* Upload the current pipeline
* Upload required files
* Execute selected ETLX sections
* Run arbitrary shell commands
* Download the generated output
* Return execution status and logs

The host pipeline waits until every configured worker finishes successfully before continuing.

```txt {linenos=table}
                Host Machine
                      │
                      │
         Upload Pipeline + Files
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
    Remote Worker A         Remote Worker B
      EXTRACTX                 EXTRACTY
         │                        │
         ▼                        ▼
        TRFX                     TRFY
          │                       │
          └───────────┬───────────┘
                      │
            Download Results
                      │
                      ▼
           Continue Remaining ETLX
             Pipeline Locally
```

The remote execution layer becomes part of the pipeline itself, allowing distributed processing without introducing external orchestration tools.

---

### Example

Consider a pipeline containing two expensive transformations:

* **EXTRACTX → TRFX**
* **EXTRACTY → TRFY**

Instead of executing both on your laptop, ETLX sends each branch to a different machine.

```text {linenos=table}
Laptop
├── Upload pipeline
├── Execute EXTRACTX + TRFX on Server A
├── Execute EXTRACTY + TRFY on Server B
├── Wait for completion
├── Download results
└── Continue remaining ETL locally
```

Because both branches execute simultaneously, the total execution time can be dramatically reduced.

---

### Remote Worker Definition

Each worker specifies:

* SSH connection information
* Working directory
* Files to upload
* Files to download
* ETLX sections to execute
* Optional shell commands

Example:

````markdown {linenos=table}
<!-- markdownlint-disable MD022 -->
<!-- markdownlint-disable MD031 -->

# REMOTE_EXEC
```yaml
name: RemoteExec
runs_as: REMOTE_EXEC
```

## 127.0.0.1
```yaml
name: local.test
host: 127.0.0.1
port: 22
user: ubuntu
key: $HOME/.ssh/id...
host_key: ~/.ssh/known_hosts
working_dir: $HOME/etlx
run:
  - EXTRACTX
  - TRFX
upload_files: 
  - {source: .env, dest: .env }
download_files: 
  - {source: ETL.db , dest: ./database/ETL.db  }
commands:
  - curl https://realdatadriven.github.io/etlxdocs/install.sh | sh 
  - etlx --config pipeline.md --only EXTRACTX,TRFX
```

## 127.0.0.2
```yaml
name: local.test2
host: 127.0.0.2
port: 22
user: ubuntu
key: $HOME/.ssh/id...
host_key: ~/.ssh/known_hosts
working_dir: $HOME/etlx
run:
  - EXTRACTY
  - TRFY
upload_files: 
  - {source: .env, dest: .env }
download_files: 
  - {source: ETL.db , dest: ./database/ETL.db  }
commands:
  - curl https://realdatadriven.github.io/etlxdocs/install.sh | sh 
  - etlx --config pipeline.md --only EXTRACTY,TRFY
```

```env .env
CONN=ETL.db
ETLX_DEBUG_QUERY=true
ETLX_DEBUG_LOG_LEVEL=ERROR
```

# RUNETL
```yaml
name: ETL
runs_as: ETL
```

## EXTRACTX
```yaml
name: EXTRACTX
load_conn: "duckdb:"
load_before_sql: "INSTALL SQLITE;ATTACH 'ETL.db' AS DB (TYPE SQLITE);"
load_sql: 'CREATE OR REPLACE TABLE DB."<table>" AS SELECT version() AS "VERSION";'
load_after_sql: "DETACH DB;"
```

## EXTRACTY
```yaml
name: EXTRACTY
load_conn: "duckdb:"
load_before_sql: "INSTALL SQLITE;ATTACH 'ETL.db' AS DB (TYPE SQLITE);"
load_sql: 'CREATE OR REPLACE TABLE DB."<table>" AS SELECT version() AS "VERSION";'
load_after_sql: "DETACH DB;"
```

## TRFX
```yaml
name: TRFX
load_conn: "duckdb:"
load_before_sql: "INSTALL SQLITE;ATTACH 'ETL.db' AS DB (TYPE SQLITE);"
load_sql: "CREATE OR REPLACE TABLE DB.<table> AS SELECT version() || '<table>' AS VERSION FROM DB.EXTRACTX;"
load_after_sql: "DETACH DB;"
```

## TRFY
```yaml
name: TRFY
load_conn: "duckdb:"
load_before_sql: "INSTALL SQLITE;ATTACH 'ETL.db' AS DB (TYPE SQLITE);"
load_sql: "CREATE OR REPLACE TABLE DB.<table> AS SELECT version() || '<table>' AS VERSION FROM DB.EXTRACTY;"
load_after_sql: "DETACH DB;"
```

# RUN_ETL_LOCAL
```yaml
name: RUN_ETL_LOCAL
runs_as: ETL
```

## LOCAL
```yaml
name: LOCAL
table: LOCAL_COMPIL
extract_conn: "duckdb:"
extract_before_sql:
  - INSTALL SQLITE
  - ATTACH 'database/ETL_REMOTE_RESULTS.db' AS DB (TYPE SQLITE)
  - ATTACH 'database/ETL1.db' AS DB1 (TYPE SQLITE)
  - ATTACH 'database/ETL2.db' AS DB2 (TYPE SQLITE)
extract_sql: CREATE OR REPLACE TABLE DB."<table>" AS SELECT * FROM DB1.TRFX UNION SELECT * FROM DB2.TRFY
extract_after_sql: 
  - DETACH DB
  - DETACH DB1
  - DETACH DB2
```
````

Each remote worker is completely independent and can execute a different subset of the pipeline.

---

### Parallel Execution

Because workers execute concurrently, ETLX automatically performs synchronization.

```mermaid
flowchart TD
    HOST[Host]

    WA[Worker A]
    WB[Worker B]

    PA[Processing]
    PB[Processing]

    WAIT[Wait Until Finished]
    CONTINUE[Continue Pipeline]

    HOST --> WA
    HOST --> WB

    WA --> PA
    WB --> PB

    PA --> WAIT
    PB --> WAIT

    WAIT --> CONTINUE
```

If one worker fails, ETLX reports the error and prevents downstream sections from executing with incomplete data.

---

### Why This Is Useful

Distributed execution is especially valuable for workloads involving:

* Large joins
* Aggregations
* Machine learning preparation
* Massive file transformations
* DuckDB analytical queries
* Data warehouse exports
* Lakehouse processing

Instead of buying a permanently larger workstation, you can temporarily use more powerful machines only when needed.

---

### Cloud-Native Workflows

One particularly useful scenario is working with cloud storage.

Suppose your data already resides in:

* Amazon S3
* Azure Blob Storage
* Google Cloud Storage
* MinIO
* Data Lake
* Lakehouse

Rather than downloading terabytes of data to your laptop, ETLX can execute the heavy transformations on a cloud VM located close to the storage.

Only the processed results need to be transferred back.
<!--
```text {linenos=table}
Laptop
    │
    ▼
Cloud VM
    │
    ├── Read Lakehouse
    ├── Heavy SQL
    ├── Transform
    └── Produce Results
    │
    ▼
Download Processed Output
```
-->
```mermaid
flowchart TD
    LAPTOP[Laptop]
    VM[Cloud VM]

    READ[Read Lakehouse]
    SQL[Heavy SQL]
    TRANSFORM[Transform]
    RESULTS[Produce Results]
    DOWNLOAD[Download Processed Output]

    LAPTOP --> VM
    VM --> READ
    READ --> SQL
    SQL --> TRANSFORM
    TRANSFORM --> RESULTS
    RESULTS --> DOWNLOAD
    DOWNLOAD --> LAPTOP
```

This minimizes both execution time and network traffic.

---

### Hybrid Processing

Remote execution does not replace local execution.

Instead, it enables hybrid pipelines where each step runs where it makes the most sense.

For example:

```txt {linenos=table}
Local
│
├── Validation
├── Parameter Generation
│
├── Remote Worker A
│     Heavy Aggregation
│
├── Remote Worker B
│     Data Cleansing
│
├── Download Results
│
├── Merge Outputs
├── Reporting
└── Notifications
```

The host machine remains responsible for orchestrating the entire workflow.

---

### Security

All communication uses standard SSH authentication.

ETLX supports:

* SSH private keys
* Host key verification
* Secure file upload
* Secure file download
* Configurable working directories

No additional agents or services need to be installed on the remote machines.

---

### IaC-Backed Remote Workers

ETLX can provision a remote worker from Infrastructure as Code using OpenTofu. Install OpenTofu (`tofu`) on the machine running ETLX, then define the worker and a named Terraform code block in the same item. The `host_from_iac_conf` value must match the Terraform code block name.

````markdown
## SERVER1 (IaC-backed)
```yaml
name: SERVER1
host_from_iac_conf: terraform_config
destroy_at_the_end: false
key: $HOME/.ssh/id
host_key: ~/.ssh/known_hosts
working_dir: $HOME/etlx
run:
  - EXTRACTX
commands:
  - etlx --config pipeline.md --only EXTRACTX
```

```terraform terraform_config
# Define the provider and resources here.
output "public_ip" {
  value = aws_instance.server.public_ip
}
output "ssh_user" {
  value = "ubuntu"
}
```
````

ETLX writes the Terraform code to `tf/SERVER1/main.tf`, then runs `tofu init`, `tofu plan`, and `tofu apply`. It connects to the provisioned machine using the `public_ip` and `ssh_user` outputs. The SSH port defaults to `22`.

Set `destroy_at_the_end: true` to destroy the provisioned resources after the remote work completes. Otherwise, ETLX retains the Terraform state and resources for later runs.

---

### The Goal

Remote Distributed Execution allows ETLX to scale from a single laptop to a fleet of cloud servers without changing how pipelines are written.

The workflow remains a single, human-readable ETLX document—the only difference is **where** each section executes.

As data grows, ETLX lets you move computation closer to the data, execute work in parallel, and bring back only the results.
