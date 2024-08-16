
# 正则匹配

```sql
-- 匹配数字
select '123456' rlike '^\\d+$';  -- true
select '123456a' rlike '^\\d+$';  -- false

```

