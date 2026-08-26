---
title: Home
---

# Welcome

This is your new project's homepage. Edit this file to get started.

## Sales Over Time by Category

{% line_chart
    data="demo.daily_orders"
    x="date"
    y="sum(total_sales)"
    series="category"
    y_fmt="usd"
    date_grain="month"
    title="Monthly Sales by Category"
/%}

```sql test
select * from gastos 

```

{% table
    data="test"
%}
{% /table %}