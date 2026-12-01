# ELP Pipeline – Object-Oriented Programming (OOP) Implementation

## 1. Project Overview

The **ELP Pipeline** is a Python-based ETL (Extract, Transform, Load) pipeline developed as part of the ELP OOP Lab.

The project demonstrates how Object-Oriented Programming concepts can be applied to build a modular, reusable, and extensible data processing system.

The pipeline follows three major stages:

1. **Extract:** Reads raw data from different sources such as CSV and JSON files.
2. **Transform:** Cleans, filters, removes duplicate records, and modifies data.
3. **Load:** Stores the processed data into destination files such as CSV and JSON.

The system uses abstraction, inheritance, polymorphism, encapsulation, and composition to separate responsibilities across different components.

It also implements logging, execution metrics, retry handling, and context management to make the pipeline more robust and maintainable.

---

## 2. Objectives

The main objectives of this project are:

- Understand and implement OOP principles in a practical data engineering use case.
- Build reusable Extractor, Transformer, and Loader components.
- Implement an ETL workflow using modular classes.
- Support multiple input and output file formats.
- Apply multiple transformations sequentially.
- Handle failures using a configurable retry mechanism.
- Track pipeline execution through logging and metrics.
- Implement private attributes and controlled access to internal data.
- Use Python context managers to manage pipeline execution scope.

---

## 3. ETL Architecture

The pipeline follows the traditional ETL architecture:

**Extract → Transform → Load**

```text
                 DATA SOURCES
                      |
             +--------+--------+
             |                 |
          CSV File          JSON File
             |                 |
             v                 v
        CSVExtractor      JSONExtractor
             |                 |
             +--------+--------+
                      |
                      v
                  EXTRACT
                      |
                      v
                RAW DATA
                      |
                      v
                 TRANSFORM
                      |
             +--------+--------+
             |                 |
        CleanTransformer  UpperCaseTransformer
             |                 |
             +--------+--------+
                      |
             ChainedTransformer
                      |
                      v
               TRANSFORMED DATA
                      |
                      v
                    LOAD
                      |
             +--------+--------+
             |                 |
          CSVLoader        JSONLoader
             |                 |
             v                 v
          CSV File          JSON File
```

The `DataPipeline` class acts as the central orchestrator, coordinating all three stages.

---

## 4. Project Structure

```text
ELP-pipeline-OOPS/
│
├── data_pipeline.py
│
├── customers_raw.csv
├── customers_clean.csv
│
├── input.json
├── output.json
│
└── README.md
```

**File descriptions:**

| File | Description |
|---|---|
| `data_pipeline.py` | Contains all ETL classes and pipeline orchestration logic. |
| `customers_raw.csv` | Sample raw customer input data. |
| `customers_clean.csv` | Output file containing transformed customer records. |
| `input.json` | Sample JSON input data. |
| `output.json` | Processed JSON output. |
| `README.md` | Project documentation. |

*Note: The JSON files are optional examples for demonstrating JSON extraction and loading.*

---

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Core programming language |
| `abc` | Abstract base classes and abstraction |
| `csv` | CSV file extraction and loading |
| `json` | JSON file extraction and loading |
| `datetime` | Pipeline execution timestamps |
| `timezone` | UTC timestamp management |
| `time` | Execution time measurement and retry delays |
| `logging` | Pipeline execution logs |

No external Python libraries are required. The project uses Python's standard library.

---

## 6. Class Architecture and Implementation

The project is divided into four major components:

1. Extractors
2. Transformers
3. Loaders
4. Data Pipeline Orchestrator

### 6.1 Extractors

Extractors are responsible for reading data from different input sources and returning records in a common Python format (`list[dict]`).

#### BaseExtractor

`BaseExtractor` is an abstract base class inherited by all extractor implementations.

**Attributes:**

- `source_name`: Name of the data source.
- `rows_extracted`: Number of records extracted.
- `_extract_time`: Time taken to extract records.

**Methods:**

- `extract()`: Abstract method that must be implemented by subclasses.
- `__repr__()`: Returns a readable representation of the extractor object.

#### CSVExtractor

Inherits from `BaseExtractor`.

Responsibilities:

- Reads CSV files using `csv.DictReader`.
- Converts each row into a dictionary.
- Stores the extracted row count.
- Measures extraction time.
- Logs extraction details.

#### JSONExtractor

Inherits from `BaseExtractor`.

Responsibilities:

- Reads JSON data using `json.load()`.
- Supports both a single JSON object and a list of JSON objects.
- Converts a single JSON object into a list for consistent processing.
- Tracks the number of extracted records.

**Common interface:**

Both extractors implement the same `extract()` method, allowing the pipeline to work with different file formats without changing its orchestration logic.

---

### 6.2 Transformers

Transformers process the extracted data before it is loaded into the destination.

All transformers follow the common interface defined by `BaseTransformer`.

#### BaseTransformer

An abstract base class containing the abstract `transform()` method.

Every transformer must implement this method.

#### CleanTransformer

Responsible for basic data cleaning.

**Features:**

1. Null-value filtering:
   - Accepts a list of required columns through `null_cols`.
   - Removes records where any required column is missing or evaluates to false.

2. Duplicate removal:
   - Controlled through the `drop_duplicates` parameter.
   - Uses a set to track previously encountered records.
   - Retains only unique records.

**Constructor parameters:**

| Parameter | Description | Default |
|---|---|---|
| `null_cols` | Required columns that must contain truthy values | `None` |
| `drop_duplicates` | Enables or disables duplicate removal | `True` |

#### UpperCaseTransformer

Converts string values in every record to uppercase.

**Working:**

- Iterates through every dictionary in the dataset.
- Checks each value's data type.
- Converts string values using `upper()`.
- Leaves non-string values unchanged.

Example:

Input:

```python
[
    {"name": "Omkar", "city": "Sangli", "age": 22}
]
```

Output:

```python
[
    {"name": "OMKAR", "city": "SANGLI", "age": 22}
]
```

#### ChainedTransformer

Allows multiple transformers to execute sequentially.

It accepts a list of transformer objects through its constructor.

**Working:**

1. Receives the extracted dataset.
2. Passes the dataset to the first transformer.
3. Takes the output of that transformer.
4. Passes it to the next transformer.
5. Returns the final transformed dataset.

Example:

```python
ChainedTransformer([
    CleanTransformer(
        null_cols=['email', 'name'],
        drop_duplicates=True
    ),
    UpperCaseTransformer()
])
```

In this example:

- First, records with missing required values are removed.
- Duplicate records are eliminated.
- Remaining string values are converted to uppercase.

This approach makes the transformation process flexible and extensible.

---

### 6.3 Loaders

Loaders are responsible for storing transformed data in the required destination format.

#### BaseLoader

An abstract base class defining the common loader interface.

**Attributes:**

- `destination`: Output file path.
- `rows_loaded`: Number of successfully loaded records.

**Abstract method:**

- `load(data)`: Must be implemented by subclasses.

#### CSVLoader

Responsible for writing records into a CSV file.

**Working:**

1. Checks whether the input data is empty.
2. Uses the first record's keys as CSV column names.
3. Creates a CSV writer using `csv.DictWriter`.
4. Writes the header.
5. Writes all records.
6. Updates the number of loaded rows.

#### JSONLoader

Responsible for writing transformed records into a JSON file.

**Working:**

- Uses `json.dump()` to write records.
- Formats the output using indentation for readability.
- Updates the loaded record count.

Both loaders provide the same `load()` interface, allowing the pipeline to switch between CSV and JSON destinations.

---

## 7. DataPipeline – Main Orchestrator

The `DataPipeline` class is the central component of the project.

It coordinates the Extract, Transform, and Load operations without depending on specific extractor, transformer, or loader implementations.

### Constructor Parameters

| Parameter | Description |
|---|---|
| `name` | Name assigned to the pipeline. |
| `extractor` | Extractor object responsible for reading data. |
| `transformer` | Transformer object responsible for processing data. |
| `loader` | Loader object responsible for storing data. |
| `max_retries` | Maximum number of retries allowed after a failure. Default: `3`. |

### Internal Metrics

The pipeline maintains a private dictionary named `__metrics`.

It stores execution information such as:

| Metric | Description |
|---|---|
| `status` | Current pipeline status: idle, running, success, or failed. |
| `rows_extracted` | Total number of extracted records. |
| `rows_transformed` | Total number of transformed records. |
| `rows_loaded` | Total number of loaded records. |
| `duration_sec` | Total execution duration in seconds. |
| `started_at` | Pipeline start timestamp in UTC. |
| `finished_at` | Pipeline completion timestamp in UTC. |
| `errors` | List containing encountered error messages. |

### Main Methods

**1. `run()`**

Executes the complete ETL workflow.

Execution sequence:

- Records the start timestamp.
- Changes the pipeline status to `running`.
- Calls the extraction method.
- Passes extracted data to the transformation method.
- Passes transformed data to the loading method.
- Updates the status to `success` if all stages complete.
- Updates the status to `failed` if an exception occurs.
- Records the execution duration and finish timestamp.
- Returns the pipeline metrics.

**2. `status` property**

Provides read-only access to the current pipeline status.

**3. `get_metrics()`**

Returns a copy of the pipeline metrics dictionary.

**4. `__repr__()`**

Returns a readable representation of the pipeline object.

---

## 8. Error Handling and Retry Mechanism

The pipeline implements retry handling independently for all three ETL stages.

The following methods contain retry logic:

- `_extract()`
- `_transform()`
- `_load()`

### How It Works

If an operation fails:

1. The exception message is stored in the error list.
2. The pipeline checks whether the maximum retry count has been reached.
3. If retries remain, the pipeline waits before attempting the operation again.
4. If all attempts fail, the exception is raised to the main `run()` method.

### Exponential Backoff

The project uses exponential backoff to increase the waiting time between failed attempts.

The formula is:

```text
Wait Time = 2^i seconds
```

Where `i` represents the retry attempt index.

For `max_retries = 3`:

| Attempt | Action | Waiting Time After Failure |
|---|---|---|
| 1 | Initial attempt | 1 second |
| 2 | First retry | 2 seconds |
| 3 | Second retry | 4 seconds |
| 4 | Third retry | No further retry |

This prevents the pipeline from repeatedly retrying failed operations without any delay.

---

## 9. Logging and Monitoring

The project uses Python's built-in `logging` module to monitor pipeline execution.

The logging format is:

```text
Timestamp | Log Level | Message
```

The system records:

- Pipeline start and completion.
- Extraction activity.
- Transformation activity.
- Loading activity.
- Retry-related errors.
- Pipeline failures.
- Execution duration.

**Example log output:**

```text
2026-12-01 10:00:00 | INFO | Pipeline [customer_etl] STARTED
2026-12-01 10:00:00 | INFO | [E] Extract phase...
2026-12-01 10:00:00 | INFO | Extracting from CSV: customers_raw.csv
2026-12-01 10:00:00 | INFO | Extracted 5 rows in 0.01s
2026-12-01 10:00:00 | INFO | [T] Transform phase...
2026-12-01 10:00:00 | INFO | Cleaning 5 rows...
2026-12-01 10:00:00 | INFO | 4 rows after cleaning.
2026-12-01 10:00:00 | INFO | [L] Load phase...
2026-12-01 10:00:00 | INFO | Writing 4 rows to customers_clean.csv
2026-12-01 10:00:00 | INFO | Pipeline [customer_etl] COMPLETED successfully.
```

*The output above is illustrative; actual timestamps and record counts depend on the input data.*

---

## 10. Context Manager Implementation

The `DataPipeline` class implements Python's context manager protocol using:

- `__enter__()`
- `__exit__()`

This allows the pipeline to be used with the `with` statement.

Example:

```python
with DataPipeline(
    name='customer_etl',
    extractor=CSVExtractor('crm', 'customers_raw.csv'),
    transformer=CleanTransformer(),
    loader=CSVLoader('customers_clean.csv')
) as pipeline:

    metrics = pipeline.run()
```

**Benefits:**

- Provides a structured way to manage pipeline execution.
- Automatically invokes `__enter__()` when entering the context.
- Invokes `__exit__()` when leaving the context.
- Logs the pipeline status and duration when the context exits.
- Returns `False` from `__exit__()`, meaning exceptions are not suppressed.

---

## 11. OOP Concepts Implemented

This project demonstrates the major Object-Oriented Programming concepts through a practical ETL application.

| OOP Concept | Implementation | Explanation |
|---|---|---|
| Abstraction | `BaseExtractor`, `BaseTransformer`, `BaseLoader` | Defines common interfaces while hiding implementation details. |
| Inheritance | `CSVExtractor`, `JSONExtractor`, `CleanTransformer`, `CSVLoader`, etc. | Reuses and extends functionality from parent classes. |
| Polymorphism | `extract()`, `transform()`, `load()` | Different classes implement the same methods with different behaviours. |
| Encapsulation | `__metrics`, `_extract_time` | Controls access to internal attributes. |
| Composition | `DataPipeline` | Combines extractor, transformer, and loader objects. |
| Method Overriding | Subclass implementations | Subclasses provide their own implementations of inherited methods. |
| Constructor Chaining | `super().__init__()` | Initializes inherited attributes from the parent class. |
| Magic Methods | `__repr__()`, `__enter__()`, `__exit__()` | Implements custom object representation and context management. |
| Properties | `@property` on `status` | Provides controlled read-only access to pipeline status. |

---

## 12. How to Run the Project

### Prerequisites

- Python 3.10 or above.
- Git (optional, for version control).
- A code editor such as VS Code.

### Step 1: Clone the Repository

```bash
git clone https://github.com/USERNAME/ELP-pipeline-OOPS.git
```

### Step 2: Navigate to the Project Directory

```bash
cd ELP-pipeline-OOPS
```

### Step 3: Prepare Input Data

Create a file named `customers_raw.csv`.

Example:

```csv
name,email,city,age
Omkar,omkar@example.com,Sangli,22
Rahul,rahul@example.com,Pune,23
Sneha,sneha@example.com,Mumbai,21
Priya,priya@example.com,Sangli,22
Omkar,omkar@example.com,Sangli,22
```

### Step 4: Execute the Pipeline

```bash
python data_pipeline.py
```

### Step 5: Check the Output

After successful execution, the transformed records will be written to:

```text
customers_clean.csv
```

The terminal will also display execution logs and pipeline metrics.

---

## 13. Sample Pipeline Usage

The following example demonstrates how different components are combined to create an ETL workflow.

```python
if __name__ == '__main__':

    with DataPipeline(
        name='customer_etl',

        extractor=CSVExtractor(
            'crm',
            'customers_raw.csv'
        ),

        transformer=ChainedTransformer([
            CleanTransformer(
                null_cols=['email', 'name'],
                drop_duplicates=True
            ),
            UpperCaseTransformer()
        ]),

        loader=CSVLoader(
            'customers_clean.csv'
        )

    ) as pipeline:

        metrics = pipeline.run()

        print('\n--- Pipeline Metrics ---')

        for key, value in metrics.items():
            print(f'{key:<20}: {value}')
```

The same pipeline architecture can also be configured with `JSONExtractor` and `JSONLoader` to process JSON data.

---

## 14. Key Features

- **Multiple Data Sources:** Supports CSV and JSON extraction.
- **Multiple Output Formats:** Supports CSV and JSON loading.
- **Data Cleaning:** Removes records with missing required values.
- **Duplicate Removal:** Eliminates duplicate records.
- **Data Transformation:** Supports uppercase conversion and chained transformations.
- **Modular Architecture:** Separates extraction, transformation, and loading responsibilities.
- **Retry Handling:** Implements configurable retries with exponential backoff.
- **Execution Logging:** Tracks pipeline activity and failures.
- **Performance Metrics:** Records execution time and row counts.
- **Encapsulated Metrics:** Keeps internal pipeline metrics private.
- **Context Management:** Supports execution through Python's `with` statement.

---

## 15. Learning Outcomes

Through this implementation, the following concepts were explored:

1. Designing abstract classes and reusable interfaces.
2. Applying inheritance and method overriding.
3. Implementing polymorphism across different data formats.
4. Using composition to build a complete ETL system.
5. Implementing encapsulation and properties.
6. Creating sequential transformation workflows.
7. Handling exceptions and implementing retry mechanisms.
8. Using logging for application monitoring.
9. Measuring execution time and tracking pipeline metrics.
10. Implementing Python context managers.

---

## 16. Future Enhancements

The architecture can be extended with additional functionality:

- Database extractors and loaders for MySQL and PostgreSQL.
- Additional transformations such as type conversion, date formatting, and missing-value handling.
- Support for large datasets through batch processing.
- Configuration-driven pipeline execution.
- Structured logging to external log files.
- Automated unit testing using `unittest` or `pytest`.
- Pipeline scheduling and orchestration.
- Data validation and schema enforcement.
- Support for cloud storage such as Amazon S3.

---

## 17. Conclusion

The ELP Pipeline project demonstrates how fundamental OOP principles can be applied to develop a modular ETL system in Python.

By separating extraction, transformation, loading, and orchestration into independent classes, the implementation provides flexibility to support different data sources, transformation strategies, and output formats.

The addition of retry handling, logging, execution metrics, encapsulation, and context management makes the project a practical demonstration of object-oriented design in a data engineering workflow.

**This project serves as a foundation for understanding how modular Python applications can be designed to support real-world data processing requirements.**
