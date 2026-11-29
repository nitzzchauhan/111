# Week 8 Graded Assignment 7 — Kafka + Spark Structured Streaming on GCP

## 1. Problem Statement & Architecture

Build a real-time streaming pipeline on Google Cloud Platform using **Apache Kafka** and **Spark Structured Streaming**, with each component running on a **separate GCP resource** in `asia-south1` (`asia-south1-a`) on the `default` VPC (`default-allow-internal` allowing `10.128.0.0/9` TCP/UDP/ICMP `0-65535`):

| Component | GCP Resource | Spec & IP | Role |
|---|---|---|---|
| **Kafka Broker** | Compute Engine VM `kafka-broker-vm` | `e2-medium`, `debian-12`, 30 GB disk, Internal IP `10.160.0.6` | Apache Kafka 3.7.1 in KRaft mode (`systemd` service `kafka.service`), topic `week8-events` (2 partitions) |
| **Producers** | Compute Engine VM `kafka-producer-vm` | `e2-small`, `debian-12`, 20 GB disk, Internal IP `10.160.0.7` | Runs 2 concurrent `producer.py` processes (`producer-1` rows `0–999`, `producer-2` rows `1000–1999`), 10 records / 10s, stops after 1,000 records each |
| **Consumer** | Dataproc Cluster `week8-spark-cluster-pub` (`week8-spark-cluster-pub-m`) | `--single-node`, `e2-standard-4`, 50 GB disk, `2.2-debian12`, Spark `3.5.3`, `--public-ip-address`, Internal IP `10.160.0.5` | Spark Structured Streaming (`consumer.py`): 5s micro-batch trigger, 10s sliding window counts grouped by `producer_id`, HDFS checkpoints |
| **Input Data** | GCS Bucket `project-97a8c7d5-b469-40bc-80c-w7-input` | Regional (`ASIA-SOUTH1`) | `week8_streaming/input_events.csv` (2,000 rows, 145.03 KiB) |

---

## 2. Repository & GCS Structure

### Local Files (`/home/nitinkeshavchauhan/w8_assignment/`)
- `generate_data.py` — Generates 2,000 synthetic e-commerce event rows (`row_id,event_id,user_id,action,amount,category,created_at`).
- `input_events.csv` — Generated 2,000-row CSV uploaded to GCS.
- `setup_kafka_broker.sh` — Installs Java 17 + Apache Kafka 3.7.1 (KRaft), configures `advertised.listeners=PLAINTEXT://10.160.0.6:9092`, creates `kafka.service` and topic `week8-events`.
- `setup_kafka_producer.sh` — Sets up `~/producer-venv` with `kafka-python-ng` and `google-cloud-storage`.
- `producer.py` — Streams 10-record JSON batches every 10 seconds with `producer_id` as message key and `acks="all"`, stopping at 1,000 records.
- `consumer.py` — Reads from Kafka every 5 seconds, parses JSON with `EVENT_SCHEMA`, applies 15s watermark and 10s sliding window every 5s, and prints counts to console using cluster HDFS checkpoints.
- `launch_producers_tmux.sh` — Helper script to launch both producers in separate `tmux` sessions.

### GCS Paths Used for Week 8
```text
gs://project-97a8c7d5-b469-40bc-80c-w7-input/
└── week8_streaming/
    └── input_events.csv              (145.03 KiB — 2,000-row CSV read by producer-1 & producer-2)

gs://dataproc-staging-asia-south1-88792490605-rpgdbqlx/
└── google-cloud-dataproc-metainfo/<cluster-uuid>/jobs/<job-id>/
    ├── staging/consumer.py           (uploaded PySpark script)
    └── driveroutput.000000000        (saved Spark console output)
```
*(Streaming checkpoints are stored on cluster HDFS at `hdfs://week8-spark-cluster-pub-m/tmp/week8-checkpoints/<id>`, not in GCS, so 5-second micro-batches stay fast.)*

---

## 3. Tabs & Windows to Open Before Recording

| Tab / Window | What to Open / URL | What to Explain / Run There |
|---|---|---|
| **Browser Tab 1 — GCS** | https://console.cloud.google.com/storage/browser/project-97a8c7d5-b469-40bc-80c-w7-input/week8_streaming?project=project-97a8c7d5-b469-40bc-80c | Show `input_events.csv` (2,000 rows, 145.0 KiB) inside `week8_streaming/` and explain HDFS vs GCS checkpoints. |
| **Browser Tab 2 — Compute Engine** | https://console.cloud.google.com/compute/instances?project=project-97a8c7d5-b469-40bc-80c | Show the 3 active VMs (`kafka-broker-vm`, `kafka-producer-vm`, `week8-spark-cluster-pub-m`) in `asia-south1-a`, machine types, and internal IPs. |
| **Browser Tab 3 — Dataproc** | https://console.cloud.google.com/dataproc/clusters?project=project-97a8c7d5-b469-40bc-80c | Show `week8-spark-cluster-pub` (`asia-south1`, `2.2-debian12`, Spark `3.5.3`, single-node `e2-standard-4` with public IP). |
| **Browser Tab 4 — VPC Firewall** | https://console.cloud.google.com/networking/firewalls/list?project=project-97a8c7d5-b469-40bc-80c | Show `default-allow-internal` (`10.128.0.0/9`) enabling TCP traffic on port `9092` between VMs and Dataproc. |
| **Editor Tab 5 — Code** | Cloud Shell Editor on `/home/nitinkeshavchauhan/w8_assignment/` | Walk through `README.md`, `generate_data.py`, `setup_kafka_broker.sh`, `setup_kafka_producer.sh`, `producer.py`, and `consumer.py`. |
| **Terminal 1 — Kafka Broker** | `gcloud compute ssh kafka-broker-vm --zone=asia-south1-a --project=project-97a8c7d5-b469-40bc-80c` | Show `sudo systemctl status kafka --no-pager`, `kafka-topics.sh --describe`, and run `kafka-console-consumer.sh`. |
| **Terminal 2 — Producer 1** | `gcloud compute ssh kafka-producer-vm --zone=asia-south1-a --project=project-97a8c7d5-b469-40bc-80c` | Run `producer.py` with `--producer-id producer-1 --start-row 0`. |
| **Terminal 3 — Producer 2** | `gcloud compute ssh kafka-producer-vm --zone=asia-south1-a --project=project-97a8c7d5-b469-40bc-80c` | Run `producer.py` with `--producer-id producer-2 --start-row 1000`. |
| **Terminal 4 — Spark Consumer** | Cloud Shell tab submitting to `week8-spark-cluster-pub` | Run `gcloud dataproc jobs submit pyspark /home/nitinkeshavchauhan/w8_assignment/consumer.py ...` and show live 5s triggers & 10s window counts. |

---

## 4. Commands for Live Demo

### Optional Pre-Demo Reset (Clear any background tmux sessions)
```bash
gcloud compute ssh kafka-producer-vm --zone=asia-south1-a --project=project-97a8c7d5-b469-40bc-80c --command="tmux kill-server 2>/dev/null || true"
```

### Terminal 1 — Kafka Broker Verification & Console Consumer (`kafka-broker-vm`)
```bash
sudo systemctl status kafka --no-pager -l
/opt/kafka/bin/kafka-topics.sh --describe --topic week8-events --bootstrap-server 10.160.0.6:9092
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server 10.160.0.6:9092 --topic week8-events --property print.key=true
```

### Terminal 4 — Spark Structured Streaming Consumer (Start first, wait for `Batch: 0`)
```bash
gcloud dataproc jobs submit pyspark /home/nitinkeshavchauhan/w8_assignment/consumer.py \
  --project=project-97a8c7d5-b469-40bc-80c \
  --cluster=week8-spark-cluster-pub \
  --region=asia-south1 \
  --properties=spark.jars.packages=org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.3 \
  -- \
  --bootstrap-servers 10.160.0.6:9092 \
  --topic week8-events \
  --starting-offsets latest \
  --trigger-seconds 5 \
  --window-seconds 10 \
  --timeout-seconds 0
```

### Terminal 2 & Terminal 3 — Both Producers Simultaneously (`kafka-producer-vm`, once `Batch: 0` prints)
```bash
# Terminal 2
~/producer-venv/bin/python -u ~/producer.py \
  --bootstrap-servers 10.160.0.6:9092 \
  --topic week8-events \
  --bucket project-97a8c7d5-b469-40bc-80c-w7-input \
  --blob week8_streaming/input_events.csv \
  --producer-id producer-1 \
  --start-row 0 \
  --max-records 1000 \
  --batch-size 10 \
  --interval 10
```

```bash
# Terminal 3
~/producer-venv/bin/python -u ~/producer.py \
  --bootstrap-servers 10.160.0.6:9092 \
  --topic week8-events \
  --bucket project-97a8c7d5-b469-40bc-80c-w7-input \
  --blob week8_streaming/input_events.csv \
  --producer-id producer-2 \
  --start-row 1000 \
  --max-records 1000 \
  --batch-size 10 \
  --interval 10
```

---

## 5. Complete 6–7 Minute Screencast Script

### 1. Explaining the Problem Statement `[0:00 – 0:40]`
*(Show Editor Tab 5 `README.md` or Browser Tab 2)*

> "Hello everyone. This is my Week 8 Graded Assignment 7 submission. The problem statement is to build a real-time streaming pipeline on Google Cloud Platform using Apache Kafka and Spark Structured Streaming, with every component running on a separate GCP resource.
>
> Specifically, we must: create an input dataset of at least 1,000 rows in a GCS bucket; run a Kafka broker on a dedicated VM; run two concurrent producers on a Producer VM emitting batches of 10 records every 10 seconds and stopping after 1,000 records each; and run a Spark Structured Streaming consumer on Dataproc that reads every 5 seconds and prints 10-second window counts to the console, clearly showing both producers are ingested."

### 2. Explaining Your Approach to Reach the Objective `[0:40 – 1:15]`
*(Stay on Editor Tab 5 `README.md`)*

> "To achieve this in `asia-south1`—matching my existing `project-97a8c7d5-b469-40bc-80c-w7-input` bucket—I deployed all three resources on the `default` VPC so they communicate securely over private internal IPs:
>
> - First, `kafka-broker-vm` runs Apache Kafka 3.7.1 in KRaft mode (no ZooKeeper needed) with a 2-partition topic called `week8-events`.
> - Second, `kafka-producer-vm` downloads our 2,000-row CSV from GCS and runs two parallel producer processes (`producer-1` and `producer-2`), tagging every JSON payload with its `producer_id` and message key.
> - Third, Dataproc cluster `week8-spark-cluster-pub` runs Spark 3.5.3 Structured Streaming, triggering every 5 seconds and computing 10-second sliding window counts grouped by `producer_id`."

### 3. Explaining & Demonstrating Cloud Compute Setup `[1:15 – 2:00]`
*(Switch through Browser Tab 2 Compute Engine → Browser Tab 3 Dataproc → Browser Tab 4 VPC Firewall)*

> "Here in Compute Engine, you can see three active VMs in `asia-south1-a` across separate roles:
>
> - `kafka-broker-vm`, an `e2-medium` instance with internal IP `10.160.0.6`.
> - `kafka-producer-vm`, an `e2-small` instance with internal IP `10.160.0.7` and `cloud-platform` scope for GCS access.
> - And `week8-spark-cluster-pub-m`, the `e2-standard-4` master node for our Dataproc cluster with internal IP `10.160.0.5`.
>
> Switching to Dataproc, here is `week8-spark-cluster-pub` running image `2.2-debian12` with Spark `3.5.3` and `--public-ip-address` enabled so Spark can resolve the `spark-sql-kafka` package from Maven Central.
>
> And in VPC Firewall Rules, `default-allow-internal` allows TCP traffic across `10.128.0.0/9`, letting the Producer VM and Dataproc cluster connect to `10.160.0.6:9092`."

### 4. Explaining Input Files / Data `[2:00 – 2:35]`
*(Switch to Browser Tab 1 GCS, then preview `generate_data.py` and `input_events.csv`)*

> "In Cloud Storage under `gs://project-97a8c7d5-b469-40bc-80c-w7-input/week8_streaming/`, here is `input_events.csv`, 145.0 KiB. I generated it using `generate_data.py` with 2,000 synthetic e-commerce events—well above the 1,000-row minimum. Each row contains seven fields: `row_id`, `event_id`, `user_id`, `action` (`view`, `click`, `add_to_cart`, `purchase`, `checkout`), `amount`, `category`, and `created_at`. Using 2,000 rows lets `producer-1` read rows 0–999 and `producer-2` read rows 1,000–1,999, publishing 1,000 distinct records each."

### 5. Sequence of Actions Performed `[2:35 – 3:15]`
*(Show `setup_kafka_broker.sh` and `setup_kafka_producer.sh`, then switch to Terminal 1)*

> "The sequence of actions I followed was:
>
> 1. Generated `input_events.csv` and uploaded it to GCS via `gcloud storage cp`.
> 2. Created `kafka-broker-vm`, `kafka-producer-vm`, and the Dataproc cluster `week8-spark-cluster-pub` in `asia-south1-a`.
> 3. Copied `setup_kafka_broker.sh` via `gcloud compute scp`, SSH'd into `kafka-broker-vm`, installed Java 17 and Kafka 3.7.1, configured KRaft `server.properties` with internal IP `10.160.0.6`, enabled `kafka.service`, and created topic `week8-events` with 2 partitions.
> 4. SSH'd into `kafka-producer-vm`, ran `setup_kafka_producer.sh` to install `kafka-python-ng` and `google-cloud-storage` in `~/producer-venv`, and verified connectivity using `kafka-console-consumer.sh`."

### 6. Exhaustive Explanation of Scripts & Code `[3:15 – 4:30]`
*(Open `producer.py` then `consumer.py` in Editor Tab 5)*

> "Let's walk through `producer.py`.
>
> - `load_rows_from_gcs` (lines 25–39) connects via `google.cloud.storage.Client()`, downloads `input_events.csv`, parses it with `csv.DictReader`, and extracts `max_records` (1,000) starting at `--start-row`.
> - `main` (lines 42–119) parses `--bootstrap-servers`, `--topic`, `--bucket`, `--blob`, `--producer-id`, `--start-row`, `--max-records`, `--batch-size`, and `--interval`.
> - It creates a `KafkaProducer` with `acks='all'`, uses `producer_id` as the UTF-8 message key, serializes the 9-field payload as JSON, sends 10 records per batch, calls `producer.flush()`, logs progress, sleeps 10 seconds (`time.sleep(args.interval)`), and stops cleanly at 1,000 records.
>
> Next, in `consumer.py`:
>
> - `EVENT_SCHEMA` (lines 12–24) defines the 9-column `StructType` schema for JSON parsing.
> - `main` (lines 27–96) builds a `SparkSession` with `spark.sql.shuffle.partitions=2`, sets log level `WARN`, and reads from Kafka via `spark.readStream.format('kafka')`.
> - It extracts Kafka's `timestamp` as `kafka_ts`, parses `value` using `from_json`, applies `.withWatermark('kafka_ts', '15 seconds')`, and aggregates with a 10-second sliding window updated every 5 seconds (`window(col('kafka_ts'), '10 seconds', '5 seconds')`) grouped by `producer_id`.
> - Finally, lines 44–45 resolve Dataproc's HDFS `fs.defaultFS` for `checkpointLocation` and write to the console sink in `update` mode with `trigger(processingTime='5 seconds')`."

### 7. Key Configuration Challenges & Design Choices `[4:30 – 5:15]`
*(Highlight lines 37–45 and 72–89 in `consumer.py`)*

> "There are four Dataproc 2.2 + Spark Structured Streaming pitfalls that we explicitly designed around:
>
> 1. **Dataproc Outbound Internet for Maven**: Dataproc 2.2 clusters without an external IP or Cloud NAT cannot download `spark-sql-kafka` from Maven Central. Creating `week8-spark-cluster-pub` with `--public-ip-address` resolves this.
> 2. **Local `/tmp` Checkpoint Failure on YARN**: Omitting `checkpointLocation` defaults to `file:/tmp/temporary-...`, failing on YARN executors with `IOException: mkdir failed`. We set an explicit checkpoint path.
> 3. **HDFS Authority URI Error**: Hardcoding `hdfs:///tmp/...` raises `IllegalArgumentException: Uri without authority`. Reading `fs.defaultFS` dynamically (lines 44–45) resolves `hdfs://week8-spark-cluster-pub-m`.
> 4. **5-Second Trigger Latency**: Spark's default 200 shuffle partitions and GCS checkpoints slow down 5-second micro-batches. Setting `spark.sql.shuffle.partitions=2` and checkpointing on cluster HDFS keeps micro-batches fast."

### 8. Working Demonstration in GCP Environment `[5:15 – 6:15]`
*(Arrange Terminals 1, 2, 3, and 4 side-by-side and run the Section 4 commands)*

> "Now all components are running live on separate resources. As `producer-1` and `producer-2` emit batches of 10 records every 10 seconds in Terminals 2 and 3, Terminal 1's `kafka-console-consumer.sh` shows both keys arriving in `week8-events`. Meanwhile, Terminal 4 triggers every 5 seconds and prints the 10-second window counts—clearly showing `producer-1` with 10 rows and `producer-2` with 10 rows in each active window."

### 9. Explaining Output Files / Data & 10. Learnings `[6:15 – 6:45]`
*(Keep Terminal 4 and Browser Tab 1 visible)*

> "For outputs: the Spark console displays 10-second sliding window counts per producer every 5 seconds; state and offset checkpoints are stored on cluster HDFS under `/tmp/week8-checkpoints/`; and Dataproc driver logs are persisted in `gs://dataproc-staging-asia-south1-88792490605-rpgdbqlx/`.
>
> My key learnings from this assignment are: provisioning decoupled streaming infrastructure across Compute Engine and Dataproc over internal VPC IPs, running Apache Kafka in KRaft mode as a `systemd` service, and tuning Spark Structured Streaming—specifically reducing `spark.sql.shuffle.partitions` and using HDFS checkpoints with watermarks and sliding windows to handle multi-producer ingestion within tight 5-second micro-batches. Thank you!"

---

## 6. Cleanup Commands (After Recording)

```bash
gcloud dataproc clusters delete week8-spark-cluster-pub \
  --region=asia-south1 \
  --project=project-97a8c7d5-b469-40bc-80c \
  --quiet

gcloud compute instances delete kafka-broker-vm kafka-producer-vm \
  --zone=asia-south1-a \
  --project=project-97a8c7d5-b469-40bc-80c \
  --quiet
```
