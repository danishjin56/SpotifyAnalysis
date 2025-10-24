Spotify Advanced SQL Project and Query Optimization P-6
Project Category: Advanced
Dataset on Kaggle

![Spotify Logo](https://github.com/najirh/najirh-Spotify-Data-Analysis-using-SQL/blob/main/spotify_logo.jpg)

This project explores a denormalized Spotify music dataset using advanced MySQL queries. It walks through database setup, comprehensive data exploration, progressive query complexity, and concrete query optimization steps. The goal is to develop practical MySQL skills and derive deep insights from music streaming data.

Project Steps
1. Data Exploration
Review fields: artist, track, album, album_type, plus metrics like danceability, energy, and streaming statistics.

2. Data Preparation and Table Schema

Note: Adjusted for MySQL types and conventions (removed unsupported elements and renamed Boolean columns as TINYINT).

```sql
DROP TABLE IF EXISTS spotify;
CREATE TABLE spotify (
    artist VARCHAR(255),
    track VARCHAR(255),
    album VARCHAR(255),
    album_type VARCHAR(50),
    danceability FLOAT,
    energy FLOAT,
    loudness FLOAT,
    speechiness FLOAT,
    acousticness FLOAT,
    instrumentalness FLOAT,
    liveness FLOAT,
    valence FLOAT,
    tempo FLOAT,
    duration_min FLOAT,
    title VARCHAR(255),
    channel VARCHAR(255),
    views FLOAT,
    likes BIGINT,
    comments BIGINT,
    licensed TINYINT(1),
    official_video TINYINT(1),
    stream BIGINT,
    energy_liveness FLOAT,
    most_played_on VARCHAR(50)
);
```
##Practice Questions

###Easy Level
### Retrieve tracks with more than 1 billion streams:

```sql
SELECT track FROM spotify WHERE stream > 1000000000;
```
### List all albums and respective artists:

```sql
SELECT DISTINCT album, artist FROM spotify ORDER BY artist, album;
```
### Sum comments for licensed tracks:

```sql
SELECT SUM(comments) AS total_comments FROM spotify WHERE licensed = 1;
```
### Find tracks where album_type is 'single':

```sql
SELECT track FROM spotify WHERE album_type = 'single';
```
### Count tracks per artist:

```sql
SELECT artist, COUNT(*) AS total_tracks FROM spotify GROUP BY artist ORDER BY artist;
```
## Medium Level

### Average danceability per album:

```sql
SELECT album, AVG(danceability) AS avg_danceability FROM spotify GROUP BY album ORDER BY album;
```

### Top 5 tracks by energy:

```sql
SELECT track, artist, energy FROM spotify ORDER BY energy DESC LIMIT 5;
```

### List tracks with views and likes (official video only):

```sql
SELECT track, views, likes FROM spotify WHERE official_video = 1 ORDER BY track;
```
### Total views by album:

```sql
SELECT album, SUM(views) AS total_views FROM spotify GROUP BY album ORDER BY album;
```
### Tracks that are streamed more on Spotify:

```sql
SELECT track FROM spotify WHERE most_played_on = 'Spotify' ORDER BY track;
```
## Advanced Level
 ### Top 3 most-viewed tracks per artist (window functions via variables):

```sql
SELECT artist, track, views
FROM (
    SELECT
      artist,
      track,
      views,
      ROW_NUMBER() OVER (PARTITION BY artist ORDER BY views DESC) AS view_rank
    FROM spotify
    WHERE views IS NOT NULL
) ranked
WHERE view_rank <= 3
ORDER BY artist, view_rank;
```

### Tracks where liveness is above average:

```sql
SELECT track, artist, liveness
FROM spotify
WHERE liveness > (SELECT AVG(liveness) FROM spotify WHERE liveness IS NOT NULL)
  AND liveness IS NOT NULL
ORDER BY liveness DESC;
```

### Max-min energy difference per album (MySQL CTE):

```sql
WITH AlbumEnergy AS (
  SELECT album, 
         MAX(IFNULL(energy,0)) AS max_energy,
         MIN(IFNULL(energy,0)) AS min_energy
  FROM spotify
  WHERE energy IS NOT NULL
  GROUP BY album
)
SELECT album, max_energy, min_energy, (max_energy-min_energy) AS energy_difference
FROM AlbumEnergy
ORDER BY album;
```

### Tracks with energy/liveness ratio > 1.2:

```sql
SELECT track, energy / liveness AS energy_liveness_ratio
FROM spotify
WHERE liveness > 0 AND energy / liveness > 1.2;
```

### Cumulative sum of likes by views:

```sql
SELECT track, likes, views,
  SUM(likes) OVER (ORDER BY views DESC) AS cumulative_likes
FROM spotify;
```


Technology Stack
Database: MySQL (v8+ suggested for window functions & CTEs)

SQL Tools: MySQL Workbench, DBeaver, CLI

How to Run
Install MySQL and a SQL editor (WorkBench, DBeaver).

Create schema and table.

Load data from the dataset.

Run SQL queries for analysis and insights.

Test query optimization with EXPLAIN and indexes.

Next Steps
Expand/Normalize data for broader analysis.

Visualize results using Tableau or Power BI.

Experiment with more advanced indexing and partitioning in MySQL for larger datasets.

Contributing
Fork the repo and submit Pull Requests for improvements or additional queries.

License
MIT License

With these adjustments, all workflow steps and queries are optimized for smooth execution specifically on MySQL, using features available in MySQL 8 and above. Replace any advanced analytic functions as needed if using older MySQL versions.








