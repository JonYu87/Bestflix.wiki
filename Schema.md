# Postgres Database Schema

## `Users`

| **Column name**   	| **Data Type**  	| **Details**  	|
|---	|---	|---	|
| `id`  	| integer  	|  not null, primary key 	|
| `username`  	| string  	|  not null, unique, indexed 	|
| `email`  	| string  	|  not null, unique, indexed 	|
| `password digest`  	| string  	|  not null	|
| `session token`  	| string  	|  not null, unique, indexed	|
| `created_at`  	| datetime  	|  not null	|
| `updated_at`  	| datetime  	|  not null	|
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `Videos`

| **Column name**   	| **Data Type**  	| **Details**  	|
|---	|---	|---	|
| `id`  	| integer  	|  not null, primary key 	|
| `title`  	| string  	|  not null, indexed 	|
| `description` 	| string  	|  not null	|
| `duration` 	| integer  	|  not null	|
| `year`  	| integer  	|  not null	|
| `created_at`  	| datetime  	|  not null	|
| `updated_at`  	| datetime  	|  not null	|
* index on `title`
* will belong to a `genre`

## `Genre`

| **Column name**   	| **Data Type**  	| **Details**  	|
|---	|---	|---	|
| `id`  	| integer  	|  not null, primary key 	|
| `name`  	| string  	|  not null, unique, indexed 	|
| `created_at`  	| datetime  	|  not null	|
| `updated_at`  	| datetime  	|  not null	|
* index and uniqueness on `name`

## `VideoGenres`

| **Column name**   	| **Data Type**  	| **Details**  	|
|---	|---	|---	|
| `id`  	| integer  	|  not null, primary key 	|
| `genre_id`  	| string  	|  not null 	|
| `video_id`  	| string  	|  not null	|
| `created_at`  	| datetime  	|  not null	|
| `updated_at`  	| datetime  	|  not null	|
* joins table for videos with multiple genres

## `MyList`

| **Column name**   	| **Data Type**  	| **Details**  	|
|---	|---	|---	|
| `id`  	| integer  	|  not null, primary key 	|
| `video_id`  	| integer  	|  not null	|
| `user_id`  	| integer  	|  not null	|
| `created_at`  	| datetime  	|  not null	|
| `updated_at`  	| datetime  	|  not null	|
* This will allow the user to have a list of their favorite movies



