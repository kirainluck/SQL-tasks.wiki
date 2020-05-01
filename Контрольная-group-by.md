```sql
SELECT 
  p.id, 
  p.price_id, 
  sm, 
  dd 
FROM 
  (
    SELECT 
      t.id, 
      t2.price_id, 
      (
        SELECT 
          sum(value) 
        FROM 
          price_list_prices 
        WHERE 
          id = t.id 
          AND price_id = t2.price_id
      ) AS sm, 
      (
        SELECT 
          ddate 
        FROM 
          price_list_prices lp 
        WHERE 
          (
            id = t.id 
            AND price_id = t2.price_id
          ) 
        ORDER BY 
          ddate 
        LIMIT 
          1
      ) AS dd 
    FROM 
      (
        SELECT 
          DISTINCT id 
        FROM 
          price_list_prices
      ) t CROSS 
      JOIN (
        SELECT 
          DISTINCT price_id 
        FROM 
          price_list_prices
      ) t2
  ) p 
WHERE 
  p.sm IS NOT NULL;
```