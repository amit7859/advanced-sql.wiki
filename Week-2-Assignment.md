# Week 2 Assignment 

The refactored SQL is shown below. The code works as follows: 
- The first CTE, `customers_with_geolocation` joins the `customer_data` table with the `customer_address` table and matches the customers' city and state against the `us_cities` table (taking care to ignore surrounding whitespace and case sensitivity) to include each customer's geolocation data. 
- The second CTE, `food_preferences_count` calculates the count of each customer's active food preferences.
- The third CTE, `customers_with_food_pref_counts` joins the first two CTEs so that each customer record now includes the counts of his/her food preferences. 
- The fourth CTE, `customers_with_distances` adds the distances to Gary, IN and Chicago, IL by joining with the `us_cities` table (twice, once for each city). 
- Finally, this fourth CTE is used with the filtering conditions found in the source query to produce the same result. 
- I tried to use descriptive CTE names and include alias in field names where possible.

``` sql
with customers_with_geolocation
as (
	select cust.customer_id,
		cust.first_name || ' ' || cust.last_name as customer_name,
		upper(trim(addr.customer_city)) as customer_city,
		upper(trim(addr.customer_state)) as customer_state,
		us.geo_location
	from vk_data.customers.customer_data as cust
	join vk_data.customers.customer_address as addr
		on cust.customer_id = addr.customer_id
	left join vk_data.resources.us_cities us
		on upper(rtrim(ltrim(addr.customer_state))) = upper(trim(us.state_abbr))
			and trim(upper(addr.customer_city)) = trim(upper(us.city_name))
	),
food_preferences_count
as (
	select customer_id,
		count(*) as food_pref_count
	from vk_data.customers.customer_survey
	where is_active = true
	group by 1
	),
customers_with_food_pref_counts
as (
	select cust.customer_id,
		cust.customer_name,
		cust.customer_city,
		cust.customer_state,
		fcnt.food_pref_count,
		cust.geo_location
	from customers_with_geolocation as cust
	join food_preferences_count as fcnt
		on cust.customer_id = fcnt.customer_id
	),
customers_with_distances
as (
	select cust.customer_id,
		cust.customer_name,
		cust.customer_city,
		cust.customer_state,
		cust.food_pref_count,
		(st_distance(cust.geo_location, chicago.geo_location) / 1609)::int as chicago_distance_miles,
		(st_distance(cust.geo_location, gary.geo_location) / 1609)::int as gary_distance_miles
	from customers_with_food_pref_counts as cust
	cross join (
		select geo_location
		from vk_data.resources.us_cities
		where city_name = 'CHICAGO'
			and state_abbr = 'IL'
		) as chicago
	cross join (
		select geo_location
		from vk_data.resources.us_cities
		where city_name = 'GARY'
			and state_abbr = 'IN'
		) as gary
	)
select *
from customers_with_distances as cust
where (
		(
			trim(cust.customer_city) ilike '%concord%'
			or trim(cust.customer_city) ilike '%georgetown%'
			or trim(cust.customer_city) ilike '%ashland%'
			)
		and cust.customer_state = 'KY'
		)
	or (
		cust.customer_state = 'CA'
		and (
			trim(cust.customer_city) ilike '%oakland%'
			or trim(cust.customer_city) ilike '%pleasant hill%'
			)
		)
	or (
		cust.customer_state = 'TX'
		and (
			trim(cust.customer_city) ilike '%arlington%'
			or trim(cust.customer_city) ilike '%brownsville%'
			)
		)
```