# Week 6 Graded Assignment 5 --- Screencast Script

**Topic:** Customer transaction analysis and Slowly Changing Dimensions
using Google Cloud Dataproc and SparkSQL\
**Suggested video length:** 8--12 minutes\
**Project:** `project-97a8c7d5-b469-40bc-80c`\
**Dataproc cluster:** `week6`\
**Region:** `europe-west1`\
**GCS bucket:** `ibd-iitm`

> **Recording note:** Speak naturally. The text under "Say" is a
> suggested narration, not something you must read word-for-word.
> Replace any bracketed item with the value visible in your GCP Console.
> Do not guess machine types, disk sizes, or other configuration values.

------------------------------------------------------------------------

## Before recording: prepare your desktop

### Browser tabs to open

Open these pages in this order so you can move through the demonstration
smoothly:

1.  **Dataproc cluster configuration**\
    `https://console.cloud.google.com/dataproc/clusters/week6/configuration?region=europe-west1&project=project-97a8c7d5-b469-40bc-80c`\
    Keep the `week6` cluster configuration page ready.

2.  **Cloud Storage bucket**\
    Open `Cloud Storage → Buckets → ibd-iitm`. Be ready to show:

    -   `week_6/transactions.csv`
    -   `week_6/customer_master.csv`
    -   `week_6/customer_updates.csv`
    -   `week_6/output/`

3.  **Dataproc Jobs**\
    Open `Dataproc → Jobs` in the same project and region. Locate the
    successful job: `52063529247440378a72a6d22831a5ff`

4.  **Successful job details and logs**\
    Open the successful job and keep its details/log output available.

5.  **Cloud Shell**\
    Open Cloud Shell and check that it is using project:
    `project-97a8c7d5-b469-40bc-80c`

6.  **Source code**\
    Open `assignment.py` in an editor with readable font size. Keep the
    complete file available for scrolling.

7.  **Output files**\
    Keep the local submission folder available:
    `22f2001251_Week_6_T3_2026_IBD`

### Final pre-recording checklist

-   [ ] The `week6` Dataproc cluster is running.
-   [ ] Cloud Shell is connected to the correct project.
-   [ ] The three input CSV files are visible in the GCS bucket.
-   [ ] `assignment.py` opens and is readable.
-   [ ] The successful Dataproc job and its logs are accessible.
-   [ ] All five output folders and six CSV part files are present in
    GCS.
-   [ ] Notifications, unrelated tabs, and personal information are
    hidden.
-   [ ] The screen recorder captures the full browser/desktop and
    microphone audio.

**Important:** Do not delete or recreate the existing cluster just for
the recording. If you perform a fresh run, submit the script to the
existing cluster and wait for the new job to finish successfully. If you
use the already successful run as the execution evidence, clearly
identify it as the completed run rather than pretending it is a new run.

------------------------------------------------------------------------

# Video narration and demonstration

## 1. Introduction and problem statement

**Show:** Assignment title, then the assignment statement.

**Say:**

"Hello. In this video, I am demonstrating my Week 6 Graded Assignment 5
for the IBD course.

The objective of this assignment is to use Google Cloud Dataproc and
Apache SparkSQL to analyse customer transaction data and demonstrate
Slowly Changing Dimensions, also known as SCD.

The assignment has two main parts.

First, I need to analyse transaction data and calculate three results:
the top five customers by total transaction amount, the number of
customers in each city, and the overall average transaction value.

Second, I need to use the Customer Master and Customer Updates datasets
to demonstrate SCD Type I and SCD Type II. I also need to show the
before and after states of the customer data.

Finally, the results must be saved to Google Cloud Storage, and the
execution must be validated through Dataproc logs."

## 2. Approach and solution architecture

**Show:** A simple architecture diagram if you have one, or explain
while showing the GCS bucket and Dataproc cluster.

**Say:**

"My approach is to keep the input data and output data in Google Cloud
Storage and use a Dataproc cluster to execute the Spark job.

The workflow is:

1.  Store the three CSV input files in the GCS bucket.
2.  Submit the Python Spark job to the Dataproc cluster.
3.  Load the CSV data and make it available to SparkSQL as temporary
    views.
4.  Execute the aggregation and SCD logic using SQL queries.
5.  Print important previews and validation results in the driver logs.
6.  Write each result to its own output directory in GCS.
7.  Verify the output files and successful job status.

The Python file acts as the driver script. The data transformations and
business logic are expressed as SparkSQL queries. The CSV reader is used
for input loading and registering the data for SQL queries; the analysis
itself is performed with SQL rather than DataFrame transformation
operations."

## 3. Cloud compute setup: Google Cloud and Dataproc

**Show:** GCP project selector, then Dataproc cluster list and the
`week6` configuration page.

**Say:**

"I am using Google Cloud Platform for this assignment. The active
project is `project-97a8c7d5-b469-40bc-80c`.

For distributed processing, I created a Dataproc cluster named `week6`
in the `europe-west1` region.

Dataproc is Google Cloud's managed service for running data-processing
frameworks such as Apache Spark. Instead of manually installing and
configuring Spark on a virtual machine, Dataproc manages the cluster
infrastructure and the required software environment.

Here, I am showing the cluster configuration. The page displays the
region, cluster status, software configuration, and machine
configuration. I will use the actual values displayed on this page
rather than assume or quote configuration values that are not visible.

The cluster provides the environment in which the Spark driver and Spark
execution components run. Google Cloud Storage is used for persistent
input and output, so the data does not depend on the local storage of
the cluster."

**Demonstrate:** - Show cluster name and status. - Show region. - Scroll
through the configuration page and point out the actual master/worker or
node configuration shown. - Do not spend too long on every low-level
setting.

## 4. Input files and data

**Show:** Cloud Storage → `ibd-iitm` → `week_6/`.

**Say:**

"The input data is stored in the `ibd-iitm` bucket under the `week_6`
directory.

There are three input CSV files.

**First, `transactions.csv`:** this contains the transaction records.
The `transaction_amount` column is used to calculate customer totals and
the overall average transaction value.

**Second, `customer_master.csv`:** this is the original customer master
dataset. It contains customer details such as customer ID, customer
name, city, date of birth, effective date, expiry date, and current
flag. The effective date, expiry date, and current flag are important
for representing historical and current customer records in SCD Type II.

**Third, `customer_updates.csv`:** this contains customer changes. It
includes customer ID, updated customer name, city, date of birth, and
change date. These updates are compared with the existing master data.

The input paths are:

-   `gs://ibd-iitm/week_6/transactions.csv`
-   `gs://ibd-iitm/week_6/customer_master.csv`
-   `gs://ibd-iitm/week_6/customer_updates.csv`

Keeping these files in GCS allows the Dataproc job to read them directly
from cloud storage."

**Demonstrate:** - Open each filename in GCS. - If practical, preview or
download one file to show its column headings. - Point out the three
datasets and their purpose.

## 5. Sequence of actions performed

**Show:** Move from the GCS input folder to the Dataproc cluster, then
Cloud Shell and the Jobs page.

**Say:**

"After preparing the input data in GCS, I created and started the
Dataproc cluster.

Once the cluster was ready, I prepared the Python script named
`assignment.py`. The script reads the input CSV files from their GCS
paths and registers the data so that SparkSQL can query it.

I then submitted the script as a Dataproc job to the `week6` cluster in
the `europe-west1` region.

The job runs on the Dataproc environment. The driver executes the
script, SparkSQL processes the queries, and the results are written back
to GCS.

I can monitor the job from the Dataproc Jobs page. A successful job
status indicates that the submitted job completed. I also inspect the
driver output and logs to validate the query results and execution."

**Demonstrate:** - Show the `assignment.py` file in Cloud Shell or the
editor. - Show the Dataproc Jobs page. - Open the successful job
details. - Point out the job status, cluster, region, and driver
output/logs.

**If demonstrating a fresh execution:** submit the same script to the
existing cluster using the submission method you used during the
assignment. Show the new job appearing in the Jobs list and wait for its
status to become successful. Do not claim a job is running live if you
are only showing an earlier completed job.

## 6. Explanation of `assignment.py` and SQL logic

**Show:** Open `assignment.py`. Scroll through it in sections. Avoid
scrolling too quickly.

**Say:**

"Now I will explain the main sections of the Python script.

### A. Spark session and input loading

The script starts by creating or obtaining a Spark session. This is the
entry point through which the driver communicates with Spark.

Next, it reads the three CSV files from their GCS paths. The CSV headers
are used to identify the column names, and the data is made available
through temporary SQL views.

A temporary view allows me to refer to the loaded data using SQL
table-like names. These views are available during the Spark application
and do not permanently modify the original CSV files.

### B. Aggregation query 1 --- Top five customers

The first query groups transaction records by customer, calculates the
sum of `transaction_amount` for each customer, sorts the totals in
descending order, and selects the first five customers.

This identifies the customers with the highest total transaction value.

The important SQL operations are `GROUP BY`, `SUM`, `ORDER BY DESC`, and
`LIMIT 5`.

### C. Aggregation query 2 --- Customers per city

The second query uses the customer master data and groups customers by
city.

It calculates the number of customers in each city using `COUNT`.

This gives a city-wise distribution of customers.

### D. Aggregation query 3 --- Average transaction value

The third query calculates the average of `transaction_amount` across
all transaction records using the SQL `AVG` function.

This provides one overall average transaction value.

### E. SCD Type I

SCD Type I updates an existing customer record with the latest values.
It does not preserve the previous value as a separate historical record.

In this assignment, the original Customer Master is compared with
Customer Updates using customer ID.

Where an updated customer value is available, the updated value is used.
Otherwise, the existing value is retained.

The result is the Type I customer master state. The old value is
overwritten in the resulting table, so the previous version is not
retained as a historical row.

### F. SCD Type II

SCD Type II preserves history.

When a customer record changes, the previous version is retained as a
historical record. Its current flag is changed to indicate that it is no
longer current, and its expiry date is set according to the change date.

A new record is then created using the updated customer details. The new
record receives the new effective date, an open-ended expiry date, and a
current flag indicating that it is the active version.

In this way, one customer can have multiple records representing
different versions over time.

The script combines the historical records and the latest records to
create the Type II output.

### G. Before-and-after previews and output writing

The script prints table previews and validation information to the
driver logs. This helps demonstrate the original state and the
transformed state.

Finally, each query result and each SCD result is written to its own GCS
output directory in CSV format."

**Demonstrate in the code:** - Spark session setup. - The three GCS
input paths. - CSV loading and temporary view registration. - The three
aggregation SQL queries. - SCD Type I SQL logic. - SCD Type II
historical/current record logic. - Preview/logging statements. - CSV
output-writing section.

**Important accuracy note:** Explain the code that is actually present
in your `assignment.py`. Do not claim that the script uses a SQL
`MERGE`, a permanent Hive table, or a particular transaction mechanism
unless that operation is visibly implemented in the file.

## 7. Errors encountered and how they were resolved

**Show:** If possible, open the earlier failed Dataproc job details and
then the successful job details. Keep this section brief.

**Say:**

"During the initial execution, I encountered a Dataproc job failure
related to an Iceberg REST Catalog access error. The error was reported
as a `ForbiddenException` while the job was trying to access the input
data.

I examined the job logs to identify where the failure occurred, reviewed
the job setup and input access, and corrected the execution setup before
running the job again.

After the correction, I submitted the job again and verified that it
completed successfully.

I also validated the SCD Type II output carefully. This was important
because Type II must preserve the original customer values in historical
records. Simply replacing the old values would defeat the purpose of
maintaining history.

The final output was checked for the expected record counts and
current-record flags."

**Demonstrate:** - If available, show the earlier failed job and its
error message. - Show the successful job details afterwards. - Show the
final SCD Type II output or its validation logs.

Do not invent a specific permission change or configuration fix if you
cannot show it in the logs or remember the exact change. Describe only
what you actually corrected.

## 8. Working demonstration of the pipeline in GCP

**Show:** Dataproc Jobs → successful job details → driver output/logs.

**Say:**

"Now I will demonstrate the completed pipeline in the Google Cloud
environment.

The successful Dataproc job is visible here. Its status is successful,
which confirms that the Spark application completed.

I will now inspect the driver output. The logs contain the printed query
results and table previews generated by the script.

This is important because the assignment requires the outputs to be
printed or logged in the driver logs, not just written to storage.

The job has processed the transaction data, generated the aggregation
results, applied both SCD approaches, and written the outputs to GCS."

**Demonstrate:** - Point to the successful job status. - Open the driver
output/logs. - Scroll to the aggregation results. - Show the Type I and
Type II previews and validation counts. - Show the output-writing
messages, if present.

## 9. Output files and validation

**Show:** Cloud Storage → `ibd-iitm` → `week_6` → `output/`.

**Say:**

"All generated results are stored in Google Cloud Storage under:

`gs://ibd-iitm/week_6/output/`

The output is organised into five directories:

1.  `top_5_customers`
2.  `customers_per_city`
3.  `avg_transaction`
4.  `scd_type1`
5.  `scd_type2`

There are six CSV output files in total because the SCD Type I and Type
II results also include their respective before-and-after states.

The aggregation outputs contain the top five customers, city-wise
customer counts, and the overall average transaction value.

The SCD Type I outputs allow us to compare the original customer master
with the updated version where old values are overwritten.

The SCD Type II outputs allow us to compare the original state with the
versioned customer records, where historical records are retained and
new current records are added.

The validation checks for this dataset show:

-   The original Customer Master contains 10 records.
-   The Customer Updates dataset contains 5 updates.
-   The SCD Type I result contains 10 customer records.
-   The SCD Type II result contains 15 records: 10
    historical/current-version records from the original master plus 5
    new versions, with 10 records marked current in the final versioned
    table.

The aggregation results also include the top customer `c003`, with a
total transaction amount of `150367`, and an overall average transaction
value of approximately `4963.37`.

I have also downloaded the output files for inclusion in the assignment
submission."

**Demonstrate:** - Open all five output directories. - Show the CSV part
files. - Preview or download representative aggregation, Type I, and
Type II CSVs. - Show the local submission folder containing the Python
script, README, and downloaded outputs.

**Note:** Spark commonly writes CSV output as a directory containing one
or more `part-*.csv` files and metadata. That is expected; the output
directory itself is the query result location.

## 10. Learnings from the assignment

**Show:** Return to the assignment title or a simple closing slide.

**Say:**

"This assignment helped me understand how a cloud-based data processing
pipeline works.

My key learnings are:

1.  I learned how to use Google Cloud Storage as a central location for
    input and output data.
2.  I learned how to configure and use Google Cloud Dataproc for running
    Spark jobs.
3.  I practised writing SparkSQL queries for aggregation and analysis.
4.  I understood the difference between SCD Type I and Type II.
5.  I learned why historical data preservation is important in a
    customer master system.
6.  I learned how to inspect Dataproc job status and driver logs for
    debugging.
7.  I learned how to validate results and store generated CSV outputs
    back in GCS.

Overall, this assignment gave me practical experience in building and
validating a data-processing workflow using Google Cloud, Dataproc,
Spark, SparkSQL, and Cloud Storage.

Thank you."

------------------------------------------------------------------------

# Suggested recording timeline

  Video section                          Approximate time
  ------------------------------------ ------------------
  Introduction and problem statement           0:00--0:45
  Approach and architecture                    0:45--1:30
  GCP and Dataproc configuration               1:30--2:30
  Input datasets                               2:30--3:15
  Sequence of actions                          3:15--4:00
  Code and SQL explanation                     4:00--7:00
  Errors and resolution                        7:00--7:45
  Successful job and logs                      7:45--8:45
  Output files and validation                 8:45--10:00
  Learnings and conclusion                   10:00--10:45

# Final submission checklist

-   [ ] `assignment.py` --- Spark job source code.
-   [ ] Downloaded aggregation CSV outputs.
-   [ ] Downloaded SCD Type I and Type II CSV outputs, including
    before/after states.
-   [ ] Screenshot of successful Dataproc job details and driver logs.
-   [ ] Screencast covering all the requested evaluation points.
-   [ ] Submission through the official Week 6 assignment form.

**Submission form:**\
https://docs.google.com/forms/d/e/1FAIpQLSdBWtDGPo-wuKDMwwRTxVIw8201ST5DTLRKWlOZCvab2gYlFA/viewform?usp=send_form

## Final reminders

-   Keep the video focused on the assignment; avoid unrelated GCP
    settings.
-   Show actual pages and actual output files rather than only
    describing them.
-   Make sure the driver logs are readable in the recording.
-   Do not expose credentials, access tokens, or personal account
    details.
-   Do not state that a fresh run happened unless you actually submit
    and complete one during the recording.
-   Verify the final SCD Type II CSV before recording the explanation of
    historical and current records.
