# Gendox Spring Batch Jobs Documentation

## Overview

Gendox utilizes Spring Batch to manage its batch processing needs efficiently. The system comprises two main jobs: the `splitterJob` and the `trainingJob`. Each job serves a distinct purpose within the document processing pipeline.

## Workflow

The following diagram illustrates the workflow of the Gendox batch processing system:
Here are separate diagrams for the Splitter Job and the Training Job:

### Splitter Job Sequence Diagram

```mermaid
sequenceDiagram
    JobLauncher->>SplitterJob: Launch Job
    SplitterJob->>BatchExecutionRepository: Find Latest Completed Job
    BatchExecutionRepository-->>SplitterJob: Latest Completed Job
    SplitterJob->>DocumentService: Read Document Instances
    DocumentService-->>SplitterJob: Document Instances
    SplitterJob->>DocumentSplitterProcessor: Process Document Instances
    DocumentSplitterProcessor-->>SplitterJob: Processed Document Sections
    SplitterJob->>DocumentSplitterWriter: Write Document Sections
    DocumentSplitterWriter-->>SplitterJob: Written Document Sections
    SplitterJob-->>JobLauncher: Job Execution Complete
```

### Training Job Sequence Diagram

```mermaid
sequenceDiagram
    JobLauncher->>TrainingJob: Launch Job
    TrainingJob->>BatchExecutionRepository: Find Latest Completed Job
    BatchExecutionRepository-->>TrainingJob: Latest Completed Job
    TrainingJob->>DocumentInstanceSectionReader: Read Document Sections
    DocumentInstanceSectionReader-->>TrainingJob: Document Sections
    TrainingJob->>DocumentInstanceSectionProcessor: Process Document Sections
    DocumentInstanceSectionProcessor-->>TrainingJob: Processed Section Embeddings
    TrainingJob->>DocumentSectionEmbeddingWriter: Write Section Embeddings
    DocumentSectionEmbeddingWriter-->>TrainingJob: Written Section Embeddings
    TrainingJob-->>JobLauncher: Job Execution Complete
```

These diagrams illustrate the sequential workflow of the Splitter Job and the Training Job separately, depicting the communication between components and repositories to complete their respective tasks.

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


