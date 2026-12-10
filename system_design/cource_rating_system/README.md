# System Design: Course Rating System

A learner rates a course from **1 to 5 stars**, and each course page shows the **average rating**.

**Twist compared to a counter:** the number on screen is an **average**, not a count. So we store the **sum** and the **count**, and calculate the average from them.

**Progress:** Step 1, flows, API, database and math steps 1 to 3 done | Math steps 4 to 9, Step 3 and Step 4 pending

---

## Problem Assumptions
* 20,000 courses get new ratings per day
* Each course gets 25 new ratings per day (**ratings are the write**)
* Read:Write ratio = 100:1
* 1 server = 100 QPS
* Bytes per record: not given, estimate it
* Retention = 1 year
* 1 shard = 500 GB or 1,000 writes/sec
* 2% of ratings trigger a spam-check job, 3 sec each
* Cache = 20% of the last 7 days' data

---

## Step 1: Understand the Problem & Establish Scope

**Functional Requirements:**
* Users can give a course a rating of 1 to 5 stars.
* Users can change their rating later.
* Users can view the average rating of a course.
* One rating per user per course.

**Non-Functional Requirements:**
* **Scale (Writes):** 20,000 courses x 25 ratings = 500,000 new ratings per day.
* **Traffic Pattern (Reads):** 100:1 read-to-write ratio (read-heavy).
* **Availability:** Highly available. The course page must always load.
* **Consistency:** Eventual consistency is acceptable (an average that is 1 second old is fine).
* **Latency:** under 200 ms.
* **Platforms:** web and mobile.

---

## Step 2a: High-Level Design & API

### Architecture Flows
* **Write Flow (Give a rating):** User → DNS → Load Balancer → Web Server → Database → Cache
    * *Database:* add a row to `course_ratings` and update `rating_sum` and `rating_count`.
    * *Cache:* update the cached average.
* **Read Flow (View average):** User → DNS → Load Balancer → Web Server → Cache
    * *Cache Hit:* Return the average immediately.
    * *Cache Miss:* Fetch from Database → Save to Cache → Return to user.
* **Write Flow (Change my rating):** User → DNS → Load Balancer → Web Server → Database → Cache
    * *Database:* update the row, then `rating_sum = rating_sum - old_stars + new_stars`. The count stays the same.

**Why this order?** Writes go database first, then cache, so the cache never holds something that isn't real. Reads go cache first, because it is much faster.

### API Design

**1. Give a rating (write)**
```
POST /v1/courses/{course_id}/rating
Headers: auth_token
Body: { "stars": 4 }
Response:
{ "success": true, "course_id": "c101", "average_rating": 4.3, "total_ratings": 1201 }
```
*The body has `stars` because the server doesn't know what the learner chose. The course comes from the path, and the user from `auth_token`.*

**2. Change my rating (write)**
```
PATCH /v1/courses/{course_id}/rating
Headers: auth_token
Body: { "stars": 5 }
Response:
{ "success": true, "course_id": "c101", "average_rating": 4.3, "total_ratings": 1200 }
```

**3. View the average (read)**
```
GET /v1/courses/{course_id}/rating
Response:
{ "course_id": "c101", "average_rating": 4.3, "total_ratings": 1200 }
```
*No `success` and no `auth_token`, because it is a public read.*

---

## Step 2b: Database Design

**Table 1: `course_rating_summary` (the notice board, fast read)**

| Column | Type | Example |
|---|---|---|
| course_id | string (primary key) | "c101" |
| rating_sum | integer | 5160 |
| rating_count | integer | 1200 |

*Average = rating_sum / rating_count = 5160 / 1200 = 4.3.*

**Table 2: `course_ratings` (the register, the details)**

| Column | Type | Example |
|---|---|---|
| rating_id | string (primary key) | "r88" |
| course_id | string | "c101" |
| user_id | string | "u789" |
| stars | integer | 4 |
| created_at | timestamp | 2026-12-03 10:15:00 |

```
UNIQUE(course_id, user_id)    -- one rating per learner per course
```

---

## Step 2c: Back-of-the-Envelope Math

| # | Calculation | Result |
|---|---|---|
| 1 | Writes/day = 20,000 x 25 | **500,000** |
| 2 | Average write QPS = 500,000 / 86,400 | **5.79** |
| 2 | Peak write QPS = 2 x 5.79 | **11.57** |
| 3 | Average read QPS = 5.79 x 100 | **578.7** |
| 3 | Peak read QPS = 2 x 578.7 | **1,157.4** |
| 4 | Bytes per rating | TODO |
| 5 | Web servers | TODO |
| 6 | Storage per day and total | TODO |
| 7 | DB shards (both limits) | TODO |
| 8 | Workers | TODO |
| 9 | Cache size | TODO |

---

## Step 3: Deep Dive

TODO: two servers update `rating_sum` and `rating_count` at the same moment (race condition), and the same user rates twice at once.

---

## Step 4: Wrap-Up

TODO: bottlenecks, failure handling, monitoring, 10x scale.

---

## What I Got Wrong and Learned
* **Which number is the write:** 20,000 is the number of courses, not ratings. The real write is 20,000 x 25.
* **Average then peak:** average write x ratio = average read, then x 2 once for peak.
* **Path words:** choose the right thing and action. A course is `/courses/{course_id}`, not `/posts/`.
* **UNIQUE rule:** who + what they acted on, never the row's own ID.
* **Body:** only send what the server doesn't already know (here, the stars).

| 4 | Bytes per rating: 8 + 8 + 8 + 4 + 8 = 36 raw, x1.5 | **~50 bytes** |
| 5 | Web servers = ceil(1,157.4 / 100) | **12** |
| 6 | Storage/day = 500,000 x 50 B = 25 MB. Total = 25 MB x 365 | **~9.1 GB** |
| 7 | Shards = max(ceil(9.1 / 500), ceil(11.57 / 1,000)) | **1** |
| 8 | Job rate = 2% x 11.57 = 0.23/sec. Workers = ceil(0.23 x 3) | **1** |
| 9 | Hot data = 25 MB x 7 = 175 MB. Cache = 20% x 175 MB | **~35 MB** |

## Step 3: Deep Dive

**Problem 1: two learners rate at the same moment (race condition)**
`rating_sum = 100`, `rating_count = 25`. Priya (5 stars) and Rahul (3 stars) rate together. Both servers read 100 and 25. One writes 105 and 26, the other writes 103 and 26. The last write wins, so one rating is lost. The correct result is 108 and 27.

**Fix:** one atomic database update.
UPDATE course_rating_summary SET rating_sum = rating_sum + 5, rating_count = rating_count + 1 WHERE course_id = 'c101'

**Problem 2: the same user rates twice at once (double tap)**
**Fix:** UNIQUE(course_id, user_id) on course_ratings. The second insert fails.

**Problem 3: changing a rating**
rating_sum = rating_sum - old_stars + new_stars, and the count stays the same.

**Lesson:** let the database enforce correctness instead of coordinating it in app code. This is the same lesson as Like Counter (atomic increment) and Poll (UNIQUE constraint).

## Step 4: Wrap-Up

**Bottleneck:** reads. 12 web servers are needed because read QPS is 100x the write QPS. Storage, shards, workers and cache are all small.

**Failures:**
* Cache crashes: reads go to the database, then refill the cache (cold cache). Pages are slower and the database load jumps.
* Database crashes: cached pages can still be read, but rating stops, because writes go to the database first. Fix: a replica with failover.
* Web server crashes: the load balancer sends traffic to the other servers.
* Spam-check worker crashes: the job stays in the queue and retries.

**Monitoring:** latency (under 200 ms), error rate, cache hit rate. Also QPS, database CPU and queue length.
If the cache hit rate falls from 95% to 20%, database load rises about 16 times, so alert early.

**10x scale:** about 116 web servers, a bigger cache and database read replicas. Still 1 shard, because writes (115.7 per sec) and storage (about 91 GB) stay under the limits.