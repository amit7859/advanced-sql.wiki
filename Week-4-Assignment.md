
## Part 1

### Assumptions 

* Customers should be included if they have fewer than 3 urgent orders. 
* Although it is not explicitly stated, I have assumed that `TOTAL_SPENT` is the total dollar amount of the three highest **urgent** orders. 
* The part quantities and total spent are for **urgent** orders only even though it is not explicitly stated. 
* The total order spend is based on the `o_totalprice` column on the `orders` table and not the `l_extended_price` column on the `lineitem` table. Presumably, this is the better choice as it includes discounts and possibly other factors. 

### Query 

``` sql

with auto_customers_urgent_orders as (
    select 
        c.c_custkey as customer_key,
        o.o_orderkey as order_key,
        o.o_totalprice as total_price,
        o.o_orderdate as order_date
    from customer as c
    join orders as o
        on c.c_custkey = o.o_custkey
    where
        c.c_mktsegment = 'AUTOMOBILE'
        and o.o_orderpriority = '1-URGENT'
),
customers_last_urgent_order as (    -- 
    select
        o.customer_key,
        
        max(o.order_date) as last_urgent_order_date 
    from auto_customers_urgent_orders as o
    group by 1
),
auto_customers_top3_urgent_orders as (
    select 
        o.customer_key,
        o.order_key,
        o.total_price,
        o.order_date,
        row_number() over (partition by o.customer_key order by o.total_price desc) as order_rank
    from auto_customers_urgent_orders as o
    qualify order_rank <= 3
),
aggregate_top3_urgent_orders as (
    select 
        o.customer_key,
        
        listagg(o.order_key, ', ') as order_numbers_top_3,
        sum(o.total_price) as total_spend_top_3
    from auto_customers_top3_urgent_orders as o
    group by 1 
), 
urgent_orders_aggregate_part_spend as (
    select 
        c.customer_key,
        l.l_partkey as part_key,

        sum(l.l_quantity) as total_quantity,
        sum(l.l_extendedprice) as total_part_spend 
    from auto_customers_urgent_orders as c
    join lineitem as l
        on c.order_key = l.l_orderkey
    group by 1, 2
), 
top_ordered_parts as (
    select 
        ps.customer_key,
        ps.part_key,
        ps.total_quantity,
        ps.total_part_spend,
        row_number() over (partition by ps.customer_key order by ps.total_part_spend desc) as part_rank
    from urgent_orders_aggregate_part_spend as ps
    qualify part_rank <= 3
)
select 
    c.customer_key as c_custkey,
    c.last_urgent_order_date as last_order_date,
    top3o.order_numbers_top_3 as order_numbers,
    top3o.total_spend_top_3 as total_spend, 
    t1p.part_key as part_1_key,
    t1p.total_quantity as part_1_quantity,
    t1p.total_part_spend as part_1_spend, 
    t2p.part_key as part_2_key,
    t2p.total_quantity as part_2_quantity,
    t2p.total_part_spend as part_2_spend,
    t3p.part_key as part_3_key,
    t3p.total_quantity as part_3_quantity,
    t3p.total_part_spend as part_3_spend
from customers_last_urgent_order as c
join aggregate_top3_urgent_orders as top3o
    on c.customer_key = top3o.customer_key 
join top_ordered_parts as t1p
    on c.customer_key = t1p.customer_key 
left join top_ordered_parts as t2p
    on c.customer_key = t2p.customer_key 
left join top_ordered_parts as t3p
    on c.customer_key = t3p.customer_key 
where 
    t1p.part_rank = 1
    and t2p.part_rank = 2
    and t3p.part_rank = 3
order by last_order_date desc
```


## Part 2 

I see some issues with the candidate query. 

1. The results are incorrect. The join in the `urgent_orders` CTE has the effect of duplicating orders because there are orders with multiple line items. This results in the same order being ranked and included twice or even thrice in the following `top_orders` CTE. You can see this with customer *121304* where the same order is shown thrice in the `order_numbers` column. 
1. The issue above also results in the `total_spend` column being calculated incorrectly. 
1. The way the query is constructed it would exclude customers who have placed orders involved fewer than 3 parts total (across their orders). As an example, if the customer placed several orders where each order consisted of the same 1 part, the query would exclude these customers because of the 3x inner join on the `urgent_orders` CTE result. 
1. The query is relatively easy to understand. There are some minor things which would make it easier - e.g. pre-pending the table abbreviations to the field names. 
1. The query does a join on the `part` table in the first CTE which seems unnecessary. 
