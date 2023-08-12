# v0.0.1

Simple approach: 

For each `image_id` + `category` find most common category proposed by users and exclude feedbacks that do not match most common category per `image_id`.

### Drawbacks 

Very simple, does not handle cases where:

```
    {user_id=1, image_id=1, verdict_scene=0},
    {user_id=2, image_id=1, verdict_scene=1}
```
For given implementation `user_id=1` feedback would be excluded, as `user_id=2` is processed later. Implementation does not consider these nuances due to its simplicity

# v0.0.2

Anomaly detection technique

Anomaly detection aims to identify data points that deviate significantly from the norm. For anomaly detection, we use techniques like Isolation Forest (One-Class SVM). These algorithms identify data points that are significantly different from the majority of the data. These algorithms identifies users whose feedback behaviour is anomalous compared to the rest.

Examples:

DB records:

```
id |            created            | viewpoint_elevation_alternation | scene_alternation | photo_id | proposer_id
----+-------------------------------+---------------------------------+-------------------+----------+-------------
 49 | 2023-08-09 17:35:07.576718+00 |                                 |                 1 |       12 |           5
 50 | 2023-08-12 12:13:27.753356+00 |                                 |                 1 |       10 |           5
 51 | 2023-08-12 12:17:55.625031+00 |                                 |                 0 |       10 |           6
 52 | 2023-08-12 13:21:09.773455+00 |                                 |                 0 |       10 |           8
```
Excluded data

```
Excluded data: [user_id: 5, image_id: 10, verdict_scene: 1], Anomaly value: -0.02460033131787409
Excluded data: [user_id: 5, image_id: 12, verdict_scene: 1], Anomaly value: -0.02460033131787409
```
* user_id: 5 is pointing to scene_alternation different from the majority (user_id 6, 8)
* user_id: 5 feedback for photo_id 12 is not enough to consider it as there is not enough of alternative feedbacks for verifying the correctness of given feedback

After data quality execution, report with excluded feedbacks is created

```
Report generated at: 2023-08-12 13:39:32

Excluded data: [user_id: 5, image_id: 10, verdict_scene: 1], Anomaly value: -0.02460033131787409
Excluded data: [user_id: 5, image_id: 12, verdict_scene: 1], Anomaly value: -0.02460033131787409
```

### Drawbacks 

As of now, we fetch retraining once per week. Considering current implementation, we would simply loose those records and not consider these users feedback in the future.

Possible workaround:
* Increase period for retraining (1 month?) so that we could decrease numbers of such scenarios. 
* Update timestamps for these insufficient feedback records (so that these could be considered again in the next retraining loop) - would require greater scope of implementation.
