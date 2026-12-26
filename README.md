# Airline complaint detection with Kafka and Spark

A delayed flight and a missing bag can both prompt a negative message. A support team needs to know **what went wrong** to decide who should handle it. This prototype flags complaints, classifies them into eight categories and passes the results to a ticket and reply service.

**[Streaming job](Codes/modular/source/Engine_SparkJob.py)** · **[Classifier notebook](Codes/modular/notebook/MulticlassTwitterComplaint.ipynb)** · **[Reply service](Codes/modular/source/Engine_API.py)**

## One message through the system

> “My flight landed yesterday, but my bag still hasn’t arrived.”

| Stage | Illustrative result |
| --- | --- |
| Complaint detection | Complaint |
| Category | `Baggage Issue` |
| Response | A template acknowledges the complaint and includes a ticket ID. |

This is a synthetic example. The [reply implementation](Codes/modular/source/MLPipeline/ReplyTweets.py) uses a fixed template across categories. The classifier supplies a label for tracking and analysis.

## Streaming architecture

![Kafka delivers messages to Spark. Two LSTM models classify the text and an entity extractor adds context. A Flask service handles replies and Spark writes enriched records to Kafka.](airline-flow.svg)

1. **Ingest.** The [producer](Codes/modular/source/Engine_Kafka.py) sends airline mentions to the Kafka topic `tweet-data`.
2. **Classify.** [Spark Structured Streaming](Codes/modular/source/Engine_SparkJob.py) parses each record and runs three operations on its text. A binary classifier checks for a complaint, a second model assigns a category and an entity extractor identifies names.
3. **Respond.** The [Flask endpoint](Codes/modular/source/Engine_API.py) passes the request to the reply handler. With a configured account, this code can post a public reply.
4. **Record.** Spark writes the enriched record to the Kafka topic `sink-data`. The job specifies a 30-second processing trigger.

## Explore the models

| Question | Code to inspect |
| --- | --- |
| How does the system distinguish complaints from other messages? | [Binary classification notebook](Codes/modular/notebook/BinaryCLassificationKeras.ipynb) |
| How are the two LSTM networks defined? | [Keras model definitions](Codes/modular/source/MLPipeline/ModelStruct.py) |
| Which eight categories can the model predict? | [Label mapping and inference](Codes/modular/source/MLPipeline/MulticlassComplainInference.py) |
| How does the system extract named entities? | [Entity recognition notebook](Codes/modular/notebook/Named_Entity_Recognition.ipynb) |

## Review the project locally

Run these commands from a terminal to check the project layout and list the bundled model files. This step uses only the shell and requires no API keys.

```bash
git clone https://github.com/CodeOfGodMaster/Intelligent-Auto-Reply-System-with-Kafka-and-Spark.git
cd Intelligent-Auto-Reply-System-with-Kafka-and-Spark/Codes/modular
ls notebook
ls output/model_binaryclass output/model_multiclass
```

For a walkthrough, open the binary classification notebook first, then the multiclass notebook. Compare the eight output units in the second network with the eight labels in the inference code.

### Integration requirements

- The [module notes](Codes/modular/README.md) and [dependency list](Codes/modular/requirements.txt) describe the original environment. Check Python, Spark, Kafka connector and Keras compatibility before running the older code.
- Configure the broker and service addresses in `source/MLPipeline/References.py`. The streaming job needs Kafka, the model files and a reachable reply service.
- For an offline integration test, use synthetic messages and a local mock reply endpoint. Keep live posting disabled. Before enabling external delivery, validate the complaint flag explicitly and prevent duplicate replies when Spark retries a batch.
- The original Twitter integration uses legacy APIs. Check current API access and client compatibility before connecting an account. Supply credentials through the runtime environment and keep them out of source control.

<details>
<summary>Original project interface and design notes</summary>

[Interface screenshot](https://github.com/user-attachments/assets/c31781f3-cfbf-4a75-967a-d27e80f703c1) · [Original design](https://github.com/user-attachments/assets/65ae5322-0647-4b4b-bdd4-035302105953) · [Methodology](https://github.com/user-attachments/assets/03caa9ab-3a21-4221-9f33-44f16e8ec1e5)

</details>
