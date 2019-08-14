```sql
CREATE TABLE public.tb01_cliente (
	id serial PRIMARY KEY,
	nome varchar(500) NULL
);

CREATE TABLE public.tb02_pedido (
	id serial PRIMARY KEY,
	cliente_id int8 NULL,
	status varchar(500) NULL
);
```
