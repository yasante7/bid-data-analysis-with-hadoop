# Project Overview: Ratings-Hadoop

A Python-based Hadoop MapReduce project designed to process and analyze movie ratings using Hadoop Streaming. The project calculates statistics such as average ratings for movies released in specific years, filtering by a minimum number of votes.

## Architecture

The project follows a standard MapReduce architecture:
- **Mapper (`mapper.py`)**: Parses input TSV data, filters by year (using `years.txt`), and emits key-value pairs (e.g., `title\trating`).
- **Combiner (`combiner.py`)**: Optional intermediate step to aggregate data locally and reduce network traffic.
- **Reducer (`reducer.py`)**: Aggregates ratings per movie, calculates the average, and applies a minimum vote threshold.

## Data Format

The input `ratings.txt` (and sample files `r5.txt`, `r100.txt`) is a tab-separated file with the following columns:
`User ID	Movie Title	Genres	Year	Rating`

Example:
`387	New Beginnings	Action	1996	2.3`

## Key Files

- `mapper.py`: Mapper logic (Python 3).
- `combiner.py`: Combiner logic (Python 3).
- `reducer.py`: Reducer logic (Python 3).
- `years.txt`: A list of years used for filtering by the mapper.
- `runhadoop.sh`: Shell script to execute the job on a Hadoop cluster.
- `simhadoop.sh`: Shell script to simulate the Hadoop pipeline locally for testing.

## Building and Running

### Local Simulation (Testing)
To test the pipeline locally without a Hadoop cluster:
```bash
./simhadoop.sh
```
This script runs the following pipeline:
`cat r5.txt | ./mapper.py | sort | ./combiner.py | sort | ./reducer.py > results.txt`

### Hadoop Execution
To run the job on a real Hadoop cluster:
```bash
./runhadoop.sh
```
Note: You may need to update the HDFS paths in `runhadoop.sh` to match your environment.

## Development Conventions

- **Python Version**: Python 3.
- **Streaming**: Data is passed via `sys.stdin` and emitted via `sys.stdout`.
- **Debugging**: Print debug or info messages to `sys.stderr` to avoid interfering with the MapReduce data stream.
- **Reducer Threshold**: The `min_votes` variable in `reducer.py` should be adjusted based on the dataset size (e.g., 10 for full data, 1-2 for samples).
