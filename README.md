# Movie Ratings Analysis (Hadoop MapReduce)

This repository contains a Hadoop MapReduce implementation in Python using the Hadoop Streaming API. The project analyzes a large dataset of movie ratings to compute statistical insights, specifically focusing on average ratings for movies released within a target set of years.

## Program Scope & Features

The program is designed to perform the following tasks:
- **Data Ingestion**: Processes large-scale tab-separated datasets containing movie titles, genres, release years, and user ratings.
- **Year-Based Filtering**: Dynamically filters movies based on a list of target years provided in an external configuration file (`years.txt`).
- **Statistical Aggregation**: Calculates the total rating sum and vote count for each movie.
- **Average Rating Calculation**: Computes the mean rating for each movie that satisfies the filter criteria.
- **Quality Thresholding**: Implements a minimum vote threshold (`min_votes`) to ensure statistical significance by excluding movies with insufficient data.
- **Local Simulation**: Includes a robust simulation environment to test the MapReduce logic locally without requiring a live Hadoop cluster.

## Skills Applied

This project demonstrates proficiency in several key areas of software engineering and data science:

### 1. Big Data Paradigms
- **MapReduce Framework**: Implementation of the split-apply-combine strategy for distributed computing.
- **Hadoop Streaming**: Utilization of the Streaming API to leverage non-Java languages (Python) for Hadoop tasks.
- **Combiner Optimization**: Understanding of local aggregation to minimize data shuffling across the network.

### 2. Python Engineering
- **Stream Processing**: Efficiently handling large datasets using standard I/O (`sys.stdin` and `sys.stdout`) to minimize memory footprint.
- **Data Parsing & Cleaning**: Robust handling of TSV data and type conversion (e.g., using `Decimal` for precise rating calculations).
- **External Configuration**: Implementing dynamic filtering by reading configuration files during the mapping phase.

### 3. Shell Scripting & Automation
- **Pipeline Orchestration**: Automating the local testing workflow by chaining Python scripts with Unix pipes and `sort`.
- **Hadoop Configuration**: Scripting HDFS path management and job submission parameters (e.g., `-D mapred.reduce.tasks`).

### 4. Data Analysis
- **Filtering & Selection**: Applying complex criteria to isolate relevant data subsets.
- **Aggregate Statistics**: Designing reducers to perform complex aggregations and threshold-based filtering.

## Project Structure

- `mapper.py`: Processes raw data and applies year filters.
- `combiner.py`: Performs local partial aggregation.
- `reducer.py`: Final aggregation, averaging, and vote thresholding.
- `simhadoop.sh`: Local simulation pipeline for rapid prototyping.
- `runhadoop.sh`: Production-ready Hadoop cluster submission script.
- `years.txt`: Target year configuration.
- `ratings.txt`: Primary dataset (sample files `r5.txt` and `r100.txt` provided for testing).
