### MCD
![client-role-mcd](https://github.com/user-attachments/assets/6b283bae-a460-436e-ac26-a52a2536b966)

### MLD
![client-role-mld](https://github.com/user-attachments/assets/c9db6f51-52f2-4b43-b257-f9f461171c04)

### MPD

CREATE TABLE roles (
	id SERIAL,
	contact_role_code VARCHAR(5) NOT NULL UNIQUE,
	contact_role_name VARCHAR(100) NOT NULL UNIQUE,
		CONSTRAINT pk_role_id
			PRIMARY KEY(id)
);

CREATE TABLE customers (
	id SERIAL,
    customer_number INTEGER NOT NULL UNIQUE,
    customer_name VARCHAR(100) NOT NULL UNIQUE,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    api_key VARCHAR(64) NOT NULL UNIQUE,
    consent BOOLEAN,
    role_id INTEGER,
	    CONSTRAINT pk_customer_id
			PRIMARY KEY(id),
			CONSTRAINT fk_roles_id
            FOREIGN KEY(role_id)
            REFERENCES roles(id)
);


CREATE TABLE subscriptions (
	id SERIAL,
	subscription_code VARCHAR NOT NULL UNIQUE,
	subscription_name VARCHAR(100) NOT NULL UNIQUE,
	description VARCHAR(1000) NOT NULL,
	free_subscription BOOLEAN,
	duration_in_months INTEGER NOT NULL,
	maximum_stored_files INTEGER NOT NULL,
		CONSTRAINT pk_subscription_id
			PRIMARY KEY(id)
);