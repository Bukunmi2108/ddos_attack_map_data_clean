# DDoS Attack Analysis

This project analyzes network traffic data to detect and visualize Distributed Denial of Service (DDoS) attacks. It includes data cleaning, feature extraction, IP geolocation, and optional map visualization of attack paths.

## Project Overview

The goal is to process network traffic data to identify DDoS attacks and analyze their characteristics. Key steps include:

- **Data Loading and Cleaning**: Load raw network traffic data and a features file for proper column naming.
- **Column Renaming**: Align dataset headers with the feature names provided in the features file.
- **Feature Selection**: Filter dataset to include relevant columns for DDoS analysis (e.g., `srcip`, `dstip`, `proto`).
- **Attack Data Isolation**: Extract data points labeled as attacks into a separate DataFrame.
- **Geolocation**: Use the `geoip2` library to map source and destination IP addresses to geographical coordinates (latitude, longitude).
- **Data Transformation**: Convert Unix timestamps to human-readable datetime and calculate attack durations.
- **Map Visualization** (Optional): Generate an interactive HTML map using `folium` to visualize attack paths (commented out in the notebook).

## Tools and Libraries

- **pandas**: For data manipulation and analysis.
- **geoip2**: For IP address geolocation.
- **folium**: For creating interactive maps (optional, commented in the code).

## Project Structure

- `wrangle.ipynb`: Jupyter Notebook with all data processing and analysis code.
- `csv/UNSW-NB15_1.csv`: Main dataset containing network traffic data.
- `csv/NUSW-NB15_features.csv`: File with column names and descriptions for the dataset.
- `GeoLite2-City.mmdb`: GeoIP2 database for IP geolocation.

## Key Data Fields

The cleaned dataset (`attack_df`) includes the following fields:

- `srcip`: Source IP address of the traffic.
- `dstip`: Destination IP address of the traffic.
- `proto`: Protocol used (e.g., TCP, UDP).
- `service`: Service type (e.g., DNS, HTTP).
- `dur`: Duration of the network connection.
- `Stime`: Connection start time.
- `Ltime`: Connection end time.
- `sbytes`: Bytes sent by the source.
- `dbytes`: Bytes received by the destination.
- `state`: Connection state (e.g., FIN, INT).
- `Label`: Binary label (1 for attack, 0 for normal traffic).
- `src_lat` & `src_lon`: Latitude and longitude of the source IP.
- `dst_lat` & `dst_lon`: Latitude and longitude of the destination IP.
