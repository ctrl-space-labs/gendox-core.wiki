# Gendox Spring Batch Jobs Documentation

## Overview

Gendox utilizes Spring Batch to manage its batch processing needs efficiently. The system comprises two main jobs: the `splitterJob` and the `trainingJob`. Each job serves a distinct purpose within the document processing pipeline.

## Workflow

The following diagram illustrates the workflow of the Gendox batch processing system:

```
    +-------------------+
    |                   |
    |    Job Launcher   |
    |                   |
    +--------+----------+
             |
             v
    +-------------------+
    |                   |
    |   Splitter Job    |
    |                   |
    +--------+----------+
             |
             v
    +-------------------+
    |                   |
    |   Training Job    |
    |                   |
    +-------------------+
```
```
    +-------------------+           +-------------------+
    |                   |           |                   |
    |    Job Launcher   |           |    Job Launcher   |
    |                   |           |                   |
    +--------+----------+           +--------+----------+
             |                               |
             v                               v
    +-------------------+           +-------------------+
    |                   |           |                   |
    |   Splitter Job    |           |  Training Job     |
    |                   |           |                   |
    +--------+----------+           +--------+----------+
             |                               |
             v                               v
    +-------------------+           +-------------------+
    |                   |           |                   |
    |  Document         |           | Document Instance |
    |  Processing       |           | Section Processing|
    |  Components       |           |  Components       |
    |                   |           |                   |
    +-------------------+           +-------------------+
```
## Splitter Job

The `splitterJob` is responsible for splitting documents into sections for further processing. It follows a sequential workflow involving readers, processors, and writers.

### Workflow Components

| Step                   | Description                                                                                           |
|------------------------|-------------------------------------------------------------------------------------------------------|
| Read Document Instances   | Reads document instances from the database based on specified criteria.                              |
| Process Document Instances | Processes document instances, splitting them into sections using appropriate algorithms.             |
| Write Document Sections   | Writes the document sections back to the database for further processing or analysis.                 |

## Training Job

The `trainingJob` is responsible for training machine learning models based on the processed document sections. It enables Gendox to enhance its document analysis capabilities over time.

### Workflow Components

| Step                   | Description                                                                                           |
|------------------------|-------------------------------------------------------------------------------------------------------|
| Fetch Document Sections   | Retrieves document sections from the database for model training.                                      |
| Train Machine Learning Models | Utilizes the document sections to train machine learning models, improving document analysis.      |
| Save Trained Models   | Saves the trained machine learning models for future use in document analysis.                         |

## Configuration

### Splitter Job Configuration

- **Job**: `SplitterJobConfig` manages the configuration of the `splitterJob`, including the definition of steps and job flow.
- **Step**: `documentSplitterStep` defines the steps involved in splitting documents, including reading, processing, and writing.

### Training Job Configuration

- **Job**: `TrainingJobConfig` configures the `trainingJob`, defining the steps and job flow required for training machine learning models.
- **Step**: `documentTrainingStep` defines the steps involved in training machine learning models, including reading, processing, and writing.

## Conclusion

The Gendox project employs Spring Batch for efficient batch processing of documents. By utilizing the `splitterJob` and `trainingJob`, Gendox can effectively process and analyze large volumes of documents, enhancing its document analysis capabilities over time.


