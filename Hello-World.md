Welcome to the SGTE wiki!
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table driver {
  id integer  [primary key]
  driver_licence integer
}

Table vehicle {
  id integer [primary key]
  plate varchar
}

Table user {
  id integer [primary key]
  name varchar
}

Table order {
  id integer [primary key]
  driver_id varchar
  vehicle_id text
  user_id integer
  status varchar
  created_at timestamp
}


Ref: "user"."id" < "order"."user_id"

Ref: "vehicle"."id" < "order"."vehicle_id"

Ref: "driver"."id" < "order"."driver_id"