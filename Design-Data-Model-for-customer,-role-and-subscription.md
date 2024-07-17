### MCD
![client-role-mcd](https://github.com/user-attachments/assets/6b283bae-a460-436e-ac26-a52a2536b966)

### MLD
![client-role-mld](https://github.com/user-attachments/assets/c9db6f51-52f2-4b43-b257-f9f461171c04)

### MPD

CREATE TABLE roles (<br>
	id SERIAL,<br>
	contact_role_code VARCHAR(5) NOT NULL UNIQUE,<br>
	contact_role_name VARCHAR(100) NOT NULL UNIQUE,<br>
		CONSTRAINT pk_role_id
			PRIMARY KEY(id)<br>
);<br>

CREATE TABLE customers (<br>
	id SERIAL,<br>
    customer_number INTEGER NOT NULL UNIQUE,<br>
    customer_name VARCHAR(100) NOT NULL UNIQUE,<br>
    first_name VARCHAR(100) NOT NULL,<br>
    last_name VARCHAR(100) NOT NULL,<br>
    email VARCHAR(255) NOT NULL UNIQUE,<br>
    api_key VARCHAR(64) NOT NULL UNIQUE,<br>
    consent BOOLEAN,<br>
    role_id INTEGER,<br>
	    CONSTRAINT pk_customer_id
			PRIMARY KEY(id),<br>
			CONSTRAINT fk_roles_id
            FOREIGN KEY(role_id)
            REFERENCES roles(id)<br>
);


CREATE TABLE subscriptions (<br>
	id SERIAL,<br>
	subscription_code VARCHAR NOT NULL UNIQUE,<br>
	subscription_name VARCHAR(100) NOT NULL UNIQUE,<br>
	description VARCHAR(1000) NOT NULL,<br>
	free_subscription BOOLEAN,<br>
	duration_in_months INTEGER NOT NULL,<br>
	maximum_stored_files INTEGER NOT NULL,<br>
		CONSTRAINT pk_subscription_id
			PRIMARY KEY(id)<br>
);<br>