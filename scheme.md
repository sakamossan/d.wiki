## tables

```sql
CREATE TABLE "scrape_shop" (
  "created" datetime NOT NULL,
  "modified" datetime NOT NULL,
  "id" varchar(64) NOT NULL PRIMARY KEY,
  "area" varchar(8) NOT NULL
);

CREATE TABLE "db_girl" (
  "created" datetime NOT NULL,
  "modified" datetime NOT NULL,
  "id" varchar(16) NOT NULL PRIMARY KEY,
  "name" varchar(16) NOT NULL,
  "age" smallint unsigned NOT NULL,
  "img_url" varchar(256) NOT NULL,
  "shop_id" varchar(64) NOT NULL REFERENCES "scrape_shop" ("id")
);

CREATE TABLE "db_statuslog" (
  "created" datetime NOT NULL,
  "modified" datetime NOT NULL,
  "id" varchar(64) NOT NULL PRIMARY KEY,
  "checked_at" datetime NOT NULL,
  "status" varchar(8) NULL,
  "attendance_id" varchar(32) NOT NULL REFERENCES "db_attendance" ("id")
);

CREATE TABLE "db_attendance" (
  "created" datetime NOT NULL,
  "modified" datetime NOT NULL,
  "id" varchar(32) NOT NULL PRIMARY KEY,
  "date" date NOT NULL,
  "clock_in" datetime NOT NULL,
  "clock_out" datetime NOT NULL,
  "girl_id" varchar(16) NOT NULL REFERENCES "db_girl" ("id")
);
```


## views

[Example - girl_stat](http://ec2-52-193-30-21.ap-northeast-1.compute.amazonaws.com/queries/6/source)

```sql
CREATE VIEW girl_stat AS SELECT
  db_girl.*,
  SUM(wait) wait,
  SUM(work) work,
  ((((("http://www.cityheaven.net/" || scrape_shop.area) || "/") || scrape_shop.id) || "/A6GirlDetailProfile/?girlId=") || db_girl.id) as url
FROM (
    SELECT
      db_attendance.girl_id girl_id,
      CASE db_statuslog.status WHEN 'wait' THEN 1 ELSE 0 END wait,
      CASE db_statuslog.status WHEN 'work' THEN 1 ELSE 0 END work
    FROM
      db_statuslog
    JOIN
      db_attendance ON db_statuslog.attendance_id = db_attendance.id
) t
JOIN
  db_girl ON db_girl.id = t.girl_id,
  scrape_shop ON scrape_shop.id = db_girl.shop_id
GROUP BY t.girl_id;
```
