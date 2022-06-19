## [`Users`](https://github.com/nikumar1206/StreetSmart/wiki/schema#users)

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| `id`              	| integer  	| not null, primary key     	|
| `name`            	| string   	| not null, indexed             |
| `email`           	| string   	| not null, indexed, unique 	|
| `phone`           	| string   	| not null                      |
| `password_digest` 	| string   	| not null                  	|
| `session_token`   	| string   	| not null, indexed, unique     |
| `created_at`      	| datetime 	| not null                  	|
| `updated_at`      	| datetime 	| not null                  	|

has_many listings

has_many saved_listings

## [`Listings`](https://github.com/nikumar1206/StreetSmart/wiki/schema#listings)
| column name  	| datatype 	| details                   	|
|--------------	|----------	|---------------------------	|
| `id`           	| integer  	| not null, primary key     	|
| `name`         	| string   	| not null                  	|
| `location`     	| string   	| not null, indexed, unique 	|
| `neighborhood` 	| string   	| not null, indexed         	|
| `zip`          	| integer  	| not null, indexed         	|
| `rent?`        	| boolean  	| default false             	|
| `own?`         	| boolean  	| default false             	|
| `type`         	| string   	| indexed                   	|
| `owner_id`     	| integer  	| not null, indexed         	|
| `price`        	| integer  	| not null                  	|
| `beds`         	| integer  	| indexed                   	|
| `bath`         	| integer  	| indexed                   	|
| `created_at`   	| datetime 	| not null                  	|
| `updated_at`   	| datetime 	| not null                  	|

## [`Saved Listings`](https://github.com/nikumar1206/StreetSmart/wiki/schema#saved_listings)
| column name 	| datatype 	| details               	|
|-------------	|----------	|-----------------------	|
| `id`          	| integer  	| not null, primary key 	|
| `listing_id`  	| string   	| not null, indexed     	|
| `user_id`     	| string   	| not null, indexed     	|
| `created_at`  	| datetime 	| not null              	|
| `updated_at`  	| datetime 	| not null              	|
