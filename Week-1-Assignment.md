# EXERCISE 1

* The following SQL was created for the first exercise. 
* It works as follows: 
  - Creates a `cities` CTE which operates on the `resources.us_cities` table. Since there are duplicate entries in the table, it uses the `quality` expression with a window function to filter out duplicates. It also converts the city and state names to lower cases and trims and whitespace to ensure proper matching downstream. 
  - Creates a `customers` CTE which joins the `customer_data` and `customer_address` table and maps the customer's city and state fields to lower case and trims and leading/trailing whitespace. 
  - Creates a `customer_geo` CTE which joins the above two CTEs (`cities` and `customers`). We do this to ensure we only include customers with valid addresses and to also pull in their geolocation coordinates via the `cities` CTE. 
  - Creates a `suppliers` CTE which joins the `suppliers.supplier_info` table with the `cities` CTE above. 
  - Creates a `cust_suppliers` CTE which does a cross join across the `customers` and `suppliers` CTEs above. This also uses the `st_distance` function to calculate the distance between each customer and each supplier. 
  - The next CTE, `closest_supplier` then uses a `qualify` filter with a window function to select out the customer - supplier cominations with the lowest distance. 

``` sql
with cities as (
    select lower(trim(city_name)) as city_name, 
        lower(trim(state_abbr)) as state_abbr,
        lower(trim(state_name)) as state_name,
        geo_location
    from resources.us_cities
    qualify row_number() over (partition by lower(trim(city_name)), lower(trim(state_abbr)) order by city_name) = 1
),
customers as (
  select cd.customer_id, 
    first_name, 
    last_name,
    lower(trim(customer_city)) as cust_city,
    lower(trim(customer_state)) as cust_state
  from customers.customer_data as cd 
  join customers.customer_address as ca on cd.customer_id = ca.customer_id
),
customer_geo as (
  select c.customer_id, 
    first_name, 
    last_name,
    cust_city,
    cust_state,
    cities.geo_location
  from customers as c
  join cities 
  on c.cust_city = cities.city_name and c.cust_state = cities.state_abbr
),
suppliers as (
    select supplier_id,
        supplier_name,
        lower(trim(supplier_city)) as supp_city,
        lower(trim(supplier_state)) as supp_state,
        cities.geo_location
    from suppliers.supplier_info as s
    join cities on cities.city_name = lower(trim(s.supplier_city)) and cities.state_abbr = lower(trim(supplier_state)) 
),
cust_suppliers as (
    select c.customer_id,
        c.first_name,
        c.last_name,
        c.cust_city,
        c.cust_state,
        c.geo_location as cust_geo_location,
        s.supplier_id,
        s.supplier_name,
        s.geo_location as supplier_geo_location,
        st_distance(s.geo_location, c.geo_location) / 1609 as distance_to_supplier_miles
    from customer_geo as c
    cross join suppliers as s
),
closest_supplier as (
    select
        *
    from cust_suppliers
    qualify row_number() over (partition by customer_id order by distance_to_supplier_miles asc) = 1
)
select customer_id, first_name, last_name, supplier_id, supplier_name, distance_to_supplier_miles from closest_supplier order by last_name, first_name 
```


# (Challenge) EXERCISE 2

* The following SQL was created for the first exercise. 
* It works as follows: 
  - Creates the first three CTEs as shown in Exercise 1. The `customer_geo` CTE ensures we only include customers with valid addresses and to also pull in their geolocation coordinates. 
  - Creates a `customer_tags` CTE which takes the customers from the `customer_geo` CTE and joins it with the `customers.customer_survey` and `resources.recipe_tag` and tables so that we have all eligible customers along with each of their tags from their respective surveys (tag IDs and tag labels). This checks to ensure that we only consider *active* tags. 
  - Pivot the CTE above such that we have customers along with their first 3 (up to 3) food preferences in a single row. We call this new CTE `customer_prefs`.
  - Create a new CTE `recipe_tags` which flattens the `tag_list` array in the `chefs.receipe` table. 
  - Finally we create another CTE which joins the pivot table created above with the `recipe_tags` CTE to add a column with a recipe suggestion based on the value in the `food_pref1` column. This is sorted by the customer's email as instructed. 

``` sql
with cities as (
    select lower(trim(city_name)) as city_name, 
        lower(trim(state_abbr)) as state_abbr,
        lower(trim(state_name)) as state_name,
        geo_location
    from resources.us_cities
    qualify row_number() over (partition by lower(trim(city_name)), lower(trim(state_abbr)) order by city_name) = 1
),
customers as (
  select cd.customer_id, 
    first_name, 
    last_name,
    email,
    lower(trim(customer_city)) as cust_city,
    lower(trim(customer_state)) as cust_state
  from customers.customer_data as cd 
  join customers.customer_address as ca on cd.customer_id = ca.customer_id
),
customer_geo as (
  select c.customer_id, 
    first_name, 
    last_name,
    email,
    cust_city,
    cust_state,
    cities.geo_location
  from customers as c
  join cities 
  on c.cust_city = cities.city_name and c.cust_state = cities.state_abbr
),
customer_tags as (
    select distinct c.customer_id, first_name, last_name, email, 
    trim(replace(rt.tag_property, '"', '')) as tag_property,
    row_number() over (partition by c.customer_id order by rt.tag_property) as row_id
    from customer_geo c
    join customers.customer_survey s on c.customer_id = s.customer_id
    join resources.recipe_tags rt on rt.tag_id = s.tag_id
    where s.is_active = true
    order by tag_property
),
customer_prefs as (
    select * from customer_tags
    pivot(min(tag_property) for row_id in (1, 2, 3))
        as p(customer_id, first_name, last_name, email, food_pref1, food_pref2, food_pref3)
),
recipe_tags as (
    select recipe_id, recipe_name, index, trim(replace(flat_tag.value, '"', '')) as recipe_tag from chefs.recipe, table(flatten(tag_list)) as flat_tag
),
suggested_recipes as (
select p.*, r.recipe_id, r.recipe_name from customer_prefs as p
join recipe_tags as r on p.food_pref1 = r.recipe_tag
qualify row_number() over (partition by p.customer_id order by r.recipe_name) = 1 
order by p.email 
)
select * from suggested_recipes 
```

