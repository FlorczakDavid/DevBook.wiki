Welcome to the DevBook wiki!
# Conception et modélisation de la base de données
## MCD

## MLD

## MPD
```sql
CREATE TABLE t_roles(
	name varchar(10),
	role_default boolean,
	CONSTRAINT t_role_pkey PRIMARY KEY (name)
);

CREATE TABLE t_2fa (
	pin_code CHAR(4) NOT NULL,
	uuid_token VARCHAR(36) NOT NULL,
	expiration TIMESTAMP,
	user_id INT NOT NULL,
	CONSTRAINT t_2fa_fkey PRIMARY KEY (pin_code, uuid_token),
	CONSTRAINT t_2fa_accounts_fkey FOREIGN KEY(user_id) REFERENCES t_accounts(id)
);
```
