# Database Schema

## Adobe Stock License Request

A table that is used to store temporary request identifier to map the licensing request to an admin user and track licensing request status.

![Adobe Stock License Request DB](https://user-images.githubusercontent.com/2028541/57306923-8ac7a800-70db-11e9-907d-e06e173f613d.png)

## Adobe Stock User Profile

A table that is used to store Adobe stock user profile details used for personalization and access/refresh tokens to keep the admin user account connected to Adobe stock API.

![Adobe Stock User Profile DB](https://user-images.githubusercontent.com/2028541/57305536-286da800-70d9-11e9-9abf-d223fbb16ff5.png)

## Image Metadata Storage

In order to implement replace preview to licensed image functionality, we should store information about the uploaded image.

Consider storing as much information as possible to simplify further features development.

![Database Schema](https://user-images.githubusercontent.com/2028541/57133561-13241100-6d9b-11e9-9807-b32abd1236e4.png)

# Fields details

## Adobe Stock License Request

### abode_stock_request table

| Field               |  Data Type | Description |
|---------------------|-----------|-------------|
| id                  | int       | primary key |
| admin_user_id       | int       | Foreign key admin_user.user_id |
| request_id          | string    | Generated unique identifier of the request |

## Adobe Stock User Profile

### adobe_stock_profile table

The table is populated based on data returned from Adobe authentication callback

| Field               | Search Response Field | Data Type | Description |
|---------------------|-----------------------|-----------|-------------|
| id                  | N/A                   | int       | primary key |
| adobe_id            | userId                | int       |             |
| admin_user_id       | N/A                   | int       | Foreign key admin_user.user_id |
| display_name        | displayName           | string    |             |
| preferred_languages | preferred_languages   | string    | json representation of array of languages |
| account_type        | account_type          | string    |             |
| access_token        | access_token          | string    |             |
| refresh_token       | refresh_token         | string    |             |
| created_at          | N/A                   | date    |             |
| updated_at          | N/A                   | date    |             |

## Image Metadata Storage

### adobe_stock_asset table

| Field            | API Field        | Data Type    | Description                                              |
|------------------|------------------|--------------|----------------------------------------------------------|
| id               | N/A              | int          | primary key                                              |
| media_type_id    | N/A              | int          | Foreign key adobe_stock_media_type.id                    |
| category_id      | N/A              | int          | Foreign key adobe_stock_category.id                |
| creator_id       | creator_id       | int          | Foreign key adobe_stock_creator.id                 |
| premium_level_id | N/A              | int          | Foreign key adobe_stock_premium_level.id                 |
| path             | N/A              | int          | Filesystem image path (relative to media directory root) |
| adobe_id         | id               | int          | Asset's unique identifier on adobe stock side            |
| stock_id         | stock_id         | string       |                                                          |
| is_licensed      | is_licensed      | int          | Is image licensed and downloaded                         |
| title            | title            | string       | Asset's title                                            |
| preview_url      | comp_url         | string       | URL to the watermarked version of the asset              |
| preview_width    | comp_width       | int          | complementary (unlicensed) image pixels width            |
| preview_height   | comp_height      | int          | complementary (unlicensed) image pixels height           |
| width            | width            | int          | licensed width                                           |
| height           | height           | int          | licensed height                                          |
| url              |                  | int          | licensed image url                                       |
| country_name     | country_name     | string       |                                                          |
| details_url      | details_url      | string       | URL to the Adobe Stock details page for the asset. If you pass the Authorization header with the call, Adobe Stock generates an SSO jump URL |
| vector_type      | vector_type      | string\|null | "svg" or "zip" (ai/eps) for vector images                |
| content_type     | content_type     | string       | Mime type of the asset's content.                        |
| creation_date    | creation_date    | string       |                                                          |
| created_at       | N/A              | string       |                                                          |
| updated_at       | N/A              | string       |                                                          |

### adobe_stock_category table

| Field    | Search Response Field | Data Type | Description |
|----------|-----------------------|-----------|-------------|
| id       | N/A                   | int       | primary key |
| adobe_id | category.id           | int       |             |
| name     | category.name         | string    |             |

### adobe_stock_asset_keyword table

| Field      | Data Type | Description                              |
|------------|-----------|------------------------------------------|
| asset_id   | int       | Foreign key adobe_stock_asset.id         |
| keyword_id | int       | Foreign key adobe_stock_keyword.id |

### adobe_stock_keyword table

| Field    | API Field             | Data Type | Description |
|----------|-----------------------|-----------|-------------|
| id       | N/A                   | int       | primary key |
| keyword  | keywords              | string    |             | 

### adobe_stock_creator table

| Field        | API Field             | Data Type | Description           |
|--------------|-----------------------|-----------|-----------------------|
| id           | N/A                   | int       | primary key           |
| adobe_id     | creator_id            | int       |                       | 
| creator_name | creator_name          | string    | Asset creator's name  |

### adobe_stock_media_type table

| Field         | API Field             | Data Type | Description           |
|---------------|-----------------------|-----------|-----------------------|
| id            | N/A                   | int       | primary key           |
| adobe_id      | media_type_id         | int       | adobe assets type     |
| name          | name                  | string    | assets type name      |

### adobe_stock_premium_level table

| Field            | API Field             | Data Type | Description           |
|------------------|-----------------------|-----------|-----------------------|
| id               | N/A                   | int       | primary key           |
| adobe_id         | premium_level_id      | int       |                       |
| name             | name                  | string    | premium level name    |