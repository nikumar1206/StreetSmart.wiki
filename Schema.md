# Postgres Database Schema

## Users

| column name     	| datatype 	| details                   	|
|-----------------	|----------	|---------------------------	|
| id              	| integer  	| not null, primary key     	|
| name            	| string   	| not null                  	|
| email           	| string   	| not null, indexed, unique 	|
| phone           	| string   	|                           	|
| password_digest 	| string   	| not null                  	|
| session_token   	| string   	| not null, indexed         	|
| created_at      	| datetime 	| not null                  	|
| updated_at      	| datetime 	| not null                  	|

has_many listings

has_many saved_listings