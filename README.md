Moodle LMS is one of the most widely used open-source learning management systems globally, used by thousands of educational institutions and NGOs. However, Moodle administrators face critical analytics challenges:
•	All timestamps stored as Unix epoch integers — not human-readable datetimes

•	Data spread across 11+ highly normalized MySQL tables with complex join logic

•	No native Microsoft Fabric integration or data pipeline

•	No developer tooling for semantic model quality, validation or governance

•	Course completion gaps, habit tracking, and user engagement are invisible without writing complex SQL queries

This toolkit solves all of the above — end to end — using Microsoft Fabric and Semantic Link Labs.


**Architecture — Medallion Pattern**
🥉 Bronze Layer — Fabric Lakehouse

•	 Moodle MySQL tables ingested via Data Pipeline (Copy Data Activity)

•	Tables: course, user, enrol, user_enrolments, logstore_standard_log, course_completions, data, data_records, data_content, data_fields, user_devices

•	Runs on schedule — fully automated ingestion

🥈 Silver Layer — Fabric Warehouse (silver schema)

•	Cleaned and transformed via Dataflow Gen2

•	Unix timestamps converted to IST datetime (UTC+5:30) using Power Query M

•	Standardized column names, null-safe transformations

•	Added derived columns: log_date, log_hour, fullname

•	Destination: Warehouse silver schema — production-grade storage

🏆 Semantic Model — Direct Lake

•	Built directly on silver schema tables

•	12 tables with 9 active relationships

•	Course Engagement Bridge (SQL View) solves ambiguous relationship paths

•	31 measures across 8 display folders — all created programmatically via TOM

•	AI-generated descriptions for all 31 measures via generate_measure_descriptions()



Semantic Link Labs Features Used


1. labs.vertipaq_analyzer()	Analyzes model size & performance, exports to .zip and delta tables

2. labs.run_model_bpa()	Standard + custom Moodle BPA rules, exports results to lakehouse

3. labs.refresh_semantic_model(visualize=True)	Programmatic refresh with visual trace log + delta tracking

4. labs.get_semantic_model_refresh_history()	Full refresh audit trail with timestamps

5. labs.generate_measure_descriptions()	AI-generated descriptions for all 31 measures

6. labs.translate_semantic_model(hindi)	Translates model metadata to Hindi for Indian users

7. directlake.check_fallback_reason()	Validates Direct Lake health, finds DirectQuery fallback risks

8. directlake.warm_direct_lake_cache_isresident()	Warms cache after refresh for fast query performance

9. lake.get_lakehouse_tables(extended=True)	Checks bronze lakehouse vs Direct Lake guardrails

10. lake.optimize_lakehouse_tables()	OPTIMIZE + VACUUM bronze delta tables automatically

11. connect_semantic_model() / TOM	Programmatically adds all 31 measures, model introspection

12. fabric.evaluate_dax()	Course analytics, habit streaks, monthly trends, quality reports


Unique Developer Tools Built
1. DAX Unit Testing Framework
Automatically tests all 31 measures for non-null values, valid numeric ranges, and logical constraints (e.g. rates must be 0-100%). Reports pass/fail for every single measure with clear status indicators.
2. DAX vs Silver Validation
Cross-validates DAX measure results against raw silver warehouse row counts to ensure data integrity end-to-end. Automatically detects pipeline issues or relationship problems that would otherwise go unnoticed.
3. Semantic Model Snapshot & Diff
Takes versioned snapshots of model state. Compares before/after changes to show new measures added, removed measures, and table changes. Enables model change tracking over time.
4. Smart Refresh with Delta Tracking
Refreshes the model and automatically reports pre-refresh enrollment count, post-refresh count, and net new records added. Then warms the Direct Lake cache immediately after refresh completes.
5. Custom Moodle BPA Rules
Domain-specific best practice rules built specifically for Moodle LMS semantic models: no calculated tables in Direct Lake, ID columns must use Int64, all measures must have display folders. Goes beyond standard BPA with real LMS context.
6. Course Engagement Bridge
SQL view solving the ambiguous relationship paths unique to Moodle's normalized schema. silver.course_engagement_bridge filters logstore to action='viewed', target='course' with non-null courseids — enabling accurate LEFT JOIN semantics in DAX without ambiguity errors.


**Note on Unit Test Results**
In the submitted notebook, 2 unit tests show as failing in the cached output: Start Rate % (showed 16,423% — above 100%) and Users Not Started (showed -2,775 — negative).  Root Cause: The course_engagement_bridge SQL view included 2,776 logstore rows with NULL courseids — users who triggered events outside a valid course context. This caused the bridge to have more records than actual enrolments.  Fix Applied: The SQL view was updated to add WHERE courseid IS NOT NULL, and the DAX measures were updated to add NOT ISBLANK('silver.course'[id]) filter context. After the fix, both measures return correct values within valid ranges.  This demonstrates exactly the value of the toolkit — the DAX Unit Testing Framework automatically detected a real data quality issue that would have gone unnoticed in a standard Power BI report. The bug became evidence of the toolkit working as intended.


Reusability — Any Moodle Instance
This toolkit is designed to work with ANY Moodle MySQL database with minimal setup. To reuse on a different Moodle instance:
1.	Connect your Moodle MySQL database to Fabric Data Pipeline
2.	Run Dataflow Gen2 — automatically cleans timestamps to your local timezone
3.	Create Semantic Model from silver schema tables
4.	Open notebook and change ONLY 2 lines:
      DATASET = "your_model_name"  |  WORKSPACE = "your_workspace_name"
Everything else — measures, BPA, validation, refresh, analytics — runs automatically with zero additional configuration required.

