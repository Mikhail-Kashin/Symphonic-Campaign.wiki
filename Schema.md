

# Main Feature Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userName | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

## `artists`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | string | not null
createdAt | timestamp | not null
updatedAt | timestamp| not null


## `albums`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | string | not null
artistId | int | not null, foreign key
name | int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `artistId` references `artists` table

## `tracks`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
artistId | int | not null, foreign key
albumId | int | not null, foreign key
name | string | not null
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `artistId` references `artists` table
* `albumId` references `albums` table

