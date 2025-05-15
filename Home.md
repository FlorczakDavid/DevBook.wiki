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

CREATE TABLE t_accounts (
    username VARCHAR(255),
    password VARCHAR (72),
    status_email BOOLEAN,
    notif_article BOOLEAN,
    notif_rss BOOLEAN,
    role_name VARCHAR(10) NOT NULL,
    CONSTRAINT pk_t_account PRIMARY KEY (username),
    CONSTRAINT fk_t_accounts_role_name FOREIGN KEY(role_name) REFERENCES t_roles(name)
);

CREATE TABLE t_email (
    uuid_token VARCHAR(36) NOT NULL,
    account_username VARCHAR(255) NOT NULL,
    creation TIMESTAMP NOT NULL,
    expiration TIMESTAMP NOT NULL,
    CONSTRAINT pk_t_email PRIMARY KEY (uuid_token),
    CONSTRAINT fk_account FOREIGN KEY (account_username) REFERENCES t_accounts(username)
);

CREATE TABLE t_2fa (
	pin_code CHAR(4) NOT NULL,
	uuid_token VARCHAR(36) NOT NULL,
	expiration TIMESTAMP,
	username VARCHAR(255) NOT NULL,
	CONSTRAINT t_2fa_fkey PRIMARY KEY (pin_code, uuid_token),
	CONSTRAINT t_2fa_accounts_fkey FOREIGN KEY(username) REFERENCES t_accounts(username)
);

CREATE TABLE t_rss_providers (
    description varchar(255) NULL,
    image_url varchar(255) NULL,
    last_update timestamptz(6) NULL,
    link varchar(255) NULL,
    title varchar(255) NULL,
    url varchar(255) NULL,
    CONSTRAINT pk_t_rss_providers PRIMARY KEY (url)
);

CREATE TABLE t_articles (
	url varchar(255) NOT NULL ,
	title varchar(100) NOT NULL ,
	image_path varchar(255),
	description varchar(255),
	authors varchar(100),
        published_date timestamptz(6) NULL,
        provider_url varchar(255) NULL,
	CONSTRAINT pk_t_articles PRIMARY KEY (url),
	CONSTRAINT uq_t_articles_title UNIQUE (title),
        CONSTRAINT fk_t_articles_provider_url FOREIGN KEY (provider_url) REFERENCES t_rss_providers(url)
);

```
