The SQL for the daily report is shown below. It works as follows: 

* The first CTE, `events_with_json` parses the `event_details` field into a JSON object. This is done as a single operation rather than applying it to each of subfields. 
* The second CTE, `events` extracts the fields of the JSON object into their own columns and maps the `event_timestamp` to a session date which is required later to produce a daily report. 
* The third CTE, `sessions` rolls up the `events` CTE at a session level and calculates the session duration. 
* The fourth CTE, `sessions_with_recipe_views` produces the first timestamp of a *view recipe* event for each session which has *view recipe* event. 
* The fifth CTE, `sessions_searches_count` calculates the number of *search* events for each session before a *view recipe* event using the fourth CTE above. 
* The sixth CTE, `sessions_with_search_count` joins the `sessions` CTE result with the `sessions_searches_count` CTE result above. 
* The seventh CTE, `recipes_per_day` calculates the number of recipes viewed for each day using the results of the `sessions` and `events` CTEs. 
* The eighth CTE, `most_viewed_recipe_per_day` takes the result of the `recipes_per_day` CTE and selects the top viewed recipe per day. 
* The ninth CTE, `sessions_per_day` rolls up the result from the `sessions_with_search_count` CTE above to each day and calculates, for each day, the number of sessions, the average session duration, and the average number of searches before a recipe view. 
* Finally, the report is produced taking the `sessions_per_day` CTE result and joining it with the `most_viewed_recipe_per_day` to include the recipe ID of the most viewed recipe for each along with the number of times that recipe was viewed. 


``` sql

with events_with_json as (
    select 
        event_id, 
        session_id,
        user_id,
        event_timestamp,
        parse_json(event_details) as event_details
    from website_activity),
events as (
    select 
        event_id, 
        session_id,
        user_id,
        to_date(event_timestamp) as event_date, 
        event_timestamp,
        event_details:event as event_type, 
        event_details:page as page, 
        event_details:search_tag as search_tag, 
        event_details:recipe_id as recipe_id 
    from events_with_json 
),
sessions as (
    select
        session_id,
        min(event_date) as session_date,
        min(event_timestamp) as session_start_timestamp,
        max(event_timestamp) as session_end_timestamp,
        datediff(seconds, session_start_timestamp, session_end_timestamp) as session_duration
    from events
    group by session_id
), 
sessions_with_recipe_views as (
    select
        session_id,
        min(event_timestamp) as first_recipe_view_dt 
    from events
    where
        event_type ilike '%view_recipe%'
    group by
        1
),
sessions_searches_count as (
    select
        e.session_id,
        count(*) as num_searches_before_recipe_view,
        1 as session_with_recipe_view
    from events as e
    join sessions_with_recipe_views as sr
    where
        e.session_id = sr.session_id 
        and e.event_type ilike '%search%'
        and e.event_timestamp < sr.first_recipe_view_dt
    group by 1
),
sessions_with_search_count as (
    select
        s.session_id,
        s.session_date,
        s.session_start_timestamp,
        s.session_end_timestamp,
        s.session_duration,
        ssc.num_searches_before_recipe_view,
        ssc.session_with_recipe_view
    from sessions s
    left join sessions_searches_count ssc
        on s.session_id = ssc.session_id
),
recipes_per_day as (
    select 
        session_date,
        recipe_id,
        count(*) as recipe_count
    from sessions as s
    join events as e 
        on s.session_id = e.session_id
    where recipe_id is not null
    group by 1, 2
),
most_viewed_recipe_per_day as (
    select 
        session_date,
        recipe_id,
        recipe_count
    from recipes_per_day 
    qualify row_number() over (partition by session_date order by recipe_count desc) = 1
    order by session_date
), 
sessions_per_day as (
    select
        session_date as date,
        count(*) as num_sessions,
        sum(session_duration) / num_sessions as avg_session_duration,
        sum(num_searches_before_recipe_view) / sum(session_with_recipe_view) as avg_searches_before_recipe_view
    from sessions_with_search_count
    group by session_date 
)
select
    spd.date,
    spd.num_sessions,
    spd.avg_session_duration,
    spd.avg_searches_before_recipe_view,
    mvr.recipe_id as most_viewed_recipe_id,
    mvr.recipe_count as most_viewed_recipe_count
from sessions_per_day as spd
left join most_viewed_recipe_per_day as mvr
    on spd.date = mvr.session_date
order by date 

```

I looked at the query profile for this SQL and the two most expensive nodes were joins. Each join applied was data sets at the session or day level - not at the events level so it appears that this query would perform reasonably well as data grows. However, I'm sure it could be optimized further for performance. 