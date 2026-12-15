# Gemma's SQL Style Guide
Gemma's SQL Style Guide describes our SQL, dbt and jinja2 templating approach. We like to discuss new styles and approaches, but this guideline should be used by everyone in Gemma Analytics for internal and client projects. Exceptions can be made where a client follows their own style, in which case following their SQL style may be more appropriate.

This style guide is already quite long and still cannot cover every intricacy or special case. In general, the reason to have a SQL style guide is to
- Make our SQL easily readable for ourselves and clients
- Increase development speed by
  * reducing time spent thinking about formatting (it's pre-determined)
  * reducing time spend deciphering SQL, whether in PRs or reading your own old code
  * avoiding slips because missing keywords etc. become more obvious

Therefore, if you are unsure about the formatting, try to format it in a way that appears most suitable for the above.


## Table of contents
* [Example](#example)
* [SQL Guidelines](#sql-guidelines)
  + [General conventions](#general-conventions)
    - [Keywords](#keywords)
    - [Name conventions](#name-conventions)
    - [Table name conventions](#table-name-conventions)
  + [Line conventions](#line-conventions)
    - [Single line vs multiple line queries](#single-line-vs-multiple-line-queries)
    - [Line character limit](#line-character-limit)
    - [Line alignment](#line-alignment)
    - [When alignment](#when-alignment)
    - [Where alignment](#where-alignment)
    - [Line order conventions](#line-order-conventions)
  + [Join conventions](#join-conventions)
    - [Join general conventions](#join-general-conventions)
  + [Group conventions](#group-conventions)
    - [Group by style](#group-by-style)
    - [Lateral column aliasing](#lateral-column-aliasing)
  + [CTEs (Common Table Expressions)](#ctes-common-table-expressions)
  + [Small things](#small-things)
    - [Equations](#equations)
    - [Parenthesis](#parenthesis)
    - [Long list](#long-list)
    - [Long nested functions](#long-nested-functions)
    - [Window functions](#window-functions)
* [Linting SQL using SQLFluff](#formatting-sql-using-sqlfluff)
* [dbt Guidelines](#dbt-guidelines)
  + [Project structure](#project-structure)
  + [Model naming](#model-naming)
  + [Model configuration](#model-configuration)
  + [Modeling](#modeling)
  + [Keys and ids](#keys-and-ids)
  + [Dates and timestamps](#dates-and-timestamps)
  + [Incremental models](#incremental-models)
  + [Snapshots](#snapshots)
  + [Manual fixes](#manual-fixes)
  + [Testing](#testing)
  + [Documentation](#documentation)
  + [YAML Style Guide](#yaml-style-guide)
  + [Jinja Style Guide](#jinja-style-guide)

## Example

Here's a general query example including most guidelines to show a typical query at Gemma Analytics.

```sql
WITH users AS (

  SELECT * FROM {{ ref('raw_users') }}

), accounts AS (

  SELECT * FROM {{ ref('raw_accounts') }}

), number_of_accounts AS (

  SELECT
      user_id
    , created_date
    , COUNT(account_id) AS account_count

  FROM accounts
  GROUP BY 1, 2

), final AS (

    SELECT
        users.user_id
      , users.type
      , users.group
      , users.created_date
      , na.account_count
      , NOT (users.type = 'removed' AND users.group = 'not_available') AS is_active
      , ROW_NUMBER() OVER (
          PARTITION BY users.user_id
          ORDER BY users.created_date ASC
        ) AS user_rank
      , {{ some_dbt_macro() }} AS some_field

    FROM users
      LEFT JOIN number_of_accounts AS na
        ON na.user_id = users.user_id
        AND na.created_date = users.created_date
    WHERE users.type != 'test'
      AND users.group IN (
          'Germany'
        , 'USA'
        , 'France'
      )
    ORDER BY users.created_date DESC

)

SELECT * FROM final
```

## SQL Guidelines

### General conventions

#### Keywords

  * Use uppercase for SQL keywords and functions (better 1st sight separation)
  * Don't use keywords for CTEs, tables, field names, and aliases (exception: `final` for the final CTE)


```sql
-- Good
SELECT
    type
  , COUNT(*) AS amount

FROM test
WHERE type = 'test'
GROUP BY 1

-- Bad
select
    type
  , count(*) as amount

from test
where type = 'test'
group by 1
```

#### Name conventions

  * Don't use reserved keywords such as `join`, `from`, etc.
  * Use snake_case (all lowercase, only letters and underscores, starting with a letter)
  * Rename fields if source tables do not adhere to these naming conventions
  * Every table must define its primary key explicitly from the start using a descriptive name like `user_id`, `item_id`, etc.
  * Naming should be consistent across the repo to clearly identify the origin of each field.
  * Renaming should be on the lowest dbt model level -> base models
  * Boolean fields should be appropriately prefixed, e.g. with `is_`, `has_`, `was_`, `does_`, `can_` or `should_`
  * Date fields should be suffixed with `_on` or `_date`
  * Timestamp fields should be suffixed with `_at`
  * Timestamp or date fields truncated to a period (e.g. year, quarter, month) should be suffixed with that period, e.g. `_month`
  * Duration fields should be suffixed with their unit: `_seconds`, `_minutes`, `_hours`, `_days`
  * On a history model, a field that holds today's value on every row should be prefixed with `current_`. Without the prefix, a filter on the field looks like a filter per period, but it removes the whole entity.
  * Write all names of a project in one language. In a German project, use the German form of the prefixes and suffixes above, so that no name mixes two languages:

    | Field type | English | German |
    | --- | --- | --- |
    | Boolean | `is_`, `has_`, `was_`, `does_`, `can_`, `should_` | `ist_`, `hat_`, `war_`, `kann_`, `soll_` |
    | Date | `_on`, `_date` | `_am`, `_datum` |
    | Timestamp | `_at` | `_um` |
    | Truncated period | `_month`, `_quarter`, `_year` | `_monat`, `_quartal`, `_jahr` |

    Write umlauts and ß as `ae`, `oe`, `ue` and `ss`, e.g. `stueckzahl`, `groesse`, `strasse`.

  * Always use `AS` to explicitly alias column names

```sql
-- Good: field names
SELECT
    user_id AS id -- primary key
  , is_active -- type: boolean
  , signup_on -- type: date
  , churn_date -- type: date
  , created_at -- time: timestamp with time zone

FROM users

-- Good: field names in a German project
SELECT
    kunde_id AS id -- primary key
  , ist_aktiv -- type: boolean
  , beginn_datum -- type: date
  , erstellt_um -- type: timestamp with time zone

FROM kunden

-- Bad: German names with English prefixes and suffixes
SELECT
    kunde_id AS id
  , is_aktiv
  , beginn_date
  , erstellt_at

FROM kunden

-- Good: base/raw model field renamings
SELECT
    "Id" AS id
  , "user-type" AS user_type
  , "createdAt" AS created_at

FROM {{ source('example_db', 'users') }}

-- Good
SELECT
      id
    , email
    , TIMESTAMP_TRUNC(created_at, month) AS signup_month

FROM users

-- Bad
SELECT
      user_id
    , "Email"
    , "createdAt" AS created_date -- timestamp with time zone with wrong naming!
    , TIMESTAMP_TRUNC(created_at, month) signup_month

FROM users
```

#### Table name conventions

* Base/Raw tables/models should be a plural case of the noun, but if not at the very least it should be consistent throughout a repository
* If table or CTE names are not concise, use reasonable and short aliases in queries
* If joining the same tables multiple times, try to use aliases relating to the business logic

```sql
-- good: table names
SELECT * FROM users
SELECT * FROM visit_logs

-- bad: table names
SELECT * FROM user
SELECT * FROM visitLog

-- good: aliasing
SELECT
    users.name
  , SUM(chrg.amount) AS total_revenue

FROM users
  LEFT JOIN user_charges AS chrg
    ON chrg.user_id = users.user_id
GROUP BY 1

-- bad: aliasing
SELECT
    u.name
  , COUNT(c.type) AS total_revenue

FROM users u
  LEFT JOIN charges c
    ON c.user_id = u.user_id
GROUP BY 1

-- good: aliasing with multiple instances of the same table
SELECT
    managers.name AS manager_name
  , employees.name AS employee_name

FROM users AS managers
  LEFT JOIN users AS employees
    ON employees.manager_id = managers.id
WHERE employees.id IS NOT NULL
```

#### Comments

* One-line comments should use the double-dash syntax
* Multi-line comments should use the multi-line syntax with a start and end row
* When writing Jinja in dbt, use Jinja multi-line comments for Jinja-related comments and use SQL comments for SQL-related comments; never use SQL comments in macros!

```sql
-- This is a single-line comment
/*
 *  Multi-line comments are beautiful if you use this syntax instead of multiple
 *  single-line comments or, heaven forbid, starting and ending your multi-line
 *  comment in the same line.
 */

-- two single-line comments
-- are not desirable

/* this is not wanted, either */

/* You could start right away, but it is a matter of beauty and readability to not
start in the first line and use beginning of each line to mark the comment */

{# This is a single-line Jinja comment - use the multi-line syntax #}

{#
 #  Multi-line Jinja comments are the same syntax but use the same multi-line
 #  comment style. You must not use SQL comments in macros because that would
 #  potentially cause issues if the macro is called in a comment!
 #}

```

### Line conventions

#### Single line vs multiple line queries

##### Single Line Queries

  * Only use single lines when there is no complexity and everything or only one field is selected

```sql
-- Good
SELECT * FROM users

-- Good
SELECT user_id FROM users

-- Good
SELECT COUNT(*) FROM users

-- Bad
SELECT user_id, CASE WHEN 1 = 1 THEN 1 ELSE 0 END AS test FROM users
```

##### Multi-Line Queries

  * New line for every SQL keyword
  * New line for every selected field

```sql
-- Good
SELECT
    user_id
  , type
  , created_at

FROM users

-- Good
SELECT DISTINCT -- exception: DISTINCT can directly follow a SELECT
  type

FROM users
WHERE email = 'example@domain.com'
ORDER BY 1 DESC

-- Good
SELECT
    type
  , COUNT(*) AS amount

FROM users
GROUP BY 1

-- Bad
SELECT user_id, type, created_at
FROM users WHERE type = 'test'

-- Bad
SELECT user_id,
    type
FROM users
```

#### Line character limit

  * As in other code languages use 88 characters per line limit ([here is an article on why we should stick to 88 characters](https://nickjanetakis.com/blog/80-characters-per-line-is-a-standard-worth-sticking-to-even-today) - we prefer 88 over 80, though, as that tends to reduce linebreaks significantly and is still reasonable)


```sql
-- Good: each line is less than 88 characters
SELECT
    user_id
  , type
  , created_at
  , CASE
      WHEN 1 = 1 THEN 'test' ELSE 'error'
    END AS test_field

  FROM users

-- Bad: more than 88 characters
SELECT
    user_id
  , type
  , created_at
  , CASE WHEN this_long_field_name = some_other_field THEN 'test' ELSE 'error' END AS test_field
FROM users
```

#### Line Alignment

  * Left align SQL keywords
  * Field names and field calculations are indented
  * Sub-keywords that belong to a keyword group are also indented
  * Indent with spaces, never with tabs
  * In a list of selected fields, the leading comma sits 2 spaces in and each field name sits 4 spaces in, so that the field names line up
  * Other nested lines (joins under `FROM`, conditions under `WHERE`) are indented by 2 spaces


```sql
-- Good: aligment
SELECT
    user_id
  , email

FROM users
WHERE email LIKE '%@gmail.com'

-- Bad: the first field is aligned with the commas
SELECT
  user_id
  , email

FROM users
WHERE email LIKE '%@gmail.com'

-- Bad
SELECT user_id, email
  FROM users
 WHERE email LIKE '%@gmail.com'
```

#### When alignment

  * Each `WHEN`/`ELSE` of a `CASE` statement should be on its own line.
  * The `THEN` can be on the same line as the `WHEN` keyword if it fits the 88 characters limit
  * The conditions of one `WHEN` stay on one line when they fit the 88 characters limit. Only a longer condition puts each `AND`/`OR` on its own indented line


```sql
-- Good:
SELECT
    event_id
  , CASE
      WHEN event_name = 'viewed_homepage' THEN 'Homepage'
      WHEN event_name = 'viewed_editor' THEN 'Editor'
      ELSE 'Other'
    END AS page_name

FROM events

-- Good: the conditions fit on one line
SELECT
    event_id
  , CASE
      WHEN event_name = 'viewed_homepage' OR event_name = 'home' THEN 'Homepage'
      WHEN event_name = 'viewed_editor' AND type = 'edit' THEN 'Editor'
      ELSE 'Other'
    END AS page_name

FROM events

-- Good: a condition that does not fit on one line
SELECT
    event_id
  , CASE
      WHEN event_name = 'viewed_homepage'
        OR (event_name = 'home' AND event_source = 'mobile_application')
        OR event_name = 'landing_page_redirect'
        THEN 'Homepage'
      ELSE 'Other'
    END AS page_name

FROM events

-- Bad
SELECT
    event_id
  , CASE WHEN event_name = 'viewed_homepage' OR event_name = 'home'
    THEN 'Homepage'
        WHEN event_name = 'viewed_editor' AND type = 'edit 'THEN 'Editor'
        ELSE 'Other'
    END AS page_name

FROM events
```

#### Where alignment
* The first condition is on the same level as the `WHERE` keyword
* Each subsequent condition starts with one indentation and the logical operator
* For multiple `OR` conditions try to use the `IN` operator if possible
* Boolean special rules
  - fields can be used without comparison IF their naming is appropriate (e.g. is_active)
  - Write a negation the way it reads: `name IS NOT NULL` instead of `NOT name IS NULL`, and `type != 'test'` instead of `NOT type = 'test'`
* Use parentheses abundantly - too many parentheses are better than too few
* Readability is key - if in doubt, and especially if getting complex, choose what's most readable and add comments wherever possible


```sql
-- good
SELECT
  *

FROM users
WHERE user_id = 1234

-- good
SELECT
  *

FROM users
WHERE created_at >= '2019-01-01' -- [add a comment why excluding them here]
  AND type != 'test'
  AND is_active -- no need to write = TRUE
ORDER BY user_id ASC

-- bad
SELECT
  *

FROM users
WHERE created_at >= '2019-01-01' AND NOT type = 'test' AND is_active = true
ORDER BY user_id ASC

-- good
SELECT
  *

FROM users
WHERE created_at >= '2019-01-01'
  AND user_id IN (1234, 2345, 3456, 4567)
ORDER BY user_id ASC

-- bad: multiple ORs
SELECT
  *

FROM users
WHERE
  created_at >= '2019-01-01' AND (
  user_id = 1234 OR
  user_id = 2345 OR
  user_id = 3456 OR
  user_id = 4567)
ORDER BY user_id ASC
```

#### Line order conventions

* Primary key first
* Foreign keys second
* Attributes next (try to logically group them)
* Metrics at the end
* Optional: Aggregations are separated by an empty line and added at the end


```sql
-- Good
SELECT
      user_id
    , type_id
    , name
    , is_active
    , is_deleted
    , created_at
    , signup_date
    , COUNT(hits) AS number_of_hits
    , MIN(hit_created_at) AS first_event_date

FROM events
GROUP BY 1,2,3,4,5,6,7

-- Good
SELECT
      user_id
    , type_id
    , name
    , is_active
    , is_deleted
    , created_at
    , signup_date

    , COUNT(hits) AS number_of_hits
    , MIN(hit_created_at) AS first_event_date

FROM events
GROUP BY 1,2,3,4,5,6,7

-- Bad
SELECT
      signup_date
    , type_id
    , MAX(hit_created_at) AS first_event_date
    , created_at
    , name
    , user_id
    , is_active
    , COUNT(hits) AS number_of_hits
    , is_deleted


FROM users
GROUP BY 1,2,4,5,6,7,9
```

### Join conventions

#### Join general conventions

* All `JOIN`s are `LEFT JOIN`s
* If we use `INNER JOIN`, we make it explicit (`INNER JOIN` instead of just `JOIN`), and add a comment why - remember, all `JOIN`s are `LEFT JOIN`s @ Gemma unless there is a specific reason to do otherwise! (to avoid `NULL`s doesn't count as a reason: if `NULL`s are not allowed, you must test for it instead of forcing it)
* If we use the `CROSS JOIN`, we make it explicit and add a comment, except for `JSONB` functions such as `JSONB_ARRAY_ELEMENTS()`, which can be cross-joined using the comma notation
* Naming of aliases, see [Table name conventions](#table-name-conventions)
* In a query with two or more tables, qualify every column with its table name or alias
* `JOIN`s are part of the `FROM` keyword group and must be indented accordingly
* All join conditions have their own line, and the joined table's columns always appear on the left side of any condition
* Because our primary keys are usually called `id`, we rarely use the `USING` keyword, but if we do, it is in a new line and indented

```sql
-- Good
SELECT
    users.name
  , COUNT(pm.method_id) AS number_of_payment_methods

FROM users
  LEFT JOIN payment_methods AS pm
    ON pm.user_id = users.user_id
GROUP BY 1

-- Good
SELECT
    users.name

  , COUNT(pm.method_id) AS number_of_payment_methods

FROM users
  LEFT JOIN payment_methods AS pm
    USING(user_id)
GROUP BY 1

-- Good
SELECT
    managers.name
  , employees.name

FROM users AS managers
  LEFT JOIN users AS employees
    ON employees.manager_id = managers.id
    AND employees.branch != managers.branch
WHERE employees.id IS NOT NULL

-- Bad
SELECT
    u.name

  , COUNT(p.method_id) AS number_of_payment_methods

FROM users u
JOIN payment_methods p ON u.user_id = p.user_id
GROUP BY 1
```

### Group conventions

#### Group by style

  * If at all possible, group by referencing the column position(s) with integers
  * Have a read: [group-by-1](https://www.getdbt.com/blog/write-better-sql-a-defense-of-group-by-1)
  * In very rare cases it may be necessary to add a field name to the `GROUP BY` fields, in that case add the explicit column name after the integers


```sql
-- Good
SELECT
    created_date
  , type
  , COUNT(*) AS users_count

FROM users
GROUP BY 1, 2

-- Acceptable, but not preferred
SELECT
    created_date
  , user_id
  , COUNT(*) AS users_count

FROM users
GROUP BY created_date, user_id

-- Bad
SELECT
      created_date
    , type
    , COUNT(*) AS users_count

FROM users
GROUP BY 1, type
```

#### Lateral column aliasing

  * Take advantage of lateral column aliasing when grouping by name


```sql
-- Good
SELECT
    TIMESTAMP_TRUNC(created_at, year) AS signup_year
  , COUNT(*) AS total_users

FROM users
GROUP BY 1

-- Bad
SELECT
    TIMESTAMP_TRUNC(created_at, year) AS signup_year
  , COUNT(*) AS total_users

FROM users
GROUP BY TIMESTAMP_TRUNC(created_at, year)
```

### CTEs (Common Table Expressions)

* Use CTEs instead of subqueries whenever at all possible - subqueries are less readable and cannot be reused
* First-level CTEs start and end with an empty line
* An empty line separates the last selected field from `FROM`
* Give your CTEs meaningful names - you can always alias them later if the CTE name is long

```sql
-- Good
WITH test_users AS (

  SELECT
    *

  FROM {{ ref('users') }}
  WHERE type = 'test'

)

SELECT COUNT(*) FROM test_users

-- Bad
SELECT
  COUNT(*)

FROM (
  SELECT
    *
  FROM {{ ref('users') }}
  WHERE type = 'test'
)
```

* Starting and closing CTE parentheses are on the same line if you have multiple CTEs (easier to out-comment)
* dbt: Always have clean "import" CTEs that consist just of a reference to other dbt models at the start - this way you make it clear which models are references, and the sources are reusable for different calculations within the query
* An import CTE uses `SELECT *` only when the model needs all or most of the columns. Otherwise the import CTE selects the columns that the model uses
* End a model with a CTE called `final` and `SELECT * FROM final`
* The `final` CTE lists every column by name. Other CTEs may use `SELECT *` to pass columns through


```sql
-- Good
WITH orders AS(

  SELECT * FROM {{ ref('orders_model') }}

), revenue AS(

  SELECT
      user_id
    , SUM(revenue) AS rev_per_id

  FROM orders
  GROUP BY 1

), total AS(

  SELECT
      user_id
    , COUNT(*) AS total_by_id

  FROM orders
  GROUP BY 1

), final AS(

  SELECT
      orders.order_id
    , orders.user_id
    , orders.type
    , revenue.rev_per_id
    , total.total_by_id

  FROM orders
    LEFT JOIN revenue
      ON revenue.user_id = orders.user_id
    LEFT JOIN total
      ON total.user_id = orders.user_id
  WHERE orders.type != 'test'

)

SELECT * FROM final

-- Bad
WITH
sum_agg AS(

  SELECT
    id
    , SUM(revenue) AS rev_per_id

  FROM {{ ref('source') }}
  GROUP BY 1

),

count_agg AS(

  SELECT
    id
    , COUNT(*) AS total_by_id

  FROM {{ ref('source') }}
  GROUP BY 1

)

SELECT
source.id
, sum_agg.rev_per_id
, count_agg.total_by_id

FROM {{ ref('source') }}
LEFT JOIN sum_agg ON source.id = sum_agg.id
LEFT JOIN count_agg ON source.id = count_agg.id
WHERE source.type != 'test'
```


### Small things

#### Equations

* Use `a != b`, never `a <> b` (simply because its more readable)


```sql
-- Good
SELECT
  COUNT(*) AS real_users_count

FROM users
WHERE type != 'test'

-- Bad
SELECT
  COUNT(*) AS real_users_count

FROM users
WHERE type <> 'test'
```

#### Parenthesis

* Avoid spaces inside of parentheses


```sql
-- Good
SELECT
  *

FROM users
WHERE user_id IN (1, 2)

-- Bad
SELECT
  *

FROM users
WHERE user_id IN ( 1, 2 )
```

#### Long list

* Break long lists of `IN` values into multiple indented lines


```sql
-- Good
SELECT
  *
  
FROM users
WHERE email in ( -- here you can have either trailing or leading commas
  'user-1@example.com',
  'user-2@example.com',
  'user-3@example.com',
  'user-4@example.com'
)
```

#### Long nested functions

* Break long nested functions (dbt macros or just SQL functions) into multiple indented lines


```sql
-- Good
SELECT
    user_id
  , {{ first_dbt_macro(
         second_dbt_macro(
           'some_input_value_1',
           'some_input_value_2',
           'some_input_value_3'
         )
       )
    }} AS macro_field
  , type
  , DATEDIFF(
      day,
      DATETIME(
        timestamp_micros(some_super_long_timestamp),
        'a_super_long_timezone'
      ),
      NOW()
    ) AS date_difference_example

FROM users
```


#### Window functions

* You can leave it on its own line or break it up into multiple ones depending on its length ([Line character limit](#line-character-limit))
* If the window is long, or used more than once, consider defining it using the `WINDOW` keyword. Snowflake does not support the `WINDOW` keyword: on Snowflake, write the window inside each `OVER ()`
* A window that orders by a date or a timestamp adds a unique id as the last sort key, see [Dates and timestamps](#dates-and-timestamps)

```sql
-- Good
SELECT
    user_id
  , name
  , ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY updated_date DESC)
    AS details_rank

FROM users

-- Good
SELECT
    user_id
  , name
  , ROW_NUMBER() OVER (
      PARTITION BY user_id
      ORDER BY updated_date DESC
    ) AS details_rank

FROM users

-- Good, except on Snowflake
SELECT
    user_id
  , name
  , ROW_NUMBER() OVER w AS details_rank

FROM users
WINDOW w AS (
  PARTITION BY user_id
  ORDER BY updated_date DESC
)
```

## Formatting SQL using SQLFluff
* [SQL Fluff](https://docs.sqlfluff.com/en/stable/index.html) is a tool that parses your SQL files, outputs errors based on the config file you define, with an option to auto-format some of them.
* Others can't be fixed automatically because logic needs to be applied. However, you will at least be notified about the errors and can still decide on a case to case basis.
* Feel free to use the `.sqlfluff` config file saved in this repo. It holds many rules compliant to Gemma SQL style. Keep in mind that the formatter will only bring you closer to the goal but can not detect 100% of violations. There are undecisive edge cases, eg. if indentation of the first column should be aligned with the following leading comma or the following field reference. This can be decided by personal preference and those type of errors can be ignored.
* It is still super helpful for small violations like trailing white space or comma alignment.


## dbt guidelines

### Project structure

* The folder and file structure is as follows:
```
analytics
├── dbt_project.yml
├── packages.yml
├── macros
├── seeds
├── snapshots
├── data_tests
└── models
    ├── base
    │   └── stripe
    │       ├── sources.yml
    │       ├── _stripe_schemas
    │       │   ├── base_stripe_customers.yml
    │       │   └── base_stripe_invoices.yml
    │       ├── base_stripe_customers.sql
    │       └── base_stripe_invoices.sql
    ├── interim
    │   └── customers
    │       ├── _customers_schemas
    │       │   └── interim_customers_merged.yml
    │       └── interim_customers_merged.sql
    ├── reporting
    │   ├── core
    │   │   ├── fact
    │   │   │   ├── _fact_schemas
    │   │   │   │   └── fact_orders.yml
    │   │   │   └── fact_orders.sql
    │   │   └── dim
    │   │       ├── _dim_schemas
    │   │       │   └── dim_customers.yml
    │   │       └── dim_customers.sql
    │   └── finance
    │       ├── _finance_schemas
    │       │   └── rpt_daily_mrr_per_user.yml
    │       └── rpt_daily_mrr_per_user.sql
    └── export
        └── hubspot
            ├── _hubspot_schemas
            │   └── export_hubspot_user_metrics.yml
            └── export_hubspot_user_metrics.sql
```

* The project root has `snapshots/` and `data_tests/` folders next to `models/`, `macros/` and `seeds/`.

* `models/` has four layers:

  * `base/<source>/`: one folder per source, with the base models and the source file. Every repository has this folder.

  * `interim/`: business logic. Every repository has this folder. A single model may skip the interim layer when it needs no business logic.

  * `reporting/`: facts in `reporting/core/fact/`, dimensions in `reporting/core/dim/`, and models for one department or use case in `reporting/<department>/`. The `reporting/<department>/` folders are optional.

  * `export/<tool>/` (optional): one folder per reverse ETL tool. The service user of each tool reads only that schema. A repository without reverse ETL has no `export/` folder.

* Other layer names are fine when the repository documents them.

* Organise `interim/` by entity. An interim model sits in `interim/<entity>/`, where `<entity>` is the plural noun of the grain of the model (`customers`, `orders`, `invoices`), whichever sources the model reads. A project with fewer than 15 interim models may keep `interim/` flat.

* Each model has its own YAML file, named after the model, in a `_<folder>_schemas/` subfolder next to the SQL files. In a base folder, `<folder>` is the source name (`_stripe_schemas/`).

* Each base folder has one source file that declares only the sources, not the models: `sources.yml`, `source.yml` or `_<source>.yml`. Use the same file name pattern in every base folder of a repository.

* A project that uses `{% docs %}` blocks keeps the `.md` files in a `_<folder>_docs/` subfolder.

### Model naming

| Layer | Pattern | Example |
| --- | --- | --- |
| Base | `base_<source>_<object>` | `base_stripe_invoices` |
| Interim | `interim_<entity>_<step>` | `interim_customers_merged` |
| Facts and dimensions | `fact_<object>`, `dim_<object>` | `fact_orders`, `dim_customers` |
| Reporting | `rpt_<report or KPI>` | `rpt_daily_mrr_per_user` |
| Export | `export_<tool>_<model>` | `export_hubspot_user_metrics` |

* Model and table names use the plural (`base_stripe_invoices`), the same way across the repository.

* A model name shows its grain: `orders` has one row per order, and `daily_orders` has one row per day.

* The name of an interim model starts with the entity of its grain, which is also its folder. The rest of the name says what the step does. A model that reads one source may keep the source in the name: `interim_<entity>_<source>_<step>`.

* The base model of a dlt nested table writes the `__` of the raw table name as `_`: `orders__line_items` becomes `base_<source>_orders_line_items`.

### Model configuration

* Configuration that applies to a whole folder is in `dbt_project.yml`, not in each model. The dbt project template in `gemma-best-practices` shows what `dbt_project.yml` holds.

* The default materialization is `table`.

* Configuration for one model (sort, dist and cluster keys) is in a `config()` block at the top of the model:
```
{{
  config(
    materialized = 'table',
    sort = 'id',
    dist = 'id'
  )
}}
```

* `dbt_project.yml` pins the dbt version with `require-dbt-version`. `packages.yml` pins every package to a version or a version range.

* In YAML files, `tags` and `meta` are under `config:`. dbt Fusion rejects `tags` and `meta` at the top level.

### Modeling

* Models flow from base to interim to reporting to export. No model depends on a later layer.

* Only `base_` models select from `source()`. Every other model selects from `ref()`. Snapshots are the one exception, see [Snapshots](#snapshots).

* `rpt_` models select from facts and dimensions, not from base models.

* A CTE that appears in several models becomes its own model.

#### Base models

* Base models only rename columns, cast columns and apply small lasting fixes, for example they parse an id out of a messy field. Joins, aggregates and window functions belong in an `interim_` model or higher. The exceptions below are allowed, and a comment in the base model names the exception.

  * Deduplication: a base model always deduplicates on the primary key of the source (`QUALIFY ROW_NUMBER() OVER (PARTITION BY <source key> ...)`), even when the raw table has no duplicates today. The sort order ends with a unique sort key, so that a tie gives the same row on every build. This is the one window function that a base model may use. Deduplication on any other key, or deduplication that needs business logic to pick a row, belongs in an `interim_` model.

  * dlt nested tables: every nested table joins the raw tables of all its ancestors with `source()`. The join gives the model the business id of its parent, which stays the same across loads, unlike `_dlt_parent_id`. The model orders its deduplication by the load of the root row first, then by the list positions of the ancestors, from the top level down.

  * Soft deletes: a base model keeps the delete flag of the loader (`_fivetran_deleted`) as a column and does not filter on it. The models that read the base model decide whether a deleted row counts. A Fivetran table without a key (keyed on `_fivetran_id`) is the one exception: its base model filters out the deleted rows, because the filter removes the superseded versions of updated rows.

* Each raw table that the loader still syncs gets exactly one base model. Empty tables and tables that the source file does not list get no model. Report a table that looks stale instead of skipping it. Exception: a dlt nested table may be joined into the base model of its parent instead of getting its own model.

* Loader bookkeeping tables (`_dlt_loads`, `_dlt_pipeline_state`, `_dlt_version`, `fivetran_audit`) get no model.

* Columns that break the naming rules are renamed in the base model. Higher layers keep those names.

* Cast a column only when the cast changes its type. Key columns (ids, SKUs) are the exception: always cast key columns explicitly. Semi-structured values pass through.

* Never round or narrow a number in a base model. Money often arrives as a float.

* Keep only the loader system columns that the key, the deduplication or the nested links need, and remove the leading underscore from their names. Exception: always keep `_fivetran_deleted` from Fivetran, because it marks the rows that the source deleted.

* Comment out personal data and free text. Never delete those columns from the model. The model YAML has no entry for a column that is commented out, and the model description says in one sentence that personal data is left out.

#### Interim models

* Interim models hold the business logic: joins, aggregates, window functions, and any transformation that changes the meaning of a column.

#### Reporting models

* Facts and dimensions stay lean: final aggregations and reshaping only. Data wrangling and business logic happen in `interim/`.

#### Export models

* Export models add no business logic. Export models only format data for the target tool.

### Keys and ids

* The primary key of a model is the id of the source, with a descriptive name from the start (`user_id`, not `id`). Never use a loader row id such as `_dlt_id` as the key. A model with a one-column key builds no surrogate key.

* Id columns are `STRING`. Cast id columns in the base layer.

* Before you write down a key, count on the raw table its duplicates, its NULL values and the child ids that repeat across parents.

* A child id that repeats across parents takes the parent id into the key. A table that unions several accounts or shops takes the account id into the key. The parent id or account id is a column of the model, not only a part of the key test. The parent id is the business id of the parent, never a loader row id such as `_dlt_parent_id`, which changes on every load.

* For a composite key, build one id with `dbt_utils.generate_surrogate_key` and test the id with `unique` and `not_null`. Also test every component column with `not_null`: `generate_surrogate_key` replaces a NULL input with a placeholder, so the `not_null` test on the built id cannot find a missing component.

### Dates and timestamps

The time zone rules apply to Snowflake. The rules do not apply to BigQuery, where every `TIMESTAMP` is in UTC. The rules on ordering and on duration names apply to every warehouse.

* A project names one reporting time zone, in the var `reporting_timezone` of `dbt_project.yml`. No other file repeats it. Every timestamp column and date column that leaves a base model is in the reporting time zone.

* Time zone conversion happens in base models only. Higher layers never call `CONVERT_TIMEZONE`.

* Convert each timestamp explicitly. Never rely on a session `TIMEZONE` setting: the setting does not change a Unix epoch or a `TIMESTAMP_TZ` cast.

* Convert a timestamp to the reporting time zone first. Then cast the timestamp with `::DATE` or truncate it with `DATE_TRUNC`. A date column is the calendar day in the reporting time zone.

* A column that stays in UTC on purpose ends in `_utc`. A comment and the column description give the reason.

* `ROW_NUMBER`, `MIN_BY` and `MAX_BY` that order by a date or a timestamp add a unique id as the last sort key. A tie then gives the same row on every build.

* A model that picks one row per group by a date or a timestamp tests its input: the partition columns plus the sort key are unique (`dbt_utils.unique_combination_of_columns`). A failure shows a tie that only the tie-breaker decides. The rule also applies to the deduplication of a base model: the source table has the test on the source key plus the load column or cursor that orders the deduplication. Use the severity `warn` where ties are expected.

```sql
-- Good: convert first, then cast, and break ties with a unique id
SELECT
    order_id
  , CONVERT_TIMEZONE('UTC', 'Europe/Berlin', created_at_raw) AS created_at
  , CONVERT_TIMEZONE('UTC', 'Europe/Berlin', created_at_raw)::DATE AS created_date

FROM orders
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY order_id
  ORDER BY updated_at DESC, load_id DESC
) = 1

-- Bad: the date is the UTC day, and a tie on updated_at picks a random row
SELECT
    order_id
  , created_at_raw::DATE AS created_date

FROM orders
QUALIFY ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY updated_at DESC) = 1
```

### Incremental models

* A model is incremental only when a full rebuild takes too long or costs too much. A comment in the `config()` block gives the reason.

* Every incremental model sets `unique_key` to its primary key and tests that key with `unique` and `not_null`. Exception on BigQuery: a model with `incremental_strategy='insert_overwrite'` needs no `unique_key` when it replaces whole partitions and the partition is the unit that the model reloads.

* The incremental filter reprocesses a lookback window, not only the rows newer than the latest row in the table. The length of the window is a var, and the model description states it.

* A full refresh and an incremental run give the same table. Logic that needs the full history, such as a window over all rows, does not sit behind the incremental filter.

* Every incremental model runs with `--full-refresh` on a schedule that the project documents. A model that must never be rebuilt sets `full_refresh: false` with a comment.

* Every incremental model sets `on_schema_change` explicitly. The dbt default `ignore` leaves a new column out without an error.

* Optional, for big models: the first build of an incremental model in development is a full build. Defer the model to production, or limit its dates with one standard `target.name == 'dev'` branch. The compiled SQL then differs between targets, so read the compiled SQL when you debug.

### Snapshots

* Use a snapshot only where the source keeps no history.

* A snapshot selects straight from `source()`, with no filters, transformations or joins. Document an exception in the repository.

### Manual fixes

* A correction by hand lives in a seed, with one row per corrected record and a `reason` column. Models join the seed. Models never fix records with a `CASE` on ids.

* A hard-coded list of ids or values that a model filters or maps on lives in a seed or a var, not inside the SQL.

### Testing

* The primary key of every model has a `unique` test and a `not_null` test.

* Tests beyond the built-in tests come from the [dbt utils](https://github.com/dbt-labs/dbt-utils) and [dbt expectations](https://github.com/metaplane/dbt-expectations) packages by default. A project can add custom tests.

* A `CASE` or a macro that maps source values has an `accepted_values` test on its input or on its output. A new source value then fails the build instead of landing in `ELSE`.

* Test a foreign key with `relationships` only where the relationship holds on every row. Otherwise, document the foreign key.

* A dlt nested table tests `dlt_parent_id` against the `dlt_id` of its parent with `relationships`.

* Every test states its owner, a description and the action to take when it fails, at the severity `warn` and at the severity `error`. The test carries this information in `meta`, so that an alert reaches the right owner. A test at the severity `warn` also says in its description why it only warns. * Write the `resolution_steps` so that the person or the agent who gets the alert can act without asking. Give a query that lists the failing rows. Then state who fixes the cause and how:
  * **The cause is in a source system:** name the owner, the system and the change to ask for. An agent can then draft the message to the owner.
  * **The cause is in the code:** name the model or the macro and the change to make. An agent can then open a pull request.
  * **Both are possible:** state how to tell the two cases apart.
```
models:
  - name: base_gsheets_business_targets
    columns:
      - name: target_id
        data_tests:
          - unique:
              config:
                meta:
                  description: Several rows in the targets sheet have the same month and channel.
                  resolution_steps: >
                    List the duplicates with
                    SELECT month, channel, COUNT(*) AS row_count FROM base_gsheets_business_targets GROUP BY month, channel HAVING COUNT(*) > 1.
                    Ask finance_team to remove the duplicated rows from the targets sheet.
                  failure_owner: finance_team
                  cc_failure_alert: analytics_engineering
  - name: int_orders
    columns:
      - name: sales_channel
        data_tests:
          - accepted_values:
              arguments:
                values: ['online', 'retail', 'wholesale']
              config:
                meta:
                  description: An order has a sales channel that the channel mapping does not know.
                  resolution_steps: >
                    List the new values with
                    SELECT sales_channel, COUNT(*) AS order_count FROM int_orders WHERE sales_channel NOT IN ('online', 'retail', 'wholesale') GROUP BY sales_channel.
                    If the value is a new channel, add it to the mapping in int_orders and to this test.
                    If the value is a typo, ask sales_team to correct it in the CRM.
                  failure_owner: analytics_engineering
                  cc_failure_alert: sales_team
```

* A test that fails in production for a known reason that the data team cannot fix alone has `known_failure_ticket` and `known_failure_review_by` in `meta`. The ticket tracks the fix. On the review date, the owner fixes the cause, raises the threshold with a reason, or removes the test. A known failure does not block a change that does not touch the tested model.
```
data_tests:
  - dbt_utils.accepted_range:
      arguments:
        column_name: discount_rate
        max_value: 0.5
      config:
        severity: warn
        meta:
          description: Two teams must agree on the discount cap. The test only warns until they agree.
          resolution_steps: >
            List the rows with SELECT order_id, discount_rate FROM int_orders WHERE discount_rate > 0.5.
            Until the cap is agreed, ask nobody to change them. Check the ticket for the decision.
          failure_owner: sales_team
          known_failure_ticket: ANA-123
          known_failure_review_by: 2027-03-31
```

* Each source declares in `meta.owner` the team that fixes data at the source. A test on data from that source uses this team as its `failure_owner`, unless the test states another owner. Never invent an owner.

* A change that adds or changes a business rule with edge cases (dates, boundaries, thresholds, tiers, mappings) has one dbt unit test per example and per edge case. A change that fixes a bug in logic has a unit test that fails on the old code and passes on the fix. A unit test is optional for other complex SQL, such as window functions, `QUALIFY`, deduplication and tie breaks. Do not write one for a rename, a cast, a pass-through column or a simple join. Unit tests need dbt 1.8 or later. On an older version, the project has no unit tests.

* A unit test holds invented rows only, never a value copied from production, because fixtures are in git. Use ids 1, 2 and 3, round amounts and obvious dates. Write one case per unit test. Give only the columns that the case reads, and mock only the inputs that the case needs. Name the test after the rule.
```
unit_tests:
  - name: churn_on_first_of_month_churns_same_month
    model: int_subscriptions_churned
    given:
      - input: ref('base_stripe_subscriptions')
        rows:
          - {subscription_id: 1, canceled_at: '2025-03-01'}
    expect:
      rows:
        - {subscription_id: 1, churn_month: '2025-03-01'}
```

* Run unit tests during development and in CI. The production job can skip them with `--exclude-resource-type unit_test`, because the code does not change between scheduled runs. This is a recommendation. When a unit test fails after a change, update the expected rows only when the rule itself changed, and state the reason in the pull request.

* A test that you add after an incident names the incident and its date in a comment. A threshold names the date when you set it and the count that production showed then.

* A source declares `freshness:` unless the loading tool monitors freshness. `loaded_at_field` is the column that the loader writes at load time. A nested table without that column sets `freshness: null`. The default `warn_after` is 3 days.
```
sources:
  - name: stripe
    config:
      freshness:
        warn_after:
          count: 3
          period: day
      loaded_at_field: _sdc_extracted_at
```

* Before a model change ships, check its output against the acceptance criteria agreed with the stakeholder. For example, compare the numbers in the BI tool with the expected figures. Interim models and complex models also get column value tests (`dbt_expectations`).

### Documentation

#### Model descriptions

* A model description starts with the grain: "One row per `<entity>` [per `<time unit>`]." Then it gives the purpose, the main sources, and any filter or transformation that is not obvious.

* Every model that the BI tool exposes says what one row is and what was filtered out.

* A base model description gives the table, its grain, its key, what was left out and why. It links the ERD document of the source.

* Model YAML carries `meta.status`, with a value from the status list of the project. Reporting models and sources also carry `meta.business_owner`. Base models and interim models do not carry `meta.business_owner`.

* A source carries `meta.connector` (where the pipeline code lives) and `meta.api_docs`.

* A seed that comes from a Google Sheet has the URL of the sheet in its description.

* Push descriptions to the warehouse with `+persist_docs: {relation: true, columns: true}`.

#### Column descriptions

* Write each column description inline, as the `description:` of the column in the model YAML.

* A column description adds information beyond the column name: its meaning, what it references or where it comes from, and the business logic behind it. Never restate the name (`customer_id`: "The customer ID").

* Every column that is not in the source is described: how a metric is calculated, or where a dimension comes from.

* Amounts name their currency and say whether they are gross or net. Timestamps name their time zone. Durations and quantities name their unit.

* A key needs no description when its origin is clear (`shopify_customer_id`). A key that comes from a union (`customer_id`) must be described.

* A surrogate key is described as one, with its input columns.

* A foreign key column names its target `model.column` and carries `meta.joins_to`.

* Descriptions come from the vendor documentation or the connector code. Where neither covers a column, the description is a best guess, marked as unverified so that a reviewer can confirm it.

* Loader system columns are described from the loader documentation.

#### Wording

* Descriptions explain why a filter, a join or a rule exists. They do not paraphrase SQL that the reader can see.

* Use one term per concept across all descriptions. Reuse the terms that the repository already uses, and never rotate synonyms ("customer", "client", "account" for the same thing).

* Use plain words, the active voice with a named actor, and the present tense ("Stripe sends one row per invoice", not "Invoices are sent"). No filler such as "powerful" or "simply".

* Lead with the point. Keep sentences under about 25 words, keep articles, repeat the noun instead of an unclear "it" or "this", and break up stacks of more than three nouns.

* Descriptions hold no names of people, decision dates or ticket numbers.

```
models:
  - name: fact_order_lines
    description: >
      One row per line item of a customer order. Finance uses this model for revenue
      attribution. Sources: Shopify and Amazon order lines. Test orders are left out.
    config:
      meta:
        status: production
        business_owner: finance_team
    columns:
      - name: net_revenue
        description: >
          Gross revenue minus the discount amount of the line item, in EUR, net of VAT.
```

#### Comments in SQL

* Comment any logic that the code alone does not explain, for example why a date filter replaces an id filter.

* Do not write comments that only narrate a routine rename, cast or function choice. Explain why, never what.

* A complex model starts with a `/* MODEL STRUCTURE */` comment that lists its inputs and its main steps.

```sql
WHERE type IN ('refund_line', 'order_line')
  /*
   * Filter by date and not by order_id: a customer can refund a product after
   * tracking started, on an order placed before tracking started.
   */
  AND day_date >= '2024-02-01'
```

### YAML style guide

* Indents should be two spaces

* List items should be indented

* Use a new line to separate list items that are dictionaries where appropriate
```
version: 2

models:
  - name: events
    columns:
      - name: event_id
        description: This is a unique identifier for the event
        tests:
          - unique
          - not_null

      - name: event_time
        description: "When the event occurred in UTC (eg. 2018-01-01 12:00:00)"
        tests:
          - not_null

      - name: user_id
        description: The ID of the user who recorded the event
        tests:
          - not_null
          - relationships:
              to: ref('users')
              field: id
```
### Jinja style guide

* When using Jinja delimiters, use spaces on the inside of your delimiter, like `{{ this }}` instead of `{{this}}`

* `ref()` and `source()` take their arguments in single quotes: `{{ ref('orders') }}`

* Use newlines to visually indicate logical blocks of Jinja.

* Keep code [DRY](https://docs.getdbt.com/docs/building-a-dbt-project/jinja-macros) by using dbt Jinja macros. A calculation that is repeated 3 or more times becomes a macro.

* Not only it helps keep the code DRY, it also helps to have complex calculations in one place and maintain it there.

* Be mindful of excessive `for` loops that create performance issues in SQL.

* For alignment: try to make the dbt SQL code readable, not necessarily the compiled SQL code, which is tricky because of the jinja2 whitespacing
```
-- Good: complex_macro() is always the same SQL function

-- the complex_macro in one place:

{% macro complex_macro() %}

  SUM(revenue*100 - net_error_margin + sidecosts/5)

{% endmacro %}

...

WITH source AS(

  SELECT * FROM {{ ref('source') }}

), revenue_by_date AS(

  SELECT
      created_date

    , {{ complex_macro() }} AS revenue

  FROM source
  GROUP BY 1

), revenue_by_type AS(

  SELECT
      type

    , {{ complex_macro() }} AS revenue

  FROM source
  GROUP BY 1

)

...


-- Bad: we have to write and maintain the calculation in multiple areas
WITH source AS(

  SELECT * FROM {{ ref('source') }}

), revenue_by_date AS(

  SELECT
      created_date

    , SUM(revenue*100 - net_error_margin + sidecosts/5) AS revenue

  FROM source
  GROUP BY 1

), revenue_by_type AS(

  SELECT
      type

    , SUM(revenue*100 - net_error_margin + sidecosts/5) AS revenue

  FROM source
  GROUP BY 1

)

...
```
