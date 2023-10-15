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

### PUT create a new museum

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

### PUT create a new museum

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

#### Listing existing stubs & proxy configs as YAML string

<details>
 <summary><code>GET</code> <code><b>/</b></code> <code>(gets all in-memory stub & proxy configs)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |

##### Example cURL

> ```javascript
>  curl --location 'http://localhost:4000/api/v1/museums' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJpZCI6MSwicm9sZSI6IkFETUlOIiwiaWF0IjoxNjk1ODE5MjAyLCJpc3MiOiJzZXJ2ZXIiLCJhdWQiOiJ1c2VyIiwiZXhwIjoxNjk1ODI2NDAyNzUxfQ.OfXFX_XvHEBsKrXY3VW3OixmV4vIZgS_kLNu6CSaujo' \
--data '{
    
    "description": "Museum description very large building lots and lots of items and categories"
}'
> ```

</details>

<details>
 <summary><code>GET</code> <code><b>/{stub_numeric_id}</b></code> <code>(gets stub by its resource-id-{stub_numeric_id} in the YAML config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/0
> ```

</details>

<details>
  <summary><code>GET</code> <code><b>/{uuid}</b></code> <code>(gets stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/some-unique-uuid-string
> ```

</details>


<details>
  <summary><code>GET</code> <code><b>/proxy-config/default</b></code> <code>(gets <b>default</b> proxy-config)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/proxy-config/default
> ```

</details>


<details>
  <summary><code>GET</code> <code><b>/proxy-config/{uuid}</b></code> <code>(gets proxy config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | YAML string                                                         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X GET -H "Content-Type: application/json" http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------


#### Updating existing stubs & proxy configs

<details>
  <summary><code>PUT</code> <code><b>/{stub_numeric_id}</b></code> <code>(updates stub by its resource-id-{stub_numeric_id} in the config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Stub request index#<stub_numeric_id> updated successfully"`        |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/0
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/{uuid}</b></code> <code>(updates stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Stub request uuid#<uuid> updated successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/some-unique-uuid-string
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/proxy-config/default</b></code> <code>(updates <b>default</b> proxy-config)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#default updated successfully`                    |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/proxy-config/default
> ```

</details>

<details>
  <summary><code>PUT</code> <code><b>/proxy-config/{uuid}</b></code> <code>(updates proxy-config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#<uuid> updated successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |
> | `405`         | `text/html;charset=utf-8`         | None                                                                |

##### Example cURL

> ```javascript
>  curl -X PUT -H "Content-Type: application/json" --data @put.json http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------

#### Deleting existing stubs & proxy configs

<details>
  <summary><code>DELETE</code> <code><b>/</b></code> <code>(deletes all in-memory stub & proxy configs)</code></summary>

##### Parameters

> None

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `All in-memory YAML config was deleted successfully`                |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/
> ```

</details>

<details>
  <summary><code>DELETE</code> <code><b>/{stub_numeric_id}</b></code> <code>(deletes stub by its resource-id-{stub_numeric_id} in the config)</code></summary>

##### Parameters

> | name              |  type     | data type      | description                         |
> |-------------------|-----------|----------------|-------------------------------------|
> | `stub_numeric_id` |  required | int ($int64)   | The specific stub numeric id        |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Stub request index#<stub_numeric_id> deleted successfully`         |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/0
> ```

</details>


<details>
  <summary><code>DELETE</code> <code><b>/{uuid}</b></code> <code>(updates stub by its defined uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                          |
> |--------|------------|----------------|------------------------------------------------------|
> | `uuid` |  required  | string         | The specific stub unique idendifier                  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Stub request uuid#<uuid> deleted successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/some-unique-uuid-string
> ```

</details>


<details>
  <summary><code>DELETE</code> <code><b>/proxy-config/{uuid}</b></code> <code>(deletes proxy-config by its uuid property)</code></summary>

##### Parameters

> | name   |  type      | data type      | description                                                  |
> |--------|------------|----------------|--------------------------------------------------------------|
> | `uuid` |  required  | string         | The specific proxy config unique idendifier                  |

##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `200`         | `text/plain;charset=UTF-8`        | `Proxy config uuid#<uuid> deleted successfully`                     |
> | `400`         | `application/json`                | `{"code":"400","message":"Bad Request"}`                            |

##### Example cURL

> ```javascript
>  curl -X DELETE -H "Content-Type: application/json" http://localhost:8889/proxy-config/some-unique-uuid-string
> ```

</details>

------------------------------------------------------------------------------------------