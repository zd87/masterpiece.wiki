# User table
```
CREATE TABLE public."user" (
	id serial NOT NULL,
	sesame_id varchar(7) NOT NULL,
	"password" varchar(255) NOT NULL,
	CONSTRAINT user_pk PRIMARY KEY (id),
	CONSTRAINT user_un UNIQUE (sesame_id)
);
```
![](https://github.com/zd87/masterpiece/blob/dev/assets/MPD/ER_user_table.png)