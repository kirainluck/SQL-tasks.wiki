```sql
-- Задание 1
SELECT 
  cl.id, 
  cl.name, 
  allp.parent, 
  allp.name 
FROM 
  clients cl -- Предки
  JOIN (
    SELECT 
      p.id, 
      p.parent, 
      nms.name 
    FROM 
      (
        WITH RECURSIVE t AS (
          SELECT 
            id, 
            parent 
          FROM 
            client_groups 
          WHERE 
            parent IS NOT NULL 
          UNION ALL 
          SELECT 
            gg.id, 
            t.parent 
          FROM 
            client_groups gg 
            JOIN t ON t.id = gg.parent
        ) 
        SELECT 
          id, 
          parent 
        FROM 
          t
      ) p 
      JOIN client_groups nms ON p.parent = nms.id
  ) allp ON cl.client_groups = allp.id 
WHERE 
  cl.client_groups IS NOT NULL -- Сами группы, предки которых присоединяются выше
UNION ALL 
  (
    SELECT 
      c.id, 
      c.name, 
      c.client_groups, 
      g.name 
    FROM 
      clients c 
      JOIN client_groups g ON g.id = c.client_groups
  ) 
ORDER BY 
  id;

-- Задание 2 другими способами получается только через generate_series
  WITH RECURSIVE t AS (
    SELECT 
      1 id 
    UNION ALL 
    SELECT 
      id + 1 
    FROM 
      t 
    WHERE 
      t.id < 4
  ) 
SELECT 
  t.id, 
  t2.id 
FROM 
  t 
  JOIN t AS t2 ON t2.id <= t.id 
ORDER BY 
  t.id;

-- Другой вариант (без Lateral)
WITH t AS (
  SELECT 
    generate_series(1, 4) AS id
) 
SELECT 
  t.id, 
  t2.id 
FROM 
  t 
  JOIN t AS t2 ON t2.id <= t.id 
ORDER BY 
  t.id

-- Другой вариант (с Lateral)
SELECT 
  t.id, 
  t2.id 
FROM 
  (
    SELECT 
      generate_series(1, 4) AS id
  ) t 
  JOIN LATERAL (
    SELECT 
      generate_series(1, t.id) AS id
  ) AS t2 ON t2.id <= t.id 
ORDER BY 
  t.id
```