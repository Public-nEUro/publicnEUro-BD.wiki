# What are the different database tables?

The database contains the following tables:

-   `api_calls` - for logging all calls to the API
-   `country` - all countries
-   `dataset` - all datasets
-   `history` - for storing all changes made to the database
-   `institution` - all institutions
-   `institution_scc` - which institutions have accepted which SCCs
-   `scc` - all SCCs
-   `user` - all users
-   `user_dataset` - access requests

# What are the rules/link between tables?

Some of the tables are linked using a foreign key to the `id` column of another table:

-   `dataset` - links to a specific `scc`
-   `institution` - links to a specific `country`
-   `institution_scc` - links to a specific `institution` and `scc`
-   `user` - links to a specific `institution`
-   `user_dataset` - links to a specific `user` and `dataset`
