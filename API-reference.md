# Museum app API reference
Here you can reference how to use a specific API route from museum app.
## Museum
<details>
 <summary><code>GET</code> <code><b>/museums</b></code> <code>Get a list of museums</code></summary>

### GET museums
Returns a list of museums and if there is a next page.
#### Query parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| page      |  optional | number | Page number (page ∈ &#8469;) |
| pageSize  |  optional | number | Amount of museums per page (pageSize ∈ &#8469; &#8745; [5,30]) |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "museums": [
        {
            "id": 8,
            "name": "Uffizi Gallery",
            "description": "Uffizi Gallery",
            "imageUrl": null
        },
        {
            "id": 9,
            "name": "The Metropolitan Museum of Art",
            "description": "The Metropolitan Museum of Art",
            "imageUrl": null
        },
        {
            "id": 14,
            "name": "ggasg",
            "description": "gasgs",
            "imageUrl": null
        },
        {
            "id": 15,
            "name": "ggasg",
            "description": "gasgs",
            "imageUrl": null
        },
        {
            "id": 16,
            "name": "ggasg",
            "description": "gasgs",
            "imageUrl": null
        }
    ],
    "hasNext": true
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "page",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/v1/museums?page=2&pageSize=5'
```

</details>

<details>
 <summary><code>GET</code> <code><b>/museums/:museumId</b></code> <code>Get a single museum</code></summary>

### GET a museum

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "museum": {
        "id": 7,
        "name": "Rijksmuseum",
        "description": "Rijksmuseum",
        "imageUrl": null
    }
}
```

</td>
</tr>
<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Museum not found"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "museumId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/v1/museums/1'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/museums</b></code> <code>Create a new museum (ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### POST create a new museum

#### Headers 
| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| name        |  required | string   | Title of the museum |
| description |  required | string   | Description of the museum |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>201</td>
<td>application/json</td>
      <td>

```json
{
    "museum": {
        "id": 20,
        "name": "MusMus4",
        "description": "Museum description very large building lots and lots of items and categories",
        "imageUrl": null
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "name",
            "message": "Required"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
 curl --location 'http://localhost:4000/api/v1/museums' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIbzI1NiJ9.ey...gS_kLNb1Cdaujo' \
--data '{
    "name": "MusMus4",
    "description": "Museum description very large building lots and lots of items and categories"
}'
```

</details>

<details>
 <summary><code>PUT</code> <code><b>/museums/:museumId</b></code> <code>Update museum data (ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### PUT update museum data

Updates museum values in database and returns an object with the updated values.

#### Headers 
| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| name        |  required | string   | Title of the museum |
| description |  required | string   | Description of the museum |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "museum": {
        "id": 6,
        "name": "Museum22",
        "description": "Some changed lorem ipsum whatever it means in latin and thats it",
        "imageUrl": null
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Museum not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "name",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request PUT 'http://localhost:4000/api/v1/museums/64' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIbzI1NiJ9.ey...gS_kLNb1Cdaujo' \
--data '{
    "name": "Museum22",
    "description": "Some changed lorem ipsum whatever it means in latin and thats it"
}'
```

</details>

<details>
 <summary><code>DELETE</code> <code><b>/museums/:museumId</b></code> <code>Delete a museum (ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### DELETE a museum

Deletes a museum and all categories and items within those categories.

#### Headers 
| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>204</td>
<td></td>
      <td>


</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Museum not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "museumId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request DELETE 'http://localhost:4000/api/v1/museums/18' \
--header 'Authorization: Bearer eyJhbGciOiJIbzI1NiJ9.ey...gS_kLNb1Cdaujo'
```

</details>

------------------------------------------------------------------------------------------

## Categories
<details>
 <summary><code>GET</code> <code><b>/museums/:museumId/categories</b></code> <code>Get a list of museum categories</code></summary>

### GET museum categories
#### Query parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| page      |  optional | number | Page number (page ∈ &#8469;) |
| pageSize  |  optional | number | Amount of categories per page (pageSize ∈ &#8469; &#8745; [5,30]) |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "categories": [
        {
            "id": 15,
            "createdAt": "2023-09-28T18:13:36.121Z",
            "name": "fffg",
            "description": "ffgsg",
            "museumId": 1,
            "imageUrl": null
        },
        {
            "id": 16,
            "createdAt": "2023-09-28T18:13:37.374Z",
            "name": "fffg",
            "description": "ffgsg",
            "museumId": 1,
            "imageUrl": null
        },
        {
            "id": 17,
            "createdAt": "2023-09-28T18:13:38.465Z",
            "name": "fffg",
            "description": "ffgsg",
            "museumId": 1,
            "imageUrl": null
        },
        {
            "id": 18,
            "createdAt": "2023-09-28T18:13:39.564Z",
            "name": "fffg",
            "description": "ffgsg",
            "museumId": 1,
            "imageUrl": null
        },
        {
            "id": 20,
            "createdAt": "2023-09-28T18:13:41.692Z",
            "name": "fffg",
            "description": "ffgsg",
            "museumId": 1,
            "imageUrl": null
        }
    ],
    "hasNext": true
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "page",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/v1/museums/1/categories?page=1&pageSize=10'
```

</details>

<details>
 <summary><code>GET</code> <code><b>/museums/:museumId/categories/:categoryId</b></code> <code>Get a single category</code></summary>

### GET a category

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "category": {
        "id": 30,
        "createdAt": "2023-10-15T19:15:15.003Z",
        "name": "Paintings",
        "description": "Until recently, the prevailing view assumed lorem ipsum was born as a nonsense text.",
        "museumId": 7,
        "imageUrl": null,
        "museum": {
            "name": "Rijksmuseum"
        }
    },
    "canEdit": false
}
```

</td>
</tr>
<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Category not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "categoryId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request GET 'http://localhost:4000/api/v1/museums/7/categories/30'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/museums/:museumId/categories</b></code> <code>Create a new category(ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### POST create a new category

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| name        |  required | string   | Title of the category |
| description |  required | string   | Description of the category |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>201</td>
<td>application/json</td>
      <td>

```json
{
    "category": {
        "id": 31,
        "createdAt": "2023-10-15T19:27:02.734Z",
        "name": "Description about the sculptures category",
        "description": "Sculptures",
        "museumId": 1,
        "imageUrl": null
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "name",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request POST 'http://localhost:4000/api/v1/museums/1/categories' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI...t9CJfajntlpL3WRzd4' \
--header 'Content-Type: application/json' \
--data-raw '{
    "description": "Sculptures",
    "name": "Description about the sculptures category"
}'
```

</details>

<details>
 <summary><code>PUT</code> <code><b>/museums/:museumId/categories/:categoryId</b></code> <code>Update category data (ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### PUT update category data

Updates museum values in database and returns an object with the updated values.

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| name        |  required | string   | Title of the category |
| description |  required | string   | Description of the category |
| museumId | optional | number | The id of a museum you want to move this category to |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "category": {
        "id": 32,
        "createdAt": "2023-10-15T19:31:08.794Z",
        "name": "Sculptures2",
        "description": "Sculptures from 91th century.",
        "museumId": 2,
        "imageUrl": null
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Category not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "name",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request PUT 'http://localhost:4000/api/v1/museums/1/categories/32' \
--header 'Authorization: Bearer eyJhbGciOi...ntlpL3WRzd4' \
--header 'Content-Type: application/json' \
--data-raw '{
    "description": "Sculptures from 91th century.",
    "name": "Sculptures2",
    "museumId": 2
}'
```

</details>

<details>
 <summary><code>DELETE</code> <code><b>/museums/:museumId/categories/:categoryId</b></code> <code>Delete a category(ADMIN)</code></summary>
<br />
<b>USER MUST BE AN ADMIN</b>

### DELETE a category

Deletes the category and all the items in it.

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>204</td>
<td></td>
      <td>


</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Category not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "categoryId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request DELETE 'http://localhost:4000/api/v1/museums/2/categories/32' \
--header 'Authorization: Bearer eyJhbGciOiJ...jntlpL3WRzd4'
```

</details>

------------------------------------------------------------------------------------------

## Items
<details>
 <summary><code>GET</code> <code><b>/museums/:museumId/categories/:categoryId/items</b></code> <code>Get a list of museum category items</code></summary>

### GET museum category items
#### Query parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| page      |  optional | number | Page number (page ∈ &#8469;) |
| pageSize  |  optional | number | Amount of items per page (pageSize ∈ &#8469; &#8745; [5,30]) |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "items": [
        {
            "id": 35,
            "title": "painting1",
            "description": "This is an incredible painting",
            "imageUrl": null,
            "categoryId": 30
        },
        {
            "id": 36,
            "title": "painting2",
            "description": "This is an incredible painting2",
            "imageUrl": null,
            "categoryId": 30
        },
        {
            "id": 37,
            "title": "painting3",
            "description": "This is an incredible painting3",
            "imageUrl": null,
            "categoryId": 30
        }
    ],
    "hasNext": false
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "page",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request GET 'http://localhost:4000/api/v1/museums/7/categories/30/items'
```

</details>

<details>
 <summary><code>GET</code> <code><b>/museums/:museumId/categories/:categoryId/items/itemId</b></code> <code>Get a single item</code></summary>

### GET an item

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |
| itemId |  required | number                  | The id of the item |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "item": {
        "id": 35,
        "title": "painting1",
        "description": "This is an incredible painting",
        "imageUrl": null,
        "categoryId": 30,
        "Category": {
            "id": 30,
            "createdAt": "2023-10-15T19:15:15.003Z",
            "name": "Paintings",
            "description": "Until recently, the prevailing view assumed lorem ipsum was born as a nonsense text.",
            "museumId": 7,
            "imageUrl": null,
            "museum": {
                "name": "Rijksmuseum",
                "id": 7
            }
        }
    }
}
```

</td>
</tr>
<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Item not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "itemId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/v1/museums/7/categories/30/items/35'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/museums/:museumId/categories/:categoryId/items</b></code> <code>Create a new item</code></summary>
<br />

### POST create a new item in a category
New items can only be created by users who have <b>Curator</b> role and has access to the category assigned by the <b>Admin</b>. Or can be created by the <b>Admin</b>

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| title |  required | string   | Title of the item |
| description |  required | string   | Description of the item |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>201</td>
<td>application/json</td>
      <td>

```json
{
    "item": {
        "id": 38,
        "title": "Alexander Calder",
        "description": "This is my description3",
        "imageUrl": null,
        "categoryId": 30
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "title",
            "message": "Required"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/v1/museums/7/categories/30/items' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOi...NiZ2CmDRN5QO4' \
--data '{
    "title": "Alexander Calder",
    "description": "This is my description3"
}'
```

</details>

<details>
 <summary><code>PUT</code> <code><b>/museums/:museumId/categories/:categoryId/items/:itemId</b></code> <code>Update item data</code></summary>
<br />

### PUT update item data
Items can only be updated by users who have <b>Curator</b> role and has access to the category assigned by the <b>Admin</b>. Or can be updated by the <b>Admin</b>

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |
| itemId |  required | number                  | The id of the item |

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| title |  required | string   | Title of the item |
| description |  required | string   | Description of the item |
| newCategoryId | optional | number | Change item category. The category must exist and curator must have editing access to the category where the item will be moved. |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "item": {
        "id": 35,
        "title": "new Title",
        "description": "new Description!",
        "imageUrl": null,
        "categoryId": 31
    }
}
```

</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "New category doesn't exists"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "title",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request PUT 'http://localhost:4000/api/v1/museums/7/categories/30/items/35' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOi...ZMuZ7ENiZ2CmDRN5QO4' \
--data '{
    "title": "new Title",
    "description": "new Description!",
    "newCategoryId": 31
}'
```

</details>

<details>
 <summary><code>DELETE</code> <code><b>/museums/:museumId/categories/:categoryId/items/:itemId</b></code> <code>Delete an item</code></summary>
<br />

### DELETE an item
Items can only be deleted by users who have <b>Curator</b> role and has access to the category assigned by the <b>Admin</b>. Or can be deleted by the <b>Admin</b>

#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| museumId  |  required | number                  | The id of the museum |
| categoryId |  required | number                  | The id of the category |
| itemId |  required | number                  | The id of the item |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>204</td>
<td></td>
      <td>


</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid access token"
    ]
}
```

</td>
</tr>

<tr>
<td>404</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Item not found!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "itemId",
            "message": "Expected number, received nan"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request DELETE 'http://localhost:4000/api/v1/museums/7/categories/30/items/36' \
--header 'Authorization: Bearer eyJhbGciOi...ZMuZ7ENiZ2CmDRN5QO4'
```

</details>

------------------------------------------------------------------------------------------

## Auth
<details>
 <summary><code>POST</code> <code><b>/auth/register</b></code> <code>Register a new user</code></summary>

### POST register a new user
Registers a new user.

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| name | required | string | User name |
| surname | required | string | User surname |
| email |  required | string   | User email |
| password |  required | string   | User password |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>201</td>
<td>application/json</td>
      <td>
</td>
</tr>

<tr>
<td>409</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "user with that email already exists!"
    ]
}
```

</td>
</tr>
<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "email",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/auth/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Sterling",
    "surname": "Falcon",
    "email": "Sterling2@gmail.com",
    "password": "Sterling1"
}'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/auth/login</b></code> <code>Login with credentials</code></summary>

### POST Login with credentials
Tries to login user with passed credentials. Returns access and refresh tokens on success.

#### JSON body parameters

| name      |  type     | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| email |  required | string   | User email |
| password |  required | string   | User password |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>application/json</td>
      <td>

```json
{
    "accessToken": "eyJhbGciOiJIU...uyqhlN-8XY9d_-Y",
    "expiresIn": 7197000,
    "name": "Sterling",
    "surname": "Falcon",
    "email": "Sterling2@gmail.com",
    "role": "GUEST"
}
```

And refreshToken cookie is in a header
</td>
</tr>
<tr>
<td>401</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "email or password is incorrect!"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        {
            "field": "email",
            "message": "Expected string, received null"
        }
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location 'http://localhost:4000/api/auth/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "Sterling2@gmail.com",
    "password": "Sterling1"
}'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/auth/refresh</b></code> <code>Refresh access token</code></summary>
<br />

### POST refresh access token
Refreshes access token, invalidates refresh token and return a new refresh token in a header.

#### Cookies

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| refreshToken | required | string | Cookie of login refresh token |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>201</td>
<td>application/json</td>
      <td>

```json
{
    "accessToken": "eyJhbGciOiJIUzI...eL9B5zpOE",
    "expiresIn": 7197000
}
```

And a cookie in a header
</td>
</tr>
<tr>
<td>403</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid or expired refresh token"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Missing a refresh token!"
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request POST 'http://localhost:4000/api/auth/refresh' \
--header 'Cookie: refreshToken=eyJhbGciOiJI...YTajKLtWrbz0'
```

</details>

<details>
 <summary><code>POST</code> <code><b>/auth/logout</b></code> <code>Logout the user</code></summary>
<br />

### PUT logout the user
Invalidates all user refresh tokens.
#### Headers

| name      | type      | data type               | description                                                           |
|-----------|-----------|-------------------------|-----------------------------------------------------------------------|
| Authorization | required | string | Token must be a <b>bearer</b> token |

#### Responses
<table>
   <tr>
      <td>HTTP Code</td> <td>Content-Type</td><td>Response</td>
   </tr>
   <tr>
      <td>200</td>
<td>text/plain</td>
      <td>

```
OK
```

</td>
</tr>
<tr>
<td>403</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Invalid or expired refresh token"
    ]
}
```

</td>
</tr>

<tr>
<td>422</td>
<td>application/json</td>
<td>

```json
{
    "errors": [
        "Missing accessToken in headers!"
    ]
}
```

</td>
</tr>
</table>

#### Example cURL

```sh
curl --location --request POST 'http://localhost:4000/api/auth/logout' \
--header 'Authorization: Bearer eyJhbGciOiJI...eMBsoDMk5ng1Lq8bfyKsNU'
```

</details>

------------------------------------------------------------------------------------------