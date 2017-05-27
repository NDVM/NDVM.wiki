SQLITE3 database scheme:
```sql
CREATE TABLE system(
	key TEXT,
	value TEXT
);
CREATE UNIQUE INDEX system_id ON system(key ASC);
CREATE TABLE roots (
	rootid INTEGER PRIMARY KEY AUTOINCREMENT,
	path TEXT
);
CREATE UNIQUE INDEX roots_id ON roots(path ASC);
CREATE TABLE media(
	mediaid INTEGER PRIMARY KEY,
	rootid INTEGER,
	path TEXT,
	rating NUMERIC,
	hash TEXT,
	FOREIGN KEY(rootid) REFERENCES roots(rootid)
);
CREATE UNIQUE INDEX media_id ON media(path ASC);
CREATE INDEX media_rating ON media(rating ASC);
CREATE TABLE keywords (
	mediaid INTEGER,
	key TEXT,
	value TEXT,
	FOREIGN KEY(mediaid) REFERENCES media(mediaid)
);
CREATE UNIQUE INDEX keywords_id ON keywords(mediaid ASC, key ASC);
CREATE INDEX keywords_search ON keywords(key ASC, value ASC);
CREATE TABLE tags (
	mediaid INTEGER,
	name TEXT,
	kind TEXT,
	FOREIGN KEY(mediaid) REFERENCES media(mediaid)
);
CREATE UNIQUE INDEX tags_id ON tags(mediaid ASC, name ASC);
CREATE INDEX tags_search ON tags(name ASC);
CREATE INDEX tags_filter ON tags(kind ASC);
```
---
SQL SELECT (all medias) - ``server/db/media.js`` :
```sql
SELECT mediaid, roots.path AS root, media.path AS path, hash FROM media JOIN roots USING (rootid) WHERE 1;
```