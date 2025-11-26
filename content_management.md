
# Content Management Module

The Content Management Module in the website designed to allow administrators to customize and manage various aspects of the system's settings, preferences, and operational parameters. This module ensures that the application can be tailored to meet the specific needs and workflows of the company.

## 1. Configuration for content management modules:

## 1.1 Forms And Template Authority Configuration:

The reason for Authority configuration is when creating a forms and template data so that the system can manage forms and template.

### API Reference

### (a) Create a authority

- #### Endpoint: `/api/v1/content/config/ft-authority/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "NBR",
  "identifier": "nbr"
}
```

#### Response:

```json
{
  "success": true,
  "message": "NBR is created successfully!",
  "data": {
    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "title": "NBR",
    "identifier": "nbr",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-25T08:09:48.550Z",
    "updatedAt": "2024-07-25T08:09:48.550Z"
  }
}
```

### (b) Get all private authorities

- #### Endpoint: `/api/v1/content/config/ft-authority/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Authorities are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
                "title": "NBR",
                "status": "ACTIVATED",
                "createdAt": "2024-07-25T08:09:48.550Z",
                "updatedAt": "2024-07-25T08:09:48.550Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public authorities

- #### Endpoint: `/api/v1/content/config/ft-authority/public`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Authorities are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
                "title": "NBR",
                "status": "ACTIVATED",
                "createdAt": "2024-07-25T08:09:48.550Z",
                "updatedAt": "2024-07-25T08:09:48.550Z"
            },
            ...
        ]
    }
}
```

### (d) Update authority

- #### Endpoint: `/api/v1/content/config/ft-authority/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "NBR 1"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "NBR 1 is updated successfully!",
  "data": {
    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "title": "NBR 1",
    "identifier": "nbr",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-25T08:09:48.550Z",
    "updatedAt": "2024-07-25T08:22:14.508Z"
  }
}
```

### (e) Delete authority

- #### Endpoint: `/api/v1/content/config/ft-authority/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "NBR 1 is deleted successfully!",
  "data": {
    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "title": "NBR 1",
    "identifier": "nbr",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-25T08:09:48.550Z",
    "updatedAt": "2024-07-25T08:25:10.425Z"
  }
}
```

### (f) Change status authority

- #### Endpoint: `/api/v1/content/config/ft-authority/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "NBR 1 status is changed successfully!",
  "data": {
    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "title": "NBR 1",
    "identifier": "nbr",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-25T08:09:48.550Z",
    "updatedAt": "2024-07-25T08:28:49.618Z"
  }
}
```

##

## 1.2 Forms And Template Category Configuration:

The reason for Category configuration is when creating a forms and template data so that the system can manage forms and template.

### API Reference

### (a) Create a category

- #### Endpoint: `/api/v1/content/config/ft-category/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "TAX Form",
  "identifier": "tax-form"
}
```

#### Response:

```json
{
  "success": true,
  "message": "TAX Form is created successfully!",
  "data": {
    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "TAX Form",
    "identifier": "tax-form",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-25T09:41:21.294Z",
    "updatedAt": "2024-07-25T09:41:21.294Z"
  }
}
```

### (b) Get all categories

- #### Endpoint: `/api/v1/content/config/ft-category`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Categories are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "57eae411-67ba-4df1-9775-79db92116c5c",
                "title": "TAX Form",
                "status": "ACTIVATED",
                "createdAt": "2024-07-25T09:41:21.294Z",
                "updatedAt": "2024-07-25T09:41:21.294Z"
            },
            ...
        ]
    }
}
```

### (c) Update category

- #### Endpoint: `/api/v1/content/config/ft-category/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "TAX Form 1"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "TAX Form 1 is updated successfully!",
  "data": {
    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "TAX Form 1",
    "identifier": "tax-form",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-25T09:41:21.294Z",
    "updatedAt": "2024-07-25T09:58:08.805Z"
  }
}
```

### (d) Delete category

- #### Endpoint: `/api/v1/content/config/ft-category/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "TAX Form 1 is deleted successfully!",
  "data": {
    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "TAX Form 1",
    "identifier": "tax-form",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-25T09:41:21.294Z",
    "updatedAt": "2024-07-25T10:00:00.065Z"
  }
}
```

### (e) Change status category

- #### Endpoint: `/api/v1/content/config/ft-category/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "TAX Form 1 status is changed successfully!",
  "data": {
    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "TAX Form 1",
    "identifier": "tax-form",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-25T09:41:21.294Z",
    "updatedAt": "2024-07-25T10:03:08.488Z"
  }
}
```

##

## 1.3 Resource Portal Category Configuration:

The reason for Category configuration is when creating a resource portal data so that the system can manage resource portal.

### API Reference

### (a) Create a category

- #### Endpoint: `/api/v1/content/config/rp-category/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Start A Business",
  "identifier": "start-a-business"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Start A Business is created successfully!",
  "data": {
    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "Start A Business",
    "identifier": "start-a-business",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-28T05:37:56.245Z",
    "updatedAt": "2024-07-28T05:37:56.245Z"
  }
}
```

### (b) Get all categories

- #### Endpoint: `/api/v1/content/config/rp-category`
- #### Method: `GET`

- #### Response:

```json
{
  "success": true,
  "message": "Categories are retrieve successfully!",
  "data": {
    "meta": {
      "total": 1,
      "page": 1,
      "limit": 10
    },
    "data": [
      {
        "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
        "title": "Start A Business",
        "status": "ACTIVATED",
        "createdAt": "2024-07-28T05:37:56.245Z",
        "updatedAt": "2024-07-28T05:37:56.245Z"
      }
    ]
  }
}
```

### (c) Get single category

- #### Endpoint: `/api/v1/content/config/rp-category/:id`
- #### Method: `GET`

- #### Response:

```json
{
  "success": true,
  "message": "Start a business is fetched successfully!",
  "data": {
    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "Start a business",
    "identifier": "start-a-business",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-28T05:37:56.245Z",
    "updatedAt": "2024-07-28T05:39:55.839Z"
  }
}
```


### (d) Update category

- #### Endpoint: `/api/v1/content/config/rp-category/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Start a business"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Start a business is updated successfully!",
  "data": {
    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "Start a business",
    "identifier": "start-a-business",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-28T05:37:56.245Z",
    "updatedAt": "2024-07-28T05:39:55.839Z"
  }
}
```

### (e) Delete category

- #### Endpoint: `/api/v1/content/config/rp-category/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Start a business is deleted successfully!",
  "data": {
    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "Start a business",
    "identifier": "start-a-business",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-28T05:37:56.245Z",
    "updatedAt": "2024-07-28T05:44:49.335Z"
  }
}
```

### (f) Change status category

- #### Endpoint: `/api/v1/content/config/rp-category/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Start a business status is changed successfully!",
  "data": {
    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "Start a business",
    "identifier": "start-a-business",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-28T05:37:56.245Z",
    "updatedAt": "2024-07-28T05:46:46.015Z"
  }
}
```

##

## 1.4 Common Category Configuration:

The reason for Category configuration is when creating a resource portal data so that the system can manage resource portal.

### API Reference

### (a) Create a category

- #### Endpoint: `/api/v1/content/config/common-category/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
    "type" : "gallery",
    "title" : "Orphan",
    "identifier" : "gallery-orphan"
}
```

#### Response:

```json
{
    "success": true,
    "message": "Orphan is created successfully!",
    "data": {
        "id": "6e81d7c8-3dff-492c-909a-0668b42da138",
        "type": "gallery",
        "title": "Orphan",
        "identifier": "gallery-orphan",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T06:48:21.706Z",
        "updatedAt": "2024-10-21T06:48:21.706Z"
    }
}
```

### (b) Get all private categories

- #### Endpoint: `/api/v1/content/config/common-category/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Categories are retrieve successfully!",
    "data": {
        "meta": {
            "total": 5,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "60408fc1-d415-4271-a123-5ac39b0567ec",
                "type": "about",
                "title": "Introduction",
                "identifier": "about-introduction",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T07:48:11.360Z",
                "updatedAt": "2024-10-20T07:48:11.360Z"
            },
            {
                "id": "b7a55f62-5b48-4a06-905a-897424241f0b",
                "type": "about",
                "title": "Principles and Norms",
                "identifier": "about-pan",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T07:52:55.965Z",
                "updatedAt": "2024-10-20T07:52:55.965Z"
            },
            ...
        ]
    }
}

```

### (c) Get all public categories

- #### Endpoint: `/api/v1/content/config/common-category/public`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Categories are retrieve successfully!",
    "data": {
        "meta": {
            "total": 5,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "60408fc1-d415-4271-a123-5ac39b0567ec",
                "type": "about",
                "title": "Introduction",
                "identifier": "about-introduction",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T07:48:11.360Z",
                "updatedAt": "2024-10-20T07:48:11.360Z"
            },
            {
                "id": "b7a55f62-5b48-4a06-905a-897424241f0b",
                "type": "about",
                "title": "Principles and Norms",
                "identifier": "about-pan",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T07:52:55.965Z",
                "updatedAt": "2024-10-20T07:52:55.965Z"
            },
            ...
        ]
    }
}
```

### (d) Update category

- #### Endpoint: `/api/v1/content/config/common-category/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
    "title" : "Orphan (test)"
}
```

- #### Response:

```json
{
    "success": true,
    "message": "Orphan (test) is updated successfully!",
    "data": {
        "id": "6e81d7c8-3dff-492c-909a-0668b42da138",
        "type": "gallery",
        "title": "Orphan (test)",
        "identifier": "gallery-orphan",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T06:48:21.706Z",
        "updatedAt": "2024-10-21T06:49:24.372Z"
    }
}
```

### (e) Delete category

- #### Endpoint: `/api/v1/content/config/common-category/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Orphan is deleted successfully!",
    "data": {
        "id": "6e81d7c8-3dff-492c-909a-0668b42da138",
        "type": "gallery",
        "title": "Orphan",
        "identifier": "gallery-orphan",
        "status": "ACTIVATED",
        "isDeleted": true,
        "createdAt": "2024-10-21T06:48:21.706Z",
        "updatedAt": "2024-10-21T06:59:12.326Z"
    }
}
```

### (f) Change status category

- #### Endpoint: `/api/v1/content/config/common-category/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Orphan (test) status is changed successfully!",
    "data": {
        "id": "6e81d7c8-3dff-492c-909a-0668b42da138",
        "type": "gallery",
        "title": "Orphan (test)",
        "identifier": "gallery-orphan",
        "status": "BLOCKED",
        "isDeleted": false,
        "createdAt": "2024-10-21T06:48:21.706Z",
        "updatedAt": "2024-10-21T06:49:49.693Z"
    }
}
```

##

## 2. Content management modules:

## 2.1 Menubar Config:

The reason for menubar configuration is when creating a page so that the system can manage page setting.

### API Reference

### (a) Create a menubar

- #### Endpoint: `/api/v1/content/menu/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Services",
  "identifier": "services"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Services is created successfully!",
  "data": {
    "id": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "title": "Services",
    "identifier": "services",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T04:27:29.111Z",
    "updatedAt": "2024-07-06T04:27:29.111Z"
  }
}
```

### (b) Get all menubar

- #### Endpoint: `/api/v1/content/menu/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Menubar are fetched successfully!",
    "data": [
        {
            "id": "35df6f55-a748-49c7-a1b3-6f964e13676f",
            "title": "Services",
            "identifier": "services",
            "is_slug": false,
            "slug": "",
            "status": "ACTIVATED",
            "isDeleted": false,
            "createdAt": "2024-07-06T04:27:29.111Z",
            "updatedAt": "2024-07-06T04:27:29.111Z"
        },
        ...
    ]
}
```

### (c) Update menubar

- #### Endpoint: `/api/v1/content/menu/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Servicing"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Servicing is updated successfully!",
  "data": {
    "id": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "title": "Servicing",
    "identifier": "services",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T04:27:29.111Z",
    "updatedAt": "2024-07-06T04:33:50.143Z"
  }
}
```

### (d) Delete menubar

- #### Endpoint: `/api/v1/content/menu/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Servicing is deleted successfully!",
  "data": {
    "id": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "title": "Servicing",
    "identifier": "services",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-06T04:27:29.111Z",
    "updatedAt": "2024-07-06T04:37:45.279Z"
  }
}
```

### (e) Change status menubar

- #### Endpoint: `/api/v1/content/menu/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Servicing status is changed successfully!",
  "data": {
    "id": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "title": "Servicing",
    "identifier": "services",
    "is_slug": false,
    "slug": "",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-06T04:27:29.111Z",
    "updatedAt": "2024-07-06T04:41:58.951Z"
  }
}
```

##

## 2.2 Submenu Config:

The reason for submenu configuration is when creating a page so that the system can manage page setting.

### API Reference

### (a) Create a submenu

- #### Endpoint: `/api/v1/content/submenu/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
  "title": "Individual",
  "identifier": "individual"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Individual is created successfully!",
  "data": {
    "id": "0a6f97de-149d-41f8-a23b-729bf691ebb3",
    "title": "Individual",
    "identifier": "individual",
    "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T05:30:18.362Z",
    "updatedAt": "2024-07-06T05:30:18.362Z"
  }
}
```

### (b) Get all submenu

- #### Endpoint: `/api/v1/content/submenu/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`menubarId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.                        |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_. _`Example: ?searchTerm=individual`_.                                                                       |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `menubarId`  | **(Optional) :** "menubarId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "menubarId" field. \*`Example: ?menubarId=35df6f55-a748-49c7-a1b3-6f964e13676f`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Submenu are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "0a6f97de-149d-41f8-a23b-729bf691ebb3",
                "title": "Individual",
                "identifier": "individual",
                "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
                "status": "ACTIVATED",
                "createdAt": "2024-07-06T05:30:18.362Z",
                "updatedAt": "2024-07-06T05:30:18.362Z"
            },
            ...
        ]
    }
}
```

### (c) Update submenu

- #### Endpoint: `/api/v1/content/submenu/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Company"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Company is updated successfully!",
  "data": {
    "id": "0a6f97de-149d-41f8-a23b-729bf691ebb3",
    "title": "Company",
    "identifier": "individual",
    "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T05:30:18.362Z",
    "updatedAt": "2024-07-06T05:39:00.743Z"
  }
}
```

### (d) Delete submenu

- #### Endpoint: `/api/v1/content/submenu/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Company is deleted successfully!",
  "data": {
    "id": "0a6f97de-149d-41f8-a23b-729bf691ebb3",
    "title": "Company",
    "identifier": "individual",
    "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "is_slug": false,
    "slug": "",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-06T05:30:18.362Z",
    "updatedAt": "2024-07-06T05:41:16.040Z"
  }
}
```

### (e) Change status submenu

- #### Endpoint: `/api/v1/content/submenu/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Company status is changed successfully!",
  "data": {
    "id": "0a6f97de-149d-41f8-a23b-729bf691ebb3",
    "title": "Company",
    "identifier": "individual",
    "menubarId": "35df6f55-a748-49c7-a1b3-6f964e13676f",
    "is_slug": false,
    "slug": "",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-06T05:30:18.362Z",
    "updatedAt": "2024-07-06T05:43:46.553Z"
  }
}
```

##

## 2.3 Webpage Config:

The reason for webpage configuration is when rendering the site so that the system can manage page setting.

### API Reference

### (a) Create a webpage

- #### Endpoint: `/api/v1/content/webpage/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |
| `data`    | `Form-Data` | **Required :** data |

- #### Sample Request Body:

```json
{
  "menubarId": "7e2de20a-0a6e-4580-b53e-9892b410a442",
  "page_type": "content",
  "title": "About",
  "identifier": "about-page",
  "slug": "/about",
  "meta_title": "Law Firm",
  "meta_description": "This is Law Firm",
  "meta_keywords": "Tax, Income Tax, Law firm",
  "og_author": "Kausar Hossain"
}
```

#### Response:

```json
{
  "success": true,
  "message": "About is created successfully!",
  "data": {
    "id": "958c96b2-cefb-4105-b5f2-a6ad274a2a56",
    "menubarId": "7e2de20a-0a6e-4580-b53e-9892b410a442",
    "page_type": "content",
    "submenuId": null,
    "title": "About",
    "identifier": "about-page",
    "is_slug": true,
    "slug": "/about",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720260544567.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720260544567.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T10:09:05.192Z",
    "updatedAt": "2024-07-06T10:09:05.192Z"
  }
}
```

### (b) Get all private webpage

- #### Endpoint: `/api/v1/content/webpage/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`menubarId`_, _`submenuId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.         |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_. _`Example: ?searchTerm=about`_.                                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `page_type`  | **(Optional) :** "page_type" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "page_type" field. \*`Example: ?page_type=content`\_.                              |
| `menubarId`  | **(Optional) :** "menubarId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "menubarId" field. \*`Example: ?menubarId=35df6f55-a748-49c7-a1b3-6f964e13676f`\_. |
| `submenuId`  | **(Optional) :** "submenuId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "submenuId" field. \*`Example: ?submenuId=35df6f55-a748-49c7-a1b3-6f964e13676f`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Webpage are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 3
        },
        "data": [
            {
                "id": "958c96b2-cefb-4105-b5f2-a6ad274a2a56",
                "menubar": {
                    "id": "7e2de20a-0a6e-4580-b53e-9892b410a442",
                    "title": "About",
                    "identifier": "about",
                    "is_slug": false,
                    "slug": "",
                    "status": "ACTIVATED",
                    "isDeleted": false,
                    "createdAt": "2024-07-06T10:03:46.055Z",
                    "updatedAt": "2024-07-06T10:03:46.055Z"
                },
                "submenu": null,
                "page_type": "content",
                "title": "About",
                "identifier": "about-page",
                "is_slug": true,
                "slug": "/about",
                "meta_title": "Law Firm",
                "meta_description": "This is Law Firm",
                "meta_keywords": "Tax, Income Tax, Law firm",
                "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720260544567.png",
                "og_author": "Kausar Hossain",
                "status": "ACTIVATED",
                "createdAt": "2024-07-06T10:09:05.192Z",
                "updatedAt": "2024-07-06T10:09:34.228Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public webpage

- #### Endpoint: `/api/v1/content/webpage/public`
- #### Method: `GET`


- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`menubarId`_, _`submenuId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.         |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_. _`Example: ?searchTerm=about`_.                                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `page_type`  | **(Optional) :** "page_type" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "page_type" field. \*`Example: ?page_type=content`\_.                              |
| `menubarId`  | **(Optional) :** "menubarId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "menubarId" field. \*`Example: ?menubarId=35df6f55-a748-49c7-a1b3-6f964e13676f`\_. |
| `submenuId`  | **(Optional) :** "submenuId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "submenuId" field. \*`Example: ?submenuId=35df6f55-a748-49c7-a1b3-6f964e13676f`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Webpage are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 3
        },
        "data": [
            {
                "id": "958c96b2-cefb-4105-b5f2-a6ad274a2a56",
                "menubar": {
                    "id": "7e2de20a-0a6e-4580-b53e-9892b410a442",
                    "title": "About",
                    "identifier": "about",
                    "is_slug": false,
                    "slug": "",
                    "status": "ACTIVATED",
                    "isDeleted": false,
                    "createdAt": "2024-07-06T10:03:46.055Z",
                    "updatedAt": "2024-07-06T10:03:46.055Z"
                },
                "submenu": null,
                "page_type": "content",
                "title": "About",
                "identifier": "about-page",
                "is_slug": true,
                "slug": "/about",
                "meta_title": "Law Firm",
                "meta_description": "This is Law Firm",
                "meta_keywords": "Tax, Income Tax, Law firm",
                "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720260544567.png",
                "og_author": "Kausar Hossain",
                "status": "ACTIVATED",
                "createdAt": "2024-07-06T10:09:05.192Z",
                "updatedAt": "2024-07-06T10:09:34.228Z"
            },
            ...
        ]
    }
}
```


### (d) Get single webpage

- #### Endpoint: `/api/v1/content/webpage/:slug`
- #### Method: `GET`

- #### Response:

```json
{
"success": true,
"message": "Webpage is fetched successfully!",
"data": {
"id": "c8ce396a-1acd-4476-bfbc-e7b446ce4c4d",
"page_type": "blog",
"menubarId": null,
"submenuId": null,
"title": "Blog",
"identifier": "blog",
"slug": "blog",
"meta_title": "Law Firm",
"meta_description": "This is Law Firm",
"meta_keywords": "Tax, Income Tax, Law firm",
"og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/og_images/KA-HIL_Logo-1730270624132.png",
"og_author": "Kausar Hossain",
"bucket_pathname": "darul-maqaam/content/og_images/KA-HIL_Logo-1730270624132.png",
"status": "ACTIVATED",
"isDeleted": false,
"isPublished": false,
"createdAt": "2024-10-30T06:43:46.006Z",
"updatedAt": "2024-11-02T06:00:27.236Z",
"menubar": null,
"submenu": null
}
}
```

### (e) Update webpage

- #### Endpoint: `/api/v1/content/webpage/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Home"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Home is updated successfully!",
  "data": {
    "id": "16bbe9ae-22f9-42e0-853b-a69ed0af4057",
    "page_type": "content",
    "menubarId": null,
    "submenuId": null,
    "title": "Home",
    "identifier": "home-page",
    "is_slug": true,
    "slug": "/",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720258382455.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720258382455.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T09:33:05.853Z",
    "updatedAt": "2024-07-06T09:34:52.353Z"
  }
}
```

### (f) Delete webpage

- #### Endpoint: `/api/v1/content/webpage/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Home is deleted successfully!",
  "data": {
    "id": "16bbe9ae-22f9-42e0-853b-a69ed0af4057",
    "page_type": "content",
    "menubarId": null,
    "submenuId": null,
    "title": "Home",
    "identifier": "home-page",
    "is_slug": true,
    "slug": "/",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720258382455.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720258382455.png",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-06T09:33:05.853Z",
    "updatedAt": "2024-07-06T09:36:00.000Z"
  }
}
```

### (g) Change status webpage

- #### Endpoint: `/api/v1/content/webpage/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Home status is changed successfully!",
  "data": {
    "id": "16bbe9ae-22f9-42e0-853b-a69ed0af4057",
    "page_type": "content",
    "menubarId": null,
    "submenuId": null,
    "title": "Home",
    "identifier": "home-page",
    "is_slug": true,
    "slug": "/",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720258382455.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720258382455.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-06T09:33:05.853Z",
    "updatedAt": "2024-07-06T09:35:16.223Z"
  }
}
```

### (h) Get public navbar

- #### Endpoint: `/api/v1/content/webpage/navbar/public`
- #### Method: `GET`
- #### Response:

```json
{
    "success": true,
    "message": "Navbar fetched successfully!",
    "data": [
        {
            "id": "d4b7e65e-7b1f-49c0-b889-771c02f3ddf8",
            "title": "Contact",
            "slug": "/contact"
        },
        {
            "id": "db98ec8f-3250-417b-adb9-2881c7a63e61",
            "title": "Home",
            "slug": "/"
        },
        {
            "id": "044e4d90-1e43-4397-a6a6-076bc8924682",
            "title": "Career",
            "slug": "/career"
        },
        {
            "id": "1f831063-c174-43db-942f-b4fb11ffbb8f",
            "webpage": [],
            "title": "Services",
            "has_children": true,
            "slug": "",
            "submenu": [
                {
                    "id": "0a089747-8ab6-4579-bd26-f6720463b50f",
                    "title": "Individual",
                    "has_children": false,
                    "slug": "",
                    "webpage": [
                        {
                            "id": "f19f4d7b-4e63-4792-b0dd-8b1b1f084dfd",
                            "title": "Income Tax Consultancy",
                            "slug": "/service/individual"
                        }
                    ]
                },
                {
                    "id": "d9c4c40e-d92f-4984-8cd7-816ef5e8339e",
                    "title": "Company",
                    "has_children": false,
                    "slug": "",
                    "webpage": []
                },
                ...
            ]
        },
        {
            "id": "2aeebb2f-80f7-442f-9f44-55be6e3ae379",
            "webpage": [
                {
                    "id": "88abb429-704d-4274-a860-255223170d5c",
                    "title": "Bangla Blog",
                    "slug": "/resource/bangla-blog"
                },
                {
                    "id": "2f394374-37e5-486f-9c6c-1fcf67169b6a",
                    "title": "English Blog",
                    "slug": "/resource/english-blog"
                },
                ...
            ],
            "title": "Resource",
            "has_children": false,
            "slug": "",
            "submenu": []
        },
        {
            "id": "86c0b3a9-8de3-4e2e-af91-b1c4c188540e",
            "webpage": [],
            "title": "Licensing",
            "has_children": true,
            "slug": "",
            "submenu": [
                {
                    "id": "51db2f0a-83a2-44e5-ae4f-a11dd9f3968b",
                    "title": "Individual",
                    "has_children": false,
                    "slug": "",
                    "webpage": []
                },
                {
                    "id": "e8b7896f-fbb4-400a-bd1f-821279973350",
                    "title": "Company",
                    "has_children": false,
                    "slug": "",
                    "webpage": [
                        {
                            "id": "adfded98-320c-4c93-8663-b730dd64b135",
                            "title": "Trade Mark",
                            "slug": "/licensing/company"
                        },
                        ...
                    ]
                },
                ...
            ]
        },
        {
            "id": "985a8100-b45a-4ca2-b5e5-2fd1ed5c1555",
            "webpage": [
                {
                    "id": "26416406-fb5b-499e-bba7-dd0d52fa1916",
                    "title": "About Us",
                    "slug": "/about"
                },
                ...
            ],
            "title": "About",
            "has_children": false,
            "slug": "",
            "submenu": []
        },
        ...
    ]
}
```

### (i) Update og image

- #### Endpoint: `/api/v1/content/webpage/change-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Home Og image updated successfully!",
  "data": {
    "id": "16bbe9ae-22f9-42e0-853b-a69ed0af4057",
    "page_type": "content",
    "menubarId": null,
    "submenuId": null,
    "title": "Home",
    "identifier": "home-page",
    "is_slug": true,
    "slug": "/",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720258382455.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720258382455.png",
    "isPublished": true,
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T09:33:05.853Z",
    "updatedAt": "2024-07-06T09:34:52.353Z"
  }
}
```

### (j) Update published webpage

- #### Endpoint: `/api/v1/content/webpage/published/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Home is updated successfully!",
  "data": {
    "id": "16bbe9ae-22f9-42e0-853b-a69ed0af4057",
    "page_type": "content",
    "menubarId": null,
    "submenuId": null,
    "title": "Home",
    "identifier": "home-page",
    "is_slug": true,
    "slug": "/",
    "meta_title": "Law Firm",
    "meta_description": "This is Law Firm",
    "meta_keywords": "Tax, Income Tax, Law firm",
    "og_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/og_images/KA-1720258382455.png",
    "og_author": "Kausar Hossain",
    "bucket_pathname": "kausar-and-associates/content/og_images/KA-1720258382455.png",
    "isPublished": true,
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-06T09:33:05.853Z",
    "updatedAt": "2024-07-06T09:34:52.353Z"
  }
}
```

##

## 2.4 Page Section Config:

The reason for Page Section configuration is when rendering the webpage so that the system can manage page section setting and users can getting information and content.

### API Reference

### (a) Create a page section

- #### Endpoint: `/api/v1/content/page-section/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**

- #### Sample Request Body:


```json
{
  "webpageId": "01bb3111-ad87-4b9e-9ae3-c02fea18ef74",
  "section_name": "Second Section",
  "section_title": "Section Title",
  "section_summary": "Section Summary",
  "section_slug": "irc-second-section",
  "section_titles": ["Title number one", "Title number two"],
  "section_descriptions": [
    "Section description number one",
    "Section description number two"
  ],
  "section_contents": "<p>This is section contents</p>"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Second Section is created successfully!",
  "data": {
    "id": "6a96ce91-959c-48b9-93e6-6f1c860d646b",
    "webpageId": "01bb3111-ad87-4b9e-9ae3-c02fea18ef74",
    "section_name": "Second Section",
    "section_title": "Second Section",
    "section_summary": "Second Section",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720419926512.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720419926512.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720419926508.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720419926508.mp4"
      }
    ],
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-08T06:25:33.548Z",
    "updatedAt": "2024-07-08T06:25:33.548Z"
  }
}
```

### (b) Get all private page section

- #### Endpoint: `/api/v1/content/page-section/private-page-sections`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`section_name`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=section_name`_.          |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`section_name`_. _`Example: ?searchTerm=second section`_.                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `webpageId`  | **(Optional) :** "webpageId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "webpageId" field. \*`Example: ?webpageId=01bb3111-ad87-4b9e-9ae3-c02fea18ef74`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Page Sections are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 3
        },
        "data": [
            {
                "id": "6a96ce91-959c-48b9-93e6-6f1c860d646b",
                "webpage": {
                    "id": "01bb3111-ad87-4b9e-9ae3-c02fea18ef74",
                    "title": "IRC",
                    "status": "ACTIVATED"
                },
                "section_name": "Second Section",
                "section_slug": "irc-second-secton",
                "status": "ACTIVATED",
                "createdAt": "2024-07-08T06:25:33.548Z",
                "updatedAt": "2024-07-08T06:25:33.548Z"
            },
            ...
        ]
    }
}
```

### (c) Get single page section

- #### Endpoint: `/api/v1/content/page-section/:id`
- #### Method: `GET`


- #### Response:

```json
{
    "success": true,
    "message": "Page Section is fetched successfully!",
    "data": {
                "id": "6a96ce91-959c-48b9-93e6-6f1c860d646b",
                "webpage": {
                    "id": "01bb3111-ad87-4b9e-9ae3-c02fea18ef74",
                    "title": "IRC",
                    "status": "ACTIVATED"
                },
                "section_name": "Second Section",
                "section_slug": "irc-second-secton",
                "status": "ACTIVATED",
                "createdAt": "2024-07-08T06:25:33.548Z",
                "updatedAt": "2024-07-08T06:25:33.548Z"
            },
}
```


### (d) Update page section

- #### Endpoint: `/api/v1/content/page-section/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `data`    | `Form-Data` | **Required :** data  |


- #### Sample Request Body:

```json
{
  "section_name": "Home",
  "previous_section_images_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_section_videos_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Section is updated successfully!",
  "data": {
    "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
    "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1",
    "section_name": "Home",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
      }
    ],
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-08T09:58:40.351Z",
    "updatedAt": "2024-07-08T10:30:53.615Z"
  }
}
```

### (e) Delete page section

- #### Endpoint: `/api/v1/content/page-section/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Home is deleted successfully!",
  "data": {
    "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
    "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1",
    "section_name": "Home",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
      }
    ],
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-08T09:58:40.351Z",
    "updatedAt": "2024-07-08T11:02:29.317Z"
  }
}
```

### (f) Change status of page section

- #### Endpoint: `/api/v1/content/page-section/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Home status is changed successfully!",
  "data": {
    "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
    "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1",
    "section_name": "Home",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
      }
    ],
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-08T09:58:40.351Z",
    "updatedAt": "2024-07-08T11:05:58.692Z"
  }
}
```

### (g) Get public page sections with page_slug

- #### Endpoint: `/api/v1/content/page-section/public-page-sections/:page_slug`
- #### Method: `GET`
- #### Response:

```json
{
    "success": true,
    "message": "Page Sections fetched successfully!",
    "data": [
        {
            "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
            "section_name": "Home",
            "section_titles": [
                "Title number one",
                "Title number two"
            ],
            "section_descriptions": [
                "Section desctiption numbe one",
                "Section description number two"
            ],
             "section_contents": "<p>This is section contents</p>",
            "section_slug": "irc-second-secton",
            "section_images": [
                {
                    "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
                    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
                }
            ],
            "section_videos": [
                {
                    "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
                    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
                }
            ],
            "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1"
        },
        ...
    ]
}
```

### (h) add file into page section

- #### Endpoint: `/api/v1/content/page-section/add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |



- #### Response:

```json
{
  "success": true,
  "message": "Section is updated successfully!",
  "data": {
    "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
    "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1",
    "section_name": "Home",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
      }
    ],
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-08T09:58:40.351Z",
    "updatedAt": "2024-07-08T10:30:53.615Z"
  }
}
```


### (i) remove file from page section

- #### Endpoint: `/api/v1/content/page-section/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update section_image and section_videos field with providing Files by append in Form-Data then previous_section_image_key field for image type file and previous_section_video_key field for video type file is required.**
3. **Main reason of previous_section_image_key and previous_section_video field is to delete uploaded file into AWS S3 bucket.**

- #### Sample Request Body:

```json
{
  "previous_section_image_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_section_video_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
    "id": "5169ab4b-be38-4947-aa9f-1f35549c8c7f",
    "webpageId": "8bdc8952-784c-4e5f-a3cc-456c6af404b1",
    "section_name": "Home",
    "section_slug": "irc-second-secton",
    "section_titles": ["Title number one", "Title number two"],
    "section_descriptions": [
      "Section desctiption numbe one",
      "Section description number two"
    ],
    "section_contents": "<p>This is section contents</p>",
    "section_images": [
      {
        "key": "kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/images/KA-income_tax_consultancy-1720434647829.png"
      }
    ],
    "section_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720434647827.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720434647827.mp4"
      }
    ],
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-08T09:58:40.351Z",
    "updatedAt": "2024-07-08T10:30:53.615Z"
  }
}
```

##

## 2.5 Multiple Page Section Config:

The reason for Multiple Page Section configuration is when rendering the webpage so that the system can manage multiple page section setting and users can getting information and content.

### API Reference

### (a) Create a item

- #### Endpoint: `/api/v1/content/multiple-page-section/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `cover_image`   | `Form-Data` | **Optional :** cover_image |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**

- #### Sample Request Body:

```json
{
    "type" : "blog",
    "categoryId" : "60408fc1-d415-4271-a123-5ac39b0567ec",
    "title" : "Darul Maqaam Foundation",
    "summary" : "Darul Maqaam Summary",
    "sub_title" : ["The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."],
    "descriptions" : [""],
    "contents" : ""
}
```

#### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is created successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
         "summary" : "Darul Maqaam Summary",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (b) Get all private items

- #### Endpoint: `/api/v1/content/multiple-page-section/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`section_name`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=section_name`_.          |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`section_name`_. _`Example: ?searchTerm=second section`_.                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. \*`Example: ?categoryId=60408fc1-d415-4271-a123-5ac39b0567ec`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Section items are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    },
            ...
        ]
    }
}
```

### (c) Get all public items

- #### Endpoint: `/api/v1/content/multiple-page-section/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`section_name`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=section_name`_.          |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`section_name`_. _`Example: ?searchTerm=second section`_.                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. \*`Example: ?categoryId=60408fc1-d415-4271-a123-5ac39b0567ec`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Section items are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    },
            ...
        ]
    }
}
```

### (d) Update item

- #### Endpoint: `/api/v1/content/multiple-page-section/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


- #### Sample Request Body:

```json
{
    "title" : "Darul Maqaam Foundation",
    "sub_title" : ["The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."],
    "descriptions" : ["The Holy Quran and the Sunnah of the Messenger of Allah (peace be upon him) are the main ideals of the As-Sunnah Foundation."],
    "contents" : ""
}
```

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is updated successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (e) Delete item

- #### Endpoint: `/api/v1/content/multiple-page-section/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is deleted successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (f) Change status of item

- #### Endpoint: `/api/v1/content/multiple-page-section/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation status is changed successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (g) Get single item

- #### Endpoint: `/api/v1/content/multiple-page-section/0e3c5a40-6466-45c2-8094-cff715b0f666`
- #### Method: `GET`
- #### Response:

```json
{
    "success": true,
    "message": "Section item is fetched successfully!",
    "data": {
         "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z",
        "common_category": {
            "id": "60408fc1-d415-4271-a123-5ac39b0567ec",
            "type": "about",
            "title": "Introduction",
            "identifier": "about-introduction",
            "status": "ACTIVATED",
            "isDeleted": false,
            "createdAt": "2024-10-20T07:48:11.360Z",
            "updatedAt": "2024-10-20T07:48:11.360Z"
        }
    },
}
```

### (h) add file into multiple page section

- #### Endpoint: `/api/v1/content/multiple-page-section/add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |


- #### Response:

```json
{
  "success": true,
  "message": "Item is updated successfully!",
  "data":  {
     "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
      "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
  }
}
```


### (i) remove file from page section

- #### Endpoint: `/api/v1/content/multiple-page-section/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update section_image and section_videos field with providing Files by append in Form-Data then previous_image_key field for image type file and previous_video_key field for video type file is required.**
3. **Main reason of previous_image_key and previous_section_video field is to delete uploaded file into AWS S3 bucket.**


- #### Sample Request Body:

```json
{
  "section_name": "Home",
  "previous_image_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_video_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
         "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```




### (j) Change published status of item

- #### Endpoint: `/api/v1/content/multiple-page-section/published/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation published status is changed successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (k) Change Cover image

- #### Endpoint: `/api/v1/content/multiple-page-section/change-cover-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Cover image updated successfully!",
  "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "price": 50000,
        "discount_rate": 5,
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

##

## 2.6 Article Config:

The reason for Article configuration is when rendering the webpage so that the system can manage article setting and users can getting information and content.

### API Reference

### (a) Create a item

- #### Endpoint: `/api/v1/content/article/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `cover_image`   | `Form-Data` | **Optional :** cover_image |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**

- #### Sample Request Body:

```json
{
    "type" : "blog",
    "categoryId" : "60408fc1-d415-4271-a123-5ac39b0567ec",
    "title" : "Darul Maqaam Foundation",
    "summary" : "Darul Maqaam Summary",
    "author" : "Mr. Karim",
    "sub_title" : ["The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."],
    "descriptions" : [""],
    "contents" : ""
}
```

#### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is created successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
          "summary" : "Darul Maqaam Summary",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (b) Get all private items

- #### Endpoint: `/api/v1/content/article/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=section_name`_.          |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`author`_ . _`Example: ?searchTerm=second section`_.                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. \*`Example: ?categoryId=60408fc1-d415-4271-a123-5ac39b0567ec`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Articles are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
          "summary" : "Darul Maqaam Summary",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
            ...
        ]
    }
}
```

### (c) Get all public items

- #### Endpoint: `/api/v1/content/article/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=section_name`_.          |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`author`_ . _`Example: ?searchTerm=second section`_.                                                            |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. \*`Example: ?categoryId=60408fc1-d415-4271-a123-5ac39b0567ec`\_. |
| `isPublished`  | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPubished" field. \*`Example: ?isPublished=true`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Articles are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
          "summary" : "Darul Maqaam Summary",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
            ...
        ]
    }
}
```

### (d) Update item

- #### Endpoint: `/api/v1/content/article/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


- #### Sample Request Body:

```json
{
    "title" : "Darul Maqaam Foundation",
    "sub_title" : ["The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."],
    "descriptions" : ["The Holy Quran and the Sunnah of the Messenger of Allah (peace be upon him) are the main ideals of the As-Sunnah Foundation."],
    "contents" : ""
}
```

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is updated successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (e) Delete item

- #### Endpoint: `/api/v1/content/article/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
    "success": true,
    "message": "Darul Maqaam Foundation is deleted successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (f) Change status of item

- #### Endpoint: `/api/v1/content/article/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Article status change successfully!",
  "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (g) Get single item

- #### Endpoint: `/api/v1/content/article/0e3c5a40-6466-45c2-8094-cff715b0f666`
- #### Method: `GET`
- #### Response:

```json
{
    "success": true,
    "message": "Section item is fetched successfully!",
    "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    },
}
```

### (h) add file into multiple page section

- #### Endpoint: `/api/v1/content/article/add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |


- #### Response:

```json
{
  "success": true,
  "message": "Item is updated successfully!",
  "data":  {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```


### (i) remove file from page section

- #### Endpoint: `/api/v1/content/article/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update section_image and section_videos field with providing Files by append in Form-Data then previous_image_key field for image type file and previous_video_key field for video type file is required.**
3. **Main reason of previous_image_key and previous_section_video field is to delete uploaded file into AWS S3 bucket.**


- #### Sample Request Body:

```json
{
  "section_name": "Home",
  "previous_image_key": [
    "kausar-and-associates/content/article/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_video_key": [
    "kausar-and-associates/content/article/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (j) Change published status of item

- #### Endpoint: `/api/v1/content/article/published/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Article published status change successfully!",
  "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

### (k) Change Cover image

- #### Endpoint: `/api/v1/content/article/change-cover-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Cover image change successfully!",
  "data": {
        "id": "0e3c5a40-6466-45c2-8094-cff715b0f666",
        "type": "blog",
        "categoryId": "60408fc1-d415-4271-a123-5ac39b0567ec",
        "title": "Darul Maqaam Foundation",
        "author": "Mr. Karim",
        "published_date": "2024-10-21T05:16:17.848Z",
        "yt_video_url": "https://youtube.com/abcd",
        "sub_title": [
            "The As-Sunnah Foundation is a non-political, non-profitable government-registered organization dedicated to education, da'wah and full human welfare. It was established in 2017 by Shaikh Ahmadullah. He is the chairman of the organization and manages it directly. As-Sunnah Foundation was registered in 2019 from Joint Stock, Whose registration number is S-13111/2019. Since then, it has been working rigorously to serve the humanity, reform the society, developing the utmost morality, arrange various activities to build up a neat and clean mentality and ultimately to build up an ideal society following in the footsteps of the Prophet Muhammad, the teacher of humanity, the messenger of human liberation and peace and the ideal of human welfare. One of the goals of As-Sunnah Foundation is to build life and society based on the Quran and Sunnah and to propagate and spread authentic knowledge. It is our policy to adopt a moderate approach based on the Qur'an and Sunnah following the path of the righteous predecessors."
        ],
        "descriptions": [
            ""
        ],
        "cover_image": 
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ,
        "images": [
            {
                "key": "cms/content/multiple_page_section/images/KA-blog_image-1729487771552.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/content/multiple_page_section/images/KA-blog_image-1729487771552.png"
            }
        ],
        "videos": [],
        "contents": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-21T05:16:17.848Z",
        "updatedAt": "2024-10-21T05:16:17.848Z"
    }
}
```

##

## 2.7 Blog Category Config:

The reason for blog category configuration is when creating a blog so that the system can manage blogs.

### API Reference

### (a) Create a category

- #### Endpoint: `/api/v1/content/blog-category/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
  "title": "Celebration",
  "identifier": "bangla-blog-celebration"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Celebration is created successfully!",
  "data": {
    "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "title": "Celebration",
    "identifier": "bangla-blog-celebration",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-09T10:09:49.695Z",
    "updatedAt": "2024-07-09T10:09:49.695Z"
  }
}
```

### (b) Get all categories

- #### Endpoint: `/api/v1/content/blog-category/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                             |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`webpageId`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.                        |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_. _`Example: ?searchTerm=budget`_.                                                                           |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                       |
| `webpageId`  | **(Optional) :** "webpageId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "webpageId" field. \*`Example: ?webpageId=a2247b20-bc15-4fb3-a16b-b4374587e20d`\_. |

- #### Response:

```json
{
    "success": true,
    "message": "Categories are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "74ba0c53-1149-42d3-a2ec-aff75c28aaad",
                "webpage": {
                    "id": "5b7d53f9-ee67-47ba-8257-1e7a30d1a824",
                    "title": "Company News",
                    "status": "ACTIVATED"
                },
                "webpageId": "5b7d53f9-ee67-47ba-8257-1e7a30d1a824",
                "title": "Budget",
                "status": "ACTIVATED",
                "createdAt": "2024-07-09T09:57:53.075Z",
                "updatedAt": "2024-07-09T09:57:53.075Z"
            },
            ...
        ]
    }
}
```

### (c) Get single category

- #### Endpoint: `/api/v1/content/blog-category/:id`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Category is fetched successfully!",
    "data": {
                "id": "74ba0c53-1149-42d3-a2ec-aff75c28aaad",
                "webpage": {
                    "id": "5b7d53f9-ee67-47ba-8257-1e7a30d1a824",
                    "title": "Company News",
                    "status": "ACTIVATED"
                },
                "webpageId": "5b7d53f9-ee67-47ba-8257-1e7a30d1a824",
                "title": "Budget",
                "status": "ACTIVATED",
                "createdAt": "2024-07-09T09:57:53.075Z",
                "updatedAt": "2024-07-09T09:57:53.075Z"
            },
}
```

### (d) Update category

- #### Endpoint: `/api/v1/content/blog-category/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Celebrating"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Celebrating is updated successfully!",
  "data": {
    "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "title": "Celebrating",
    "identifier": "bangla-blog-celebration",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-09T10:09:49.695Z",
    "updatedAt": "2024-07-09T10:21:43.627Z"
  }
}
```

### (e) Delete category

- #### Endpoint: `/api/v1/content/blog-category/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Celebrating is deleted successfully!",
  "data": {
    "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "title": "Celebrating",
    "identifier": "bangla-blog-celebration",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-09T10:09:49.695Z",
    "updatedAt": "2024-07-09T10:24:01.769Z"
  }
}
```

### (f) Change status category

- #### Endpoint: `/api/v1/content/blog-category/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Celebrating status is changed successfully!",
  "data": {
    "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "title": "Celebrating",
    "identifier": "bangla-blog-celebration",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-09T10:09:49.695Z",
    "updatedAt": "2024-07-09T10:26:55.860Z"
  }
}
```

##

## 2.8 Blog Config:

The reason for blog configuration is when rendering the blog page so that the system can manage blog setting and users can getting content.

### API Reference

### (a) Create a blog

- #### Endpoint: `/api/v1/content/blog/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**

- #### Sample Request Body:

```json
{
  "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
  "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
  "blog_title": "This is blog title number one",
  "blog_description": [
    "This is paragraph number one",
    "This is paragraph number two"
  ],
  "author": "Sayed",
  "content": "<p> This is content record</p>"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Blog is created successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_title": "This is blog title number one",
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "published_date": "2024-07-10T12:13:42.041Z",
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "author": "Sayed",
    "content": "<p> This is content record</p>",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  }
}
```

### (b) Get all blog

- #### Endpoint: `/api/v1/content/blog/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                                                                    |
| :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                                              |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                                                           |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`blog_title`_, _`webpageId`_, _`categoryId`_, _`published_date`_, _`author`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=published_date`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                                                      |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`blog_title`_, _`author`_. _`Example: ?searchTerm=number one`_.                                                                                             |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                                                              |
| `webpageId`  | **(Optional) :** "webpageId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "webpageId" field. \*`Example: ?webpageId=a2247b20-bc15-4fb3-a16b-b4374587e20d`\_.                                        |
| `categoryId` | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. \*`Example: ?categoryId=b294a8ac-f71e-4ac2-9751-c5a1543af9f0`\_.                                     |

- #### Response:

```json
{
  "success": true,
  "message": "Blogs are fetched successfully!",
  "data": {
    "meta": {
      "page": 1,
      "limit": 10,
      "total": 1
    },
    "data": [
      {
        "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
        "webpage": {
          "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Bangla Blog",
          "status": "ACTIVATED"
        },
        "blog_title": "This is blog title number one",
        "blog_category": {
          "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
          "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Celebrating",
          "identifier": "bangla-blog-celebration",
          "status": "ACTIVATED",
          "isDeleted": false,
          "createdAt": "2024-07-09T10:09:49.695Z",
          "updatedAt": "2024-07-09T10:27:26.351Z"
        },
        "blog_description": [
          "This is paragraph number one",
          "This is paragraph number two"
        ],
        "author": "Sayed",
        "blog_images": [
          {
            "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
          }
        ],
        "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
        "blog_videos": [
          {
            "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
          }
        ],
        "og_image": {
          "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
          "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
        },
        "published_date": "2024-07-10T12:13:42.041Z",
        "content": "<p> This is content record</p>",
        "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
        "status": "ACTIVATED",
        "createdAt": "2024-07-10T12:13:42.041Z",
        "updatedAt": "2024-07-10T12:13:42.041Z"
      },
      ...
    ]
  }
}
```

### (c) Get single blog

- #### Endpoint: `/api/v1/content/blog/:id`
- #### Method: `GET`

- #### Response:

```json
{
  "success": true,
  "message": "This is blog title number one is fetched successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpage": {
      "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Bangla Blog",
      "status": "ACTIVATED"
    },
    "blog_title": "This is blog title number one",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Celebrating",
      "identifier": "bangla-blog-celebration",
      "status": "ACTIVATED",
      "isDeleted": false,
      "createdAt": "2024-07-09T10:09:49.695Z",
      "updatedAt": "2024-07-09T10:27:26.351Z"
    },
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "author": "Sayed",
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "published_date": "2024-07-10T12:13:42.041Z",
    "content": "<p> This is content record</p>",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "status": "ACTIVATED",
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  }
}
```

### (d) Update blog

- #### Endpoint: `/api/v1/content/blog/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update blog_images and section_videos field with providing Files by append in Form-Data then previous_blog_images_key field for image type file and previous_blog_videos_key field for video type file is required.**
3. **Main reason of previous_blog_images_key and previous_section_videos field is to delete uploaded file into AWS S3 bucket.**

- #### Sample Request Body:

```json
{
  "blog_title": "This is blog title number 1",
  "previous_blog_images_key": [
    "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_blog_videos_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "This is blog title number 1 is updated successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_title": "This is blog title number 1",
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png"
      }
    ],
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/blog/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720676518381.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720676518381.mp4"
      }
    ],
    "published_date": "2024-07-10T12:13:42.041Z",
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png"
    },
    "author": "Sayed",
    "content": "<p> This is content record</p>",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-11T05:42:03.735Z"
  }
}
```

### (e) Delete blog

- #### Endpoint: `/api/v1/content/blog/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "This is blog title number 1 is deleted successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_title": "This is blog title number 1",
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png"
      }
    ],
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/blog/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720676518381.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720676518381.mp4"
      }
    ],
    "published_date": "2024-07-10T12:13:42.041Z",
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720676518384.png"
    },
    "author": "Sayed",
    "content": "<p> This is content record</p>",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-11T05:56:04.208Z"
  }
}
```

### (f) Change status of blog

- #### Endpoint: `/api/v1/content/blog/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "This is blog title number 1 status is changed successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "blog_title": "This is blog title number 1",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "title": "Celebrating",
      "status": "ACTIVATED",
      "isDeleted": false
    },
    "status": "BLOCKED",
    "isDeleted": false
  }
}
```

### (f) Change published status of blog

- #### Endpoint: `/api/v1/content/blog/published/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "This is blog title number 1 published status is changed successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "blog_title": "This is blog title number 1",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "title": "Celebrating",
      "status": "ACTIVATED",
      "isDeleted": false
    },
    "isPublished": true,
    "status": "BLOCKED",
    "isDeleted": false
  }
}
```

### (h) add file into blog

- #### Endpoint: `/api/v1/content/blog/add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |



- #### Response:

```json
{
  "success": true,
  "message": "Section is updated successfully!",
  "data": {
        "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
        "webpage": {
          "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Bangla Blog",
          "status": "ACTIVATED"
        },
        "blog_title": "This is blog title number one",
        "blog_category": {
          "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
          "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Celebrating",
          "identifier": "bangla-blog-celebration",
          "status": "ACTIVATED",
          "isDeleted": false,
          "createdAt": "2024-07-09T10:09:49.695Z",
          "updatedAt": "2024-07-09T10:27:26.351Z"
        },
        "blog_description": [
          "This is paragraph number one",
          "This is paragraph number two"
        ],
        "author": "Sayed",
        "blog_images": [
          {
            "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
          }
        ],
        "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
        "blog_videos": [
          {
            "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
          }
        ],
        "og_image": {
          "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
          "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
        },
        "published_date": "2024-07-10T12:13:42.041Z",
        "content": "<p> This is content record</p>",
        "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
        "status": "ACTIVATED",
        "createdAt": "2024-07-10T12:13:42.041Z",
        "updatedAt": "2024-07-10T12:13:42.041Z"
      },
}
```


### (i) remove file from page section

- #### Endpoint: `/api/v1/content/blog/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update section_image and section_videos field with providing Files by append in Form-Data then previous_section_image_key field for image type file and previous_section_video_key field for video type file is required.**
3. **Main reason of previous_section_image_key and previous_section_video field is to delete uploaded file into AWS S3 bucket.**

- #### Sample Request Body:

```json
{
  "previous_blog_image_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_blog_video_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
        "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
        "webpage": {
          "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Bangla Blog",
          "status": "ACTIVATED"
        },
        "blog_title": "This is blog title number one",
        "blog_category": {
          "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
          "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
          "title": "Celebrating",
          "identifier": "bangla-blog-celebration",
          "status": "ACTIVATED",
          "isDeleted": false,
          "createdAt": "2024-07-09T10:09:49.695Z",
          "updatedAt": "2024-07-09T10:27:26.351Z"
        },
        "blog_description": [
          "This is paragraph number one",
          "This is paragraph number two"
        ],
        "author": "Sayed",
        "blog_images": [
          {
            "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
          }
        ],
        "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
        "blog_videos": [
          {
            "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
          }
        ],
        "og_image": {
          "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
          "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
        },
        "published_date": "2024-07-10T12:13:42.041Z",
        "content": "<p> This is content record</p>",
        "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
        "status": "ACTIVATED",
        "createdAt": "2024-07-10T12:13:42.041Z",
        "updatedAt": "2024-07-10T12:13:42.041Z"
      },
}
```

##

## 2.9 Hero Section Config:

The reason for Hero Section configuration is when rendering the hero slide section so that the system can manage hero slides setting and users can getting hero section content.

### API Reference

### (a) Create a slide

- #### Endpoint: `/api/v1/content/hero-section/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**

- #### Sample Request Body:

```json
{
  "identifier": "hero-slide-number-one",
  "content": "<div><p> This is hero slide content </p></div>"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Hero slide is created successfully!",
  "data": {
    "id": "0da099c5-3a49-4278-b58d-4ca85b5ba18b",
    "images": [
      {
        "key": "kausar-and-associates/content/hero/images/KA-law_firm-1720856208443.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/images/KA-law_firm-1720856208443.png"
      }
    ],
    "videos": [
      {
        "key": "kausar-and-associates/content/hero/videos/KA-Animals Stock Video Footage for Free Download-1720856208436.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720856208436.mp4"
      }
    ],
    "content": "<div><p> This is hero slide content </p></div>",
    "identifier": "hero-slide-number-one",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-13T07:36:54.012Z",
    "updatedAt": "2024-07-13T07:36:54.012Z"
  }
}
```

### (b) Get all slide

- #### Endpoint: `/api/v1/content/hero-section/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                             |
| :----------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                       |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`identifier`_, _`content`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                               |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`identifier`_, _`content`_. _`Example: ?searchTerm=number one`_.                                     |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                       |

- #### Response:

```json
{
  "success": true,
  "message": "Slide is fetched successfully!",
  "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpage": {
      "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Bangla Blog",
      "status": "ACTIVATED"
    },
    "blog_title": "This is blog title number one",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Celebrating",
      "identifier": "bangla-blog-celebration",
      "status": "ACTIVATED",
      "isDeleted": false,
      "createdAt": "2024-07-09T10:09:49.695Z",
      "updatedAt": "2024-07-09T10:27:26.351Z"
    },
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "author": "Sayed",
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "published_date": "2024-07-10T12:13:42.041Z",
    "content": "<p> This is content record</p>",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "status": "ACTIVATED",
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  },
  ...
        ]
    }
}
```

### (b) Get single slide

- #### Endpoint: `/api/v1/content/hero-section/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Slide is fetched successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpage": {
      "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Bangla Blog",
      "status": "ACTIVATED"
    },
    "blog_title": "This is blog title number one",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Celebrating",
      "identifier": "bangla-blog-celebration",
      "status": "ACTIVATED",
      "isDeleted": false,
      "createdAt": "2024-07-09T10:09:49.695Z",
      "updatedAt": "2024-07-09T10:27:26.351Z"
    },
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "author": "Sayed",
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "published_date": "2024-07-10T12:13:42.041Z",
    "content": "<p> This is content record</p>",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "status": "ACTIVATED",
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  },
  ...
}
```


### (c) Update slide

- #### Endpoint: `/api/v1/content/hero-section/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update images and videos field with providing Files by append in Form-Data then previous_images_key field for image type file and previous_videos_key field for video type file is required.**
3. **Main reason of previous_images_key and previous_videos_key field is to delete uploaded file into AWS S3 bucket.**

- #### Sample Request Body:

```json
{
  "content": "<div><p> This is hero slide content number one</p></div>",
  "previous_images_key": [
    "kausar-and-associates/content/hero/images/KA-law_firm-1720856208443.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_videos_key": [
    "kausar-and-associates/content/hero/videos/KA-Animals Stock Video Footage for Free Download-1720856208436.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Slide is updated successfully!",
  "data": {
    "id": "0da099c5-3a49-4278-b58d-4ca85b5ba18b",
    "images": [
      {
        "key": "kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png"
      }
    ],
    "videos": [
      {
        "key": "kausar-and-associates/content/hero/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720857568160.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720857568160.mp4"
      }
    ],
    "content": "<div><p> This is hero slide content number one</p></div>",
    "identifier": "hero-slide-number-one",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-13T07:36:54.012Z",
    "updatedAt": "2024-07-13T07:59:34.031Z"
  }
}
```

### (d) Delete slide

- #### Endpoint: `/api/v1/content/hero-section/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Slide is deleted successfully!",
  "data": {
    "id": "0da099c5-3a49-4278-b58d-4ca85b5ba18b",
    "images": [
      {
        "key": "kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png"
      }
    ],
    "videos": [
      {
        "key": "kausar-and-associates/content/hero/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720857568160.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720857568160.mp4"
      }
    ],
    "content": "<div><p> This is hero slide content number one</p></div>",
    "identifier": "hero-slide-number-one",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-13T07:36:54.012Z",
    "updatedAt": "2024-07-13T08:01:18.460Z"
  }
}
```

### (e) Change status of slide

- #### Endpoint: `/api/v1/content/hero-section/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Slide status is changed successfully!",
  "data": {
    "id": "0da099c5-3a49-4278-b58d-4ca85b5ba18b",
    "images": [
      {
        "key": "kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/images/KA-income_tax_consultancy-1720857568165.png"
      }
    ],
    "videos": [
      {
        "key": "kausar-and-associates/content/hero/videos/KA-Closeup Portrait Wild African Zebra Standing Stock Footage Video (100 Royalty-free) 3501428529  Shutterstock-1720857568160.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/hero/videos/KA-Closeup%20Portrait%20Wild%20African%20Zebra%20Standing%20Stock%20Footage%20Video%20%28100%20Royalty-free%29%203501428529%20%20Shutterstock-1720857568160.mp4"
      }
    ],
    "content": "<div><p> This is hero slide content number one</p></div>",
    "identifier": "hero-slide-number-one",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-13T07:36:54.012Z",
    "updatedAt": "2024-07-13T08:03:10.550Z"
  }
}
```

### (g) add file into slide

- #### Endpoint: `/api/v1/content/hero-section//add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |


- #### Response:

```json
{
  "success": true,
  "message": "Slide is updated successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpage": {
      "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Bangla Blog",
      "status": "ACTIVATED"
    },
    "blog_title": "This is blog title number one",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Celebrating",
      "identifier": "bangla-blog-celebration",
      "status": "ACTIVATED",
      "isDeleted": false,
      "createdAt": "2024-07-09T10:09:49.695Z",
      "updatedAt": "2024-07-09T10:27:26.351Z"
    },
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "author": "Sayed",
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "published_date": "2024-07-10T12:13:42.041Z",
    "content": "<p> This is content record</p>",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "status": "ACTIVATED",
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  },
}
```


### (h) remove file from slide

- #### Endpoint: `/api/v1/content/hero-section/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and video and can request to upload by append files in Form-Data**
2. **When You update section_image and section_videos field with providing Files by append in Form-Data then previous_image_key field for image type file and previous_video_key field for video type file is required.**
3. **Main reason of previous_image_key and previous_section_video field is to delete uploaded file into AWS S3 bucket.**


- #### Sample Request Body:

```json
{
  "previous_slide_image_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_slide_video_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
    "id": "f82fcfde-7af8-45a0-abe1-7bbe7d77b019",
    "webpage": {
      "id": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Bangla Blog",
      "status": "ACTIVATED"
    },
    "blog_title": "This is blog title number one",
    "blog_category": {
      "id": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
      "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
      "title": "Celebrating",
      "identifier": "bangla-blog-celebration",
      "status": "ACTIVATED",
      "isDeleted": false,
      "createdAt": "2024-07-09T10:09:49.695Z",
      "updatedAt": "2024-07-09T10:27:26.351Z"
    },
    "blog_description": [
      "This is paragraph number one",
      "This is paragraph number two"
    ],
    "author": "Sayed",
    "blog_images": [
      {
        "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
      }
    ],
    "categoryId": "b294a8ac-f71e-4ac2-9751-c5a1543af9f0",
    "blog_videos": [
      {
        "key": "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720613614982.mp4",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/page_section/videos/KA-Animals%20Stock%20Video%20Footage%20for%20Free%20Download-1720613614982.mp4"
      }
    ],
    "og_image": {
      "key": "kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png",
      "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/blog/images/KA-income_tax_consultancy-1720613614986.png"
    },
    "published_date": "2024-07-10T12:13:42.041Z",
    "content": "<p> This is content record</p>",
    "webpageId": "a2247b20-bc15-4fb3-a16b-b4374587e20d",
    "status": "ACTIVATED",
    "createdAt": "2024-07-10T12:13:42.041Z",
    "updatedAt": "2024-07-10T12:13:42.041Z"
  },
}
```

##

## 2.10 Team Section Config:

The reason for Team Section configuration is when rendering the team section so that the system can manage team section setting and users can getting team member info.

### API Reference

### (a) Create a member

- #### Endpoint: `/api/v1/content/team/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Optional :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE: **File allow to upload only for image type file. You can select single image and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "name": "Md. Kausar Hossain",
  "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
  "designationId": "b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9",
  "description": "",
  "socialLink": {
    "facebook": "https://www.facebook.com",
    "twitter": "https://www.twitter.com",
    "linkedIn": "https://www.linkedin.com",
    "instagram": "https://www.instagram.com"
  }
}
```

#### Response:

```json
{
  "success": true,
  "message": "Member is created successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "bucket_pathname": null,
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:22:05.818Z"
  }
}
```

### (b) Get all private members

- #### Endpoint: `/api/v1/content/team/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**       | **Description**                                                                                                                                                                                                                                       |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`          | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                 |
| `limit`         | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                              |
| `sortBy`        | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_.                                              |
| `sortOrder`     | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                         |
| `searchTerm`    | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`identifier`_, _`content`_. _`Example: ?searchTerm=kausar hossain`_.                                                           |
| `status`        | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                                 |
| `departmentId`  | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId=d3f1ca92-a6f2-4747-8832-6e58db0515af`_.    |
| `designationId` | **(Optional) :** "designationId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "designationId" field. _`Example: ?designationId=b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9`_. |
| `isPublished` | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. _`Example: ?isPublished=true`_. |

- #### Response:

```json
{
  "success": true,
  "message": "Member are fetched successfully!",
  "data": {
    "meta": {
      "page": 1,
      "limit": 10,
      "total": 1
    },
    "data": [
      {
        "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
        "name": "Md. Kausar Hossain",
        "department": {
          "id": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Higher Management Department",
          "identifier": "higher-management-department",
          "isDeleted": false,
          "createdAt": "2024-07-13T10:58:10.268Z",
          "updatedAt": "2024-07-13T10:58:10.268Z"
        },
        "designation": {
          "id": "b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9",
          "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Chairman",
          "identifier": "chairman",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:08:19.446Z",
          "updatedAt": "2024-07-13T11:08:19.446Z"
        },
        "description": "",
        "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
        "socialLink": {
          "id": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
          "facebook": "https://www.facebook.com",
          "twitter": "https://www.twitter.com",
          "linkedIn": "https://www.linkedin.com",
          "instagram": "https://www.instagram.com",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:22:05.400Z",
          "updatedAt": "2024-07-13T11:22:05.400Z"
        },
        "status": "ACTIVATED",
        "createdAt": "2024-07-13T11:22:05.818Z",
        "updatedAt": "2024-07-13T11:22:05.818Z"
      }
    ]
  }
}
```

### (c) Get all public  members

- #### Endpoint: `/api/v1/content/team/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**       | **Description**                                                                                                                                                                                                                                       |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`          | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                 |
| `limit`         | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                              |
| `sortBy`        | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_.                                              |
| `sortOrder`     | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                         |
| `searchTerm`    | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`identifier`_, _`content`_. _`Example: ?searchTerm=kausar hossain`_.                                                           |
| `status`        | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                                 |
| `departmentId`  | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId=d3f1ca92-a6f2-4747-8832-6e58db0515af`_.    |
| `designationId` | **(Optional) :** "designationId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "designationId" field. _`Example: ?designationId=b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9`_. |
| `isPublished` | **(Optional) :** "isPublished" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "isPublished" field. _`Example: ?isPublished=true`_. |

- #### Response:

```json
{
  "success": true,
  "message": "Member are fetched successfully!",
  "data": {
    "meta": {
      "page": 1,
      "limit": 10,
      "total": 1
    },
    "data": [
      {
        "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
        "name": "Md. Kausar Hossain",
        "department": {
          "id": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Higher Management Department",
          "identifier": "higher-management-department",
          "isDeleted": false,
          "createdAt": "2024-07-13T10:58:10.268Z",
          "updatedAt": "2024-07-13T10:58:10.268Z"
        },
        "designation": {
          "id": "b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9",
          "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Chairman",
          "identifier": "chairman",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:08:19.446Z",
          "updatedAt": "2024-07-13T11:08:19.446Z"
        },
        "description": "",
        "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
        "socialLink": {
          "id": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
          "facebook": "https://www.facebook.com",
          "twitter": "https://www.twitter.com",
          "linkedIn": "https://www.linkedin.com",
          "instagram": "https://www.instagram.com",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:22:05.400Z",
          "updatedAt": "2024-07-13T11:22:05.400Z"
        },
        "status": "ACTIVATED",
        "createdAt": "2024-07-13T11:22:05.818Z",
        "updatedAt": "2024-07-13T11:22:05.818Z"
      }
    ]
  }
}
```

### (d) Get single member

- #### Endpoint: `/api/v1/content/team/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Member are fetched successfully!",
  "data": {
        "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
        "name": "Md. Kausar Hossain",
        "department": {
          "id": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Higher Management Department",
          "identifier": "higher-management-department",
          "isDeleted": false,
          "createdAt": "2024-07-13T10:58:10.268Z",
          "updatedAt": "2024-07-13T10:58:10.268Z"
        },
        "designation": {
          "id": "b3f68bed-9cd0-4df8-8e85-a76fdc5e8ef9",
          "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
          "title": "Chairman",
          "identifier": "chairman",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:08:19.446Z",
          "updatedAt": "2024-07-13T11:08:19.446Z"
        },
        "description": "",
        "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
        "socialLink": {
          "id": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
          "facebook": "https://www.facebook.com",
          "twitter": "https://www.twitter.com",
          "linkedIn": "https://www.linkedin.com",
          "instagram": "https://www.instagram.com",
          "isDeleted": false,
          "createdAt": "2024-07-13T11:22:05.400Z",
          "updatedAt": "2024-07-13T11:22:05.400Z"
        },
        "status": "ACTIVATED",
        "createdAt": "2024-07-13T11:22:05.818Z",
        "updatedAt": "2024-07-13T11:22:05.818Z"
      }
}
```

### (e) Update member

- #### Endpoint: `/api/v1/content/team/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Optional :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE:

1. **File allow to upload only for image type file. You can select single image and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Member is updated successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "bucket_pathname": null,
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:34:32.481Z"
  }
}
```

### (f) Delete member

- #### Endpoint: `/api/v1/content/team/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Member is deleted successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "bucket_pathname": "kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:38:57.157Z"
  }
}
```

### (g) Change status of member

- #### Endpoint: `/api/v1/content/team/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Member status is changed successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "bucket_pathname": "kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:40:37.472Z"
  }
}
```

### (h) Change image of team

- #### Endpoint: `/api/v1/content/team/change-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Member image is changed successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "bucket_pathname": "kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:40:37.472Z"
  }
}
```

### (i) Change published status of item

- #### Endpoint: `/api/v1/content/team/published/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{{
  "success": true,
  "message": "Member published status is changed successfully!",
  "data": {
    "id": "fb1ab7d6-f8f7-4607-a897-35d260500db0",
    "name": "Md. Kausar Hossain",
    "departmentId": "d3f1ca92-a6f2-4747-8832-6e58db0515af",
    "designationId": "fe714ac6-fb08-4f18-8145-31e439607c81",
    "description": "",
    "socialLinkId": "7fb907d0-c29c-4dc5-b75e-cd5e1ec1cf58",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "bucket_pathname": "kausar-and-associates/content/team/images/KA-users-vector-super-admin-1720870650531.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-13T11:22:05.818Z",
    "updatedAt": "2024-07-13T11:40:37.472Z"
  }
}
}
```

##

## 2.11 Core Value Config:

The reason for Core Value Section configuration is when rendering the core values so that the system can manage core value section setting and users can getting values info.

### API Reference

### (a) Create a core value

- #### Endpoint: `/api/v1/content/core-value/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE: **File allow to upload only for image type file. You can select single image and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "title": "Intеgrity",
  "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings and opеrations."
}
```

#### Response:

```json
{
  "success": true,
  "message": "Core value is created successfully!",
  "data": {
    "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
    "title": "Intеgrity",
    "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings and opеrations.",
    "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-law_firm-1720935230278.png",
    "bucket_pathname": "kausar-and-associates/content/core-value/images/KA-law_firm-1720935230278.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-14T05:33:53.692Z",
    "updatedAt": "2024-07-14T05:33:53.692Z"
  }
}
```

### (b) Get all core values

- #### Endpoint: `/api/v1/content/core-value/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                           |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                  |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`description`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`description`_. _`Example: ?searchTerm=intеgrity`_.                                     |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                     |

- #### Response:

```json
{
    "success": true,
    "message": "Core value are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
                "title": "Intеgrity",
                "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings and opеrations.",
                "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-law_firm-1720935230278.png",
                "status": "ACTIVATED",
                "createdAt": "2024-07-14T05:33:53.692Z",
                "updatedAt": "2024-07-14T05:33:53.692Z"
            },
            ...
        ]
    }
}
```

### (c) Get single item

- #### Endpoint: `/api/v1/content/core-value/:id`
- #### Method: `GET`

- #### Response:

```json
{
  "success": true,
  "message": "Member are fetched successfully!",
  "data":    {
                "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
                "title": "Intеgrity",
                "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings and opеrations.",
                "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-law_firm-1720935230278.png",
                "status": "ACTIVATED",
                "createdAt": "2024-07-14T05:33:53.692Z",
                "updatedAt": "2024-07-14T05:33:53.692Z"
            }
}
```


### (c) Update core value

- #### Endpoint: `/api/v1/content/core-value/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Optional :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE:

1. **File allow to upload only for image type file. You can select single image and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings."
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Member is updated successfully!",
  "data": {
    "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
    "title": "Intеgrity",
    "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings.",
    "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "bucket_pathname": "kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-14T05:33:53.692Z",
    "updatedAt": "2024-07-14T05:57:30.983Z"
  }
}
```

### (d) Delete core value

- #### Endpoint: `/api/v1/content/core-value/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Core value is deleted successfully!",
  "data": {
    "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
    "title": "Intеgrity",
    "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings.",
    "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "bucket_pathname": "kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-14T05:33:53.692Z",
    "updatedAt": "2024-07-14T05:59:37.780Z"
  }
}
```

### (e) Change status of core value

- #### Endpoint: `/api/v1/content/core-value/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Core value status is changed successfully!",
  "data": {
    "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
    "title": "Intеgrity",
    "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings.",
    "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "bucket_pathname": "kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-14T05:33:53.692Z",
    "updatedAt": "2024-07-14T06:01:59.912Z"
  }
}
```

### (e) Change icon of team

- #### Endpoint: `/api/v1/content/core-value/change-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Item image is changed successfully!",
  "data": {
    "id": "79891db8-f35d-46c5-b7c1-93619f915b26",
    "title": "Intеgrity",
    "description": "Wе maintain thе highеst еthical standards in our cliеnt dеalings.",
    "icon": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "bucket_pathname": "kausar-and-associates/content/core-value/images/KA-income_tax_consultancy-1720936647373.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-14T05:33:53.692Z",
    "updatedAt": "2024-07-14T06:01:59.912Z"
  }
}
```

##

## 2.12 FAQ Config:

The reason for FAQ Section configuration is when rendering the FAQ section so that the system can manage FAQ section setting and users can getting FAQ info.

### API Reference

### (a) Create a FAQ

- #### Endpoint: `/api/v1/content/faq/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
  "answer": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230"
}
```

#### Response:

```json
{
  "success": true,
  "message": "FAQ is created successfully!",
  "data": {
    "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
    "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
    "answer": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-14T07:18:26.338Z",
    "updatedAt": "2024-07-14T07:18:26.338Z"
  }
}
```

### (b) Get all private FAQ

- #### Endpoint: `/api/v1/content/faq/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                         |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                   |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`question`_, _`answer`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                           |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`question`_, _`answer`_. _`Example: ?searchTerm=locatеd`_.                                       |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                   |

- #### Response:

```json
{
    "success": true,
    "message": "FAQ are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
                "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
                "answer": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-07-14T07:18:26.338Z",
                "updatedAt": "2024-07-14T07:18:26.338Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public FAQ

- #### Endpoint: `/api/v1/content/faq/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                         |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                   |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`question`_, _`answer`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                           |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`question`_, _`answer`_. _`Example: ?searchTerm=locatеd`_.                                       |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                   |

- #### Response:

```json
{
    "success": true,
    "message": "FAQ are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
                "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
                "answer": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-07-14T07:18:26.338Z",
                "updatedAt": "2024-07-14T07:18:26.338Z"
            },
            ...
        ]
    }
}
```


### (d) Update a FAQ

- #### Endpoint: `/api/v1/content/faq/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "answer": "Tropical Allauddin Towеr Housе-32/C (Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230, Bangladesh."
}
```

- #### Response:

```json
{
  "success": true,
  "message": "FAQ is updated successfully!",
  "data": {
    "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
    "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
    "answer": "Tropical Allauddin Towеr Housе-32/C (Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230, Bangladesh.",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-14T07:18:26.338Z",
    "updatedAt": "2024-07-14T07:26:38.261Z"
  }
}
```

### (e) Delete FAQ

- #### Endpoint: `/api/v1/content/faq/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "FAQ is deleted successfully!",
  "data": {
    "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
    "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
    "answer": "Tropical Allauddin Towеr Housе-32/C (Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230, Bangladesh.",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-14T07:18:26.338Z",
    "updatedAt": "2024-07-14T07:27:35.825Z"
  }
}
```

### (f) Change status of FAQ

- #### Endpoint: `/api/v1/content/faq/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "FAQ status is changed successfully!",
  "data": {
    "id": "4a5ec702-e900-436c-8cdc-6fa01e1ddf9c",
    "question": "Whеrе is Kausar & Associatеs Ltd locatеd?",
    "answer": "Tropical Allauddin Towеr Housе-32/C (Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230, Bangladesh.",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-14T07:18:26.338Z",
    "updatedAt": "2024-07-14T07:30:03.981Z"
  }
}
```

##

## 2.13 Memories Config:

The reason for memories Section configuration is when rendering the memories section so that the system can manage memories section setting and users can getting memories info.

### API Reference

### (a) Create a memory

- #### Endpoint: `/api/v1/content/memory/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE:

1. **File allow to upload only for image type file. You can select single image and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "title": "Birthday Celebration of Kausar Hossain",
  "description": "some description of birthday celebration of Kausar Hossain"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Birthday Celebration of Kausar Hossain is created successfully!",
  "data": {
    "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
    "title": "Birthday Celebration of Kausar Hossain",
    "description": "some description of birthday celebration of Kausar Hossain",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "bucket_pathname": "kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-15T05:26:49.670Z",
    "updatedAt": "2024-07-15T05:26:49.670Z"
  }
}
```

### (b) Get all memory

- #### Endpoint: `/api/v1/content/memory/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                           |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                  |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`description`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`description`_. _`Example: ?searchTerm=birhday`_.                                       |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                     |

- #### Response:

```json
{
    "success": true,
    "message": "Memories are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
                "title": "Birthday Celebration of Kausar Hossain",
                "description": "some description of birthday celebration of Kausar Hossain",
                "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
                "status": "ACTIVATED",
                "createdAt": "2024-07-15T05:26:49.670Z",
                "updatedAt": "2024-07-15T05:26:49.670Z"
            },
            ...
        ]
    }
}
```

### (c) Get single memory

- #### Endpoint: `/api/v1/content/memory/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Memory is fetched successfully!",
  "data":   {
                "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
                "title": "Birthday Celebration of Kausar Hossain",
                "description": "some description of birthday celebration of Kausar Hossain",
                "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
                "status": "ACTIVATED",
                "createdAt": "2024-07-15T05:26:49.670Z",
                "updatedAt": "2024-07-15T05:26:49.670Z"
            },
}
```


### (d) Update a Mmmory

- #### Endpoint: `/api/v1/content/memory/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Birthday Celebration of Pallab Ghosal",
  "description": "Some description of birthday celebration of Pallab Ghosal"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Birthday Celebration of Pallab Ghosal is updated successfully!",
  "data": {
    "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
    "title": "Birthday Celebration of Pallab Ghosal",
    "description": "Some description of birthday celebration of Pallab Ghosal",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "bucket_pathname": "kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-15T05:26:49.670Z",
    "updatedAt": "2024-07-15T05:36:57.109Z"
  }
}
```

### (e) Delete a memory

- #### Endpoint: `/api/v1/content/memory/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Birthday Celebration of Pallab Ghosal is deleted successfully!",
  "data": {
    "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
    "title": "Birthday Celebration of Pallab Ghosal",
    "description": "Some description of birthday celebration of Pallab Ghosal",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "bucket_pathname": "kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-15T05:26:49.670Z",
    "updatedAt": "2024-07-15T05:38:56.009Z"
  }
}
```

### (f) Change status of memory

- #### Endpoint: `/api/v1/content/memory/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Birthday Celebration of Pallab Ghosal status is changed successfully!",
  "data": {
    "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
    "title": "Birthday Celebration of Pallab Ghosal",
    "description": "Some description of birthday celebration of Pallab Ghosal",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "bucket_pathname": "kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-15T05:26:49.670Z",
    "updatedAt": "2024-07-15T05:40:47.923Z"
  }
}
```

### (g) Change image of memory

- #### Endpoint: `/api/v1/content/memory/change-image/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Memory image is changed successfully!",
  "data": {
    "id": "b8d7385d-b363-42d2-8acf-07c58fc74a53",
    "title": "Birthday Celebration of Pallab Ghosal",
    "description": "Some description of birthday celebration of Pallab Ghosal",
    "image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "bucket_pathname": "kausar-and-associates/content/memory/images/KA-sky-5534319_640-1721021206220.png",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-15T05:26:49.670Z",
    "updatedAt": "2024-07-15T05:40:47.923Z"
  }
}
```

##

## 2.14 Company Video Config:

The reason for Company Video Section configuration is when rendering the company video section so that the system can manage company videos section setting and users can getting info.

### API Reference

### (a) Create a company video

- #### Endpoint: `/api/v1/content/company-video/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Whеrе is Kausar & Associatеs Ltd locatеd?",
  "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
  "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Whеrе is Kausar & Associatеs Ltd locatеd? is created successfully!",
  "data": {
    "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
    "title": "Whеrе is Kausar & Associatеs Ltd locatеd?",
    "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
    "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-16T05:50:00.020Z",
    "updatedAt": "2024-07-16T05:50:00.020Z"
  }
}
```

### (b) Get all Company Videos

- #### Endpoint: `/api/v1/content/company-video/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                           |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                  |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`description`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`description`_. _`Example: ?searchTerm=locatеd`_.                                       |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                     |

- #### Response:

```json
{
    "success": true,
    "message": "Company videos are retrieve successfully!",
    "data": {
        "meta": {
            "total": 1,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
                "title": "Whеrе is Kausar & Associatеs Ltd locatеd?",
                "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
                "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-07-16T05:50:00.020Z",
                "updatedAt": "2024-07-16T05:50:00.020Z"
            },
            ...
        ]
    }
}
```

### (c) Get single item

- #### Endpoint: `/api/v1/content/company-video/0e3c5a40-6466-45c2-8094-cff715b0f666`
- #### Method: `GET`
- #### Response:

```json
{
    "success": true,
    "message": "Item is fetched successfully!",
    "data": {
                "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
                "title": "Whеrе is Kausar & Associatеs Ltd locatеd?",
                "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
                "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-07-16T05:50:00.020Z",
                "updatedAt": "2024-07-16T05:50:00.020Z"
            }
}
```


### (d) Update a company video

- #### Endpoint: `/api/v1/content/company-video/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "How to complete tax return file."
}
```

- #### Response:

```json
{
  "success": true,
  "message": "How to complete tax return file. is updated successfully!",
  "data": {
    "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
    "title": "How to complete tax return file.",
    "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
    "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-16T05:50:00.020Z",
    "updatedAt": "2024-07-16T05:58:59.043Z"
  }
}
```

### (e) Delete company video

- #### Endpoint: `/api/v1/content/company-video/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "How to complete tax return file. is deleted successfully!",
  "data": {
    "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
    "title": "How to complete tax return file.",
    "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
    "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-16T05:50:00.020Z",
    "updatedAt": "2024-07-16T06:00:22.208Z"
  }
}
```

### (f) Change status of company video

- #### Endpoint: `/api/v1/content/faq/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "How to complete tax return file. status is changed successfully!",
  "data": {
    "id": "ccacd08b-c3d7-4956-a899-c416c6da7243",
    "title": "How to complete tax return file.",
    "video_url": "https://youtu.be/18-0_4-LDWw?si=Ful-NBIJl18UOdMN",
    "description": "Tropical Allauddin Towеr Housе-32/C(Lift-7/Flat: E), Road-02, Sеctor-03, Uttara, Dhaka-1230",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-16T05:50:00.020Z",
    "updatedAt": "2024-07-16T06:02:26.287Z"
  }
}
```

##

## 2.15 Forms and Template Config:

The reason for forms_and_template section configuration is when rendering the forms section so that the system can manage forms_and_template section setting and users can getting info.

### API Reference

### (a) Create a forms

- #### Endpoint: `/api/v1/content/ft/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |
| `data`    | `Form-Data` | **Required :** data |

##### NOTE:

1. **File allow to upload only for pdf type file. You can select single pdf and can request to upload by append file in Form-Data**

- #### Sample Request Body:

```json
{
  "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
  "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
  "title": "Return Form",
  "description": "Return Form - ITA - 2023 - Except Individual & Company - Bangla"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Return Form is created successfully!",
  "data": {
    "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
    "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "Return Form",
    "description": "Return Form - ITA - 2023 - Except Individual & Company - Bangla",
    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-27T08:11:34.854Z",
    "updatedAt": "2024-07-27T08:11:34.854Z"
  }
}
```

### (b) Get all private forms_and_template

- #### Endpoint: `/api/v1/content/ft/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**     | **Description**                                                                                                                                                                                                                                 |
| :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`        | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                           |
| `limit`       | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                        |
| `sortBy`      | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`description`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_.                       |
| `sortOrder`   | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                   |
| `searchTerm`  | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`description`_. _`Example: ?searchTerm=birhday`_.                                                             |
| `status`      | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                           |
| `authorityId` | **(Optional) :** "authorityId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "authorityId" field. _`Example: ?authorityId=7740c5f7-6f52-4f30-a443-2581d0ddcd10`_. |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. _`Example: ?categoryId=7740c5f7-6f52-4f30-a443-2581d0ddcd10`_.    |

- #### Response:

```json
{
    "success": true,
    "message": "Forms and Templates are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
                "category": {
                    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
                    "title": "TAX Form"
                },
                "authority": {
                    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
                    "title": "NBR 1"
                },
                "title": "Return Form",
                "description": "Return Form - ITA - 2023 - Except Individual & Company - Bangla",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "status": "ACTIVATED",
                "createdAt": "2024-07-27T08:11:34.854Z",
                "updatedAt": "2024-07-27T08:11:34.854Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public forms_and_template

- #### Endpoint: `/api/v1/content/ft/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**     | **Description**                                                                                                                                                                                                                                 |
| :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`        | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                           |
| `limit`       | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                        |
| `sortBy`      | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`description`_ _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_.                       |
| `sortOrder`   | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                   |
| `searchTerm`  | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`description`_. _`Example: ?searchTerm=birhday`_.                                                             |
| `status`      | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                                           |
| `authorityId` | **(Optional) :** "authorityId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "authorityId" field. _`Example: ?authorityId=7740c5f7-6f52-4f30-a443-2581d0ddcd10`_. |
| `categoryId`  | **(Optional) :** "categoryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "categoryId" field. _`Example: ?categoryId=7740c5f7-6f52-4f30-a443-2581d0ddcd10`_.    |

- #### Response:

```json
{
    "success": true,
    "message": "Forms and Templates are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
                "category": {
                    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
                    "title": "TAX Form"
                },
                "authority": {
                    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
                    "title": "NBR 1"
                },
                "title": "Return Form",
                "description": "Return Form - ITA - 2023 - Except Individual & Company - Bangla",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "status": "ACTIVATED",
                "createdAt": "2024-07-27T08:11:34.854Z",
                "updatedAt": "2024-07-27T08:11:34.854Z"
            },
            ...
        ]
    }
}
```

### (d) Get single item

- #### Endpoint: `/api/v1/content/ft/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |



- #### Response:

```json
{
    "success": true,
    "message": "Item is fetched successfully!",
    "data": {
                "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
                "category": {
                    "id": "57eae411-67ba-4df1-9775-79db92116c5c",
                    "title": "TAX Form"
                },
                "authority": {
                    "id": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
                    "title": "NBR 1"
                },
                "title": "Return Form",
                "description": "Return Form - ITA - 2023 - Except Individual & Company - Bangla",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
                "status": "ACTIVATED",
                "createdAt": "2024-07-27T08:11:34.854Z",
                "updatedAt": "2024-07-27T08:11:34.854Z"
            },
}
```

### (e) Update a forms_and_template

- #### Endpoint: `/api/v1/content/ft/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Return Form 2024",
  "description": "Return Form - ITA - 2024 - Except Individual & Company - Bangla"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Return Form 2024 is updated successfully!",
  "data": {
    "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
    "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "Return Form 2024",
    "description": "Return Form - ITA - 2024 - Except Individual & Company - Bangla",
    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-27T08:11:34.854Z",
    "updatedAt": "2024-07-27T08:27:25.325Z"
  }
}
```

### (f) Delete a forms_and_template

- #### Endpoint: `/api/v1/content/ft/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Return Form 2024 is deleted successfully!",
  "data": {
    "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
    "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "Return Form 2024",
    "description": "Return Form - ITA - 2024 - Except Individual & Company - Bangla",
    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-27T08:11:34.854Z",
    "updatedAt": "2024-07-27T08:29:44.654Z"
  }
}
```

### (g) Change status of forms-and-template

- #### Endpoint: `/api/v1/content/ft/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Return Form 2024 status is changed successfully!",
  "data": {
    "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
    "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "Return Form 2024",
    "description": "Return Form - ITA - 2024 - Except Individual & Company - Bangla",
    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-27T08:11:34.854Z",
    "updatedAt": "2024-07-27T08:31:01.267Z"
  }
}
```

### (h) Change file of team

- #### Endpoint: `/api/v1/content/ft/change-file/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

- #### Response:

```json
{
  "success": true,
  "message": "Member image is changed successfully!",
  "data": {
    "id": "6a804246-ab28-4595-b9ad-93c8a30afe62",
    "authorityId": "7740c5f7-6f52-4f30-a443-2581d0ddcd10",
    "categoryId": "57eae411-67ba-4df1-9775-79db92116c5c",
    "title": "Return Form 2024",
    "description": "Return Form - ITA - 2024 - Except Individual & Company - Bangla",
    "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "bucket_pathname": "kausar-and-associates/content/forms/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722067891001.pdf",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-27T08:11:34.854Z",
    "updatedAt": "2024-07-27T08:31:01.267Z"
  }
}
```


##

## 2.16 Resource Portal Config:

The reason for Resource Portal configuration is when rendering the resource portal so that the system can manage resources setting and users can getting resource content.

### API Reference

### (a) Create a resource

- #### Endpoint: `/api/v1/content/rp/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Required :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE: **Files allow to upload only for images includes pdf type file. 'Application/pdf' type file record by "resource_profiles" and 'image/' type file record by "cover_images". You can select multiple files and can request to upload by append files in Form-Data**

- #### Sample Request Body:

```json
{
  "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
  "title": "ABC",
  "description": ["abc"],
  "published_date": "2024-06-30"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Resource is created successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["abc"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf"
      }
    ],
    "published": "2024-06-30T00:00:00.000Z",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-28T07:51:03.400Z"
  }
}
```

### (b) Get all resources

- #### Endpoint: `/api/v1/content/rp/`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                          |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                    |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                 |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`published`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=createdAt`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                            |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`title`_, _`published`_ . _`Example: ?searchTerm=abc`_.                                           |
| `status`     | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                    |

- #### Response:

```json
{
    "success": true,
    "message": "Resources are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
                "category": {
                    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
                    "title": "Start a business"
                },
                "title": "ABC",
                "description": [
                    "abc"
                ],
                "cover_images": [
                    {
                        "key": "kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png",
                        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png"
                    }
                ],
                "resource_profiles": [
                    {
                        "key": "kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf",
                        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf"
                    }
                ],
                "status": "ACTIVATED",
                "createdAt": "2024-07-28T07:51:03.400Z",
                "updatedAt": "2024-07-28T07:51:03.400Z"
            },
            ...
        ]
    }
}
```

### (c) Get single item

- #### Endpoint: `/api/v1/content/rp/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |



- #### Response:

```json
{
    "success": true,
    "message": "Item is fetched successfully!",
    "data": {
                "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
                "category": {
                    "id": "99b9909c-eebf-4276-971e-9c98d14c595f",
                    "title": "Start a business"
                },
                "title": "ABC",
                "description": [
                    "abc"
                ],
                "cover_images": [
                    {
                        "key": "kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png",
                        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png"
                    }
                ],
                "resource_profiles": [
                    {
                        "key": "kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf",
                        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf"
                    }
                ],
                "status": "ACTIVATED",
                "createdAt": "2024-07-28T07:51:03.400Z",
                "updatedAt": "2024-07-28T07:51:03.400Z"
            }
}
```



### (d) Update resource

- #### Endpoint: `/api/v1/content/rp/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |
| `data`    | `Form-Data` | **Required :** data  |

##### NOTE:

1. **Files allow to upload only for images includes pdf type file. 'Application/pdf' type file record by "resource_profiles" and 'image/' type file record by "cover_images". You can select multiple files and can request to upload by append files in Form-Data**
2. **When You update cover_images or resource_profiles field with image / pdf Files by append in Form-Data then previous_cover_key field for cover_image field and image type file and previous_profile_key field for resource_profiles field and application/pdf type file is required.**
3. **Main reason of previous_cover_key and previous_profile_key field is to delete uploaded file into AWS S3 bucket.**

- #### Sample Request Body:

```json
{
  "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
  "title": "ABC",
  "description": ["This is description of ABC resource portal"],
  "published_date": "2024-06-25",
  "previous_cover_key": [
    "kausar-and-associates/content/resource/cover/KA-wp-login_error-1722153059341.png"
  ], // when update cover_images field file by Form-Data then this field is required.
  "previous_profile_key": [
    "kausar-and-associates/content/resource/profile/KA-UnigResort_Namecheap_Two_Factor_Auth_Backup_Code-1722153059342.pdf"
  ] // when update resource_profiles file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Resource is updated successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["This is description of ABC resource portal"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-aminul@lynpersinds-1722231507990.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-aminul%40lynpersinds-1722231507990.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf"
      }
    ],
    "published": "2024-06-25T00:00:00.000Z",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-29T05:38:35.884Z"
  }
}
```

### (e) Delete resource

- #### Endpoint: `/api/v1/content/rp/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Resource is deleted successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["This is description of ABC resource portal"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-aminul@lynpersinds-1722231507990.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-aminul%40lynpersinds-1722231507990.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf"
      }
    ],
    "published": "2024-06-25T00:00:00.000Z",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-29T05:53:59.216Z"
  }
}
```

### (f) Change status of resource

- #### Endpoint: `/api/v1/content/rp/status/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Resource status is changed successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["This is description of ABC resource portal"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-aminul@lynpersinds-1722231507990.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-aminul%40lynpersinds-1722231507990.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf"
      }
    ],
    "published": "2024-06-25T00:00:00.000Z",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-29T05:57:03.207Z"
  }
}
```


### (g) add file into slide

- #### Endpoint: `/api/v1/content/rp/add-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Body Request by:

| Parameter | Type        | Description          |
| :-------- | :---------- | :------------------- |
| `files`   | `Form-Data` | **Optional :** files |


- #### Response:

```json
{
  "success": true,
  "message": "Slide is updated successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["This is description of ABC resource portal"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-aminul@lynpersinds-1722231507990.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-aminul%40lynpersinds-1722231507990.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf"
      }
    ],
    "published": "2024-06-25T00:00:00.000Z",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-29T05:57:03.207Z"
  }
}
```


### (h) remove file from slide

- #### Endpoint: `/api/v1/content/rp/remove-files/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |


##### NOTE:

1. **Files allow to upload only for image and video type file. You can select multiple image and pdf and can request to upload by append files in Form-Data**
2. **When You update cover image and pdf file field with providing Files by append in Form-Data then previous_cover_key field for image type file and previous_profile_key field for pdf type file is required.**
3. **Main reason of previous_cover_key and previous_profile_key field is to delete uploaded file into AWS S3 bucket.**


- #### Sample Request Body:

```json
{
  "previous_cover_key": [
    "kausar-and-associates/content/page_section/images/KA-law_firm-1720432715109.png"
  ], // when update image file by Form-Data then this field is required.
  "previous_profile_key": [
    "kausar-and-associates/content/page_section/videos/KA-Animals Stock Video Footage for Free Download-1720432715105.mp4"
  ] // when update video file by Form-Data then this field is required.
}
```

- #### Response:

```json
{
  "success": true,
  "message": "File is removed successfully!",
  "data": {
    "id": "89b09a7b-7398-4b6e-afda-2895d11d4840",
    "categoryId": "99b9909c-eebf-4276-971e-9c98d14c595f",
    "title": "ABC",
    "description": ["This is description of ABC resource portal"],
    "cover_images": [
      {
        "key": "kausar-and-associates/content/resource/cover/KA-aminul@lynpersinds-1722231507990.png",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/cover/KA-aminul%40lynpersinds-1722231507990.png"
      }
    ],
    "resource_profiles": [
      {
        "key": "kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf",
        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/content/resource/profile/KA-Invoice-74592-1722231507993.pdf"
      }
    ],
    "published": "2024-06-25T00:00:00.000Z",
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-28T07:51:03.400Z",
    "updatedAt": "2024-07-29T05:57:03.207Z"
  }
}
```

##
