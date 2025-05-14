Welcome to the DevBook wiki!
# Conception et modélisation de la base de données
## MCD

## MLD

## MPD
```sql
CREATE TABLE t_accounts (
    id int GENERATED ALWAYS AS IDENTITY,
    username VARCHAR(255),
    password VARCHAR (72),
    status_email BOOLEAN,
    notif_article BOOLEAN,
    notif_rss BOOLEAN,
    role_id INT NOT NULL,
    CONSTRAINT pk_t_account PRIMARY KEY (id),
    CONSTRAINT uq_t_account_username UNIQUE (username),
    CONSTRAINT fk_t_accounts_role_id FOREIGN KEY(role_id) REFERENCES t_roles(id)
);

CREATE TABLE t_roles(
	name varchar(10),
	role_default boolean,
	CONSTRAINT t_role_pkey PRIMARY KEY (name)
);

CREATE TABLE t_email (
    id BIGSERIAL PRIMARY KEY,
    uuid_token VARCHAR(36) NOT NULL,
    account_id BIGINT NOT NULL,
    creation TIMESTAMP NOT NULL,
    expiration TIMESTAMP NOT NULL,
    CONSTRAINT fk_account FOREIGN KEY (account_id) REFERENCES t_accounts (id) ON DELETE CASCADE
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
