# Assignment 1: Data Formats, Storage Optimization and MongoDB

This project is a notebook-based Big Data assignment built around the NYC Yellow Taxi Trip Data.

The notebook covers four main topics:
- basic data exploration
- loading a sample into MongoDB
- comparing Parquet, CSV, and JSON Lines
- testing partitioning and pruning strategies

## Files

- `assignment1.ipynb`: the full assignment
- `data/`: created when the notebook runs

## Requirements

Python packages:
- `pyarrow`
- `pandas`
- `duckdb`
- `pymongo` for the MongoDB part

Install them with:

```bash
python -m pip install pyarrow pandas duckdb pymongo jupyter
```

For Part 2, MongoDB must be running. The notebook expects a Docker setup and uses:

```bash
docker compose up -d
```

## How to Run

Open `assignment1.ipynb` and run the cells in order.

The notebook will:
- download the three monthly Parquet files
- inspect schema, row counts, and sample rows
- export a 100k-row JSON sample for MongoDB
- benchmark file formats and compression options
- create partitioned Parquet datasets and inspect their performance

## Output

Running the notebook creates derived files in `data/`, including CSV, JSON Lines, compressed Parquet files, and partitioned datasets.

## References

Dataset source:
https://d37ci6vzurychx.cloudfront.net/trip-data/

TLC data dictionary:
https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf
