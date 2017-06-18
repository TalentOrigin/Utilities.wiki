
In many use cases, large amounts of data come from third-party providers and that data isn’t always 100% reliable. The first line of defence are schemas that allow us to validate if the data provider is sending us the data in the right format—that is, the right number of columns and the data types that go into those columns.
However, schemas only get you half the way to that goal, because although the providers may be sending you everything in the right format you may still see odd things like:
•	More than half of all the values are empty or null
•	The data load is 10x smaller or larger than expected
•	Distribution of activity normally seen in the data is off by a factor that warrants review
•	In a field that must have all unique values, there is a duplicate
Data validation framework helps you evaluate data quality by retrieving the following information about every column in your data:
•	# of empties values
•	# of nulls,
•	Total # or records
•	# of unique values
•	If the field is a number field then get the Min, Max, Sum, and Avg for the column
•	The top-N most commonly appearing values along with their # of appearances (to derive their cardinality)



Data validation framework, is an alternative for manual QA validation. Framework consumes a configuration/properties file as an input which can have any type and any number of validations. Validations are done based on the SQL queries. Each validation will have two queries:
1.	Source Query
2.	Target Query
Framework compares data that is fetched from source query and target query and returns status of the validation as either “SUCCCES” or “FAILURE”.

Framework leverages Apache Spark internally for fetching and validating the data from data sources, therefore providing faster fetch and faster comparison of data compared to other means.

Data sources for the framework can be of either a JDBC DB (Oracle, Teradata, MySQL) or Hive DB (Hive Tables).

Any type of SQL Queries that are supported by data sources can be used with the framework. Suppose while trying to fetch data from TeraData data source, SQL query that’s provided should follow TeraData SQL. Validation checks like counts, distinct counts, null counts, min and max values and other statistical checks can be performed with data validation framework.

Data Validation framework, as a basic validation performs below statistical checks between source and target once appropriate SQLs are provided for data to be compared:
1.	Count
2.	Mean
3.	Standard deviation
4.	Min
5.	Max
Along with these basic validations, framework can perform any type of validation by fetching data using SQL queries provided.
