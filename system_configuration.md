# Project Configuration Module

The Project Configuration Module in the User Management, Content Management, Service Request Management System are designed to allow administrators to customize and manage various aspects of the system's settings, preferences, and operational parameters. This module ensures that the application can be tailored to meet the specific needs and workflows of the company.

## 1. Common configuration for other modules

## 1.1 Client Type Config:

The reason for client type configuration is when creating a client so that the system can record his type.

##### NOTE:

1.  [USER MANAGEMENT MODULE](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/user_management.md) is dependency on **Common Configuration Module**.
2.  [USER MANAGEMENT MODULE](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/user_management.md) is dependency on **User Management Configuration Module**.

### API Reference

### (a) Create a client type

- #### Endpoint: `/api/v1/system/client-type`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Common",
  "identifier": "common"
}
```

#### Response:

```json
{
  "success": true,
  "message": "Common is created successfully!",
  "data": {
    "id": "1b66c7c4-0ff8-40b2-938a-5360d5f079ae",
    "title": "Common",
    "identifier": "common",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:40:59.421Z",
    "updatedAt": "2024-07-02T12:40:59.421Z"
  }
}
```

### (b) Get all client-types

- #### Endpoint: `/api/v1/system/client-type`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Client types are retrieve successfully!",
    "data": [
        {
            "id": "0351a528-9f26-45f5-b63f-c340b07a7e1e",
            "title": "Common",
            "identifier": "common",
            "isDeleted": false,
            "createdAt": "2024-06-29T07:14:21.095Z",
            "updatedAt": "2024-06-29T07:14:21.095Z"
        },
        ...
    ]
}
```

### (c) Get single client-types

- #### Endpoint: `/api/v1/system/client-type/:clientTypeId`
- #### Method: `GET`

- #### Response:

```json
{
  "success": true,
  "message": "Individual type retrieve successfully!",
  "data": {
    "id": "fd1b7261-2a91-4ad2-8a30-d49b960ccdab",
    "title": "Common",
    "identifier": "common",
    "isDeleted": false,
    "createdAt": "2024-07-11T11:16:12.591Z",
    "updatedAt": "2024-07-11T11:16:12.591Z"
  }
}
```

### (d) Update client-type

- #### Endpoint: `/api/v1/system/client-type/:clientTypeId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Common",
  "identifier": "common"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Common is updated successfully!",
  "data": {
    "id": "0351a528-9f26-45f5-b63f-c340b07a7e1e",
    "title": "Common",
    "identifier": "common",
    "isDeleted": false,
    "createdAt": "2024-06-29T07:14:21.095Z",
    "updatedAt": "2024-07-02T12:43:47.230Z"
  }
}
```

### (e) Delete client-type

- #### Endpoint: `/api/v1/system/client-type/:clientTypeId`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Common Department is deleted successfully!",
  "data": {
    "id": "0351a528-9f26-45f5-b63f-c340b07a7e1e",
    "title": "Common",
    "identifier": "common",
    "isDeleted": false,
    "createdAt": "2024-06-29T07:14:21.095Z",
    "updatedAt": "2024-07-02T12:43:47.230Z"
  }
}
```

##

## 1.2 Business Config:

The reason for business configuration is when creating a business so that the system can record this type.

### API Reference

### (a) Create a business

- #### Endpoint: `/api/v1/system/business`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `primary_logo`       | `Form-Data` | **Required :** file                            |
| `secondary_logo`       | `Form-Data` | **Optional :** file                            |
| `data`       | `Form-Data` | **Required :** data                            |

- #### Sample Request Body:

```json
{
    "business": {
        "name": "ABC",
        "descriptions": [
            "A",
            "B"
        ],
        "email": "check@gmail.com",
        "web_mail": "info@abc.com",
        "primary_phone": "01450000000",
        "secondary_phone": "01450000000",
        "primary_tel": "4529825222",
        "secondary_tel": "4529825222",
        "footer_links": [
            {
                "label": "ABC",
                "url": "https://abcd.com"
            }
        ],
        "footer_get_us": [
            {
                "label": "ABC",
                "url": "https://abcd.com"
            }
        ]
    },
    "location": {
        "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
        "state": "Dhaka",
        "city": "Uttara",
        "address_line": "abcd road, sector-03"
    },
    "social_links": {
        "facebook": "https://facebook.com"
    }
}
```

#### Response:

```json
{
  "success": true,
  "message": "ABC is created successfully!",
  "data": {
"business": {
            "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
            "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
            "name": "ABC",
            "tag_line": null,
            "descriptions": [
                "A",
                "B"
            ],
            "primary_logo": {
                "key": "darul-maqaam/business/logo/KA-blog_image-1730265005952.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-blog_image-1730265005952.png"
            },
            "secondary_logo": null,
            "email": "check@gmail.com",
            "web_mail": "info@abc.com",
            "primary_phone": "01450000000",
            "secondary_phone": "01450000000",
            "primary_tel": "4529825222",
            "secondary_tel": "4529825222",
            "footer_links": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "footer_get_us": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T05:10:05.957Z",
            "businessBranches": [
                {
                    "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
                    "name": "Uttara",
                    "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
                    "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
                    "email": "uttara.abc@gmail.com",
                    "web_mail": "uttara@abc.com.bd",
                    "primary_phone": "01700000000",
                    "secondary_phone": null,
                    "primary_tel": null,
                    "secondary_tel": null,
                    "descriptions": [],
                    "status": "ACTIVATED",
                    "isDeleted": false,
                    "createdAt": "2024-10-30T05:15:59.395Z",
                    "updatedAt": "2024-10-30T05:18:44.164Z"
                }
            ],
            "socialLinks": {
                "id": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
                "facebook": "https://facebook.com",
                "twitter": null,
                "linkedIn": null,
                "instagram": null,
                "youtube": null,
                "website": null,
                "isDeleted": false,
                "createdAt": "2024-10-30T05:10:05.957Z",
                "updatedAt": "2024-10-30T05:10:05.957Z"
            }
        },
        "location": {
            "id": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
            "state": "Dhaka",
            "city": "Uttara",
            "address_line": "abcd road, sector-03",
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T05:10:05.957Z",
            "country": {
                "id": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                "name": "Bangladesh",
                "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/symbol/Bangladesh_Flag.png",
                "bucket_pathname": "default/symbol/Bangladesh_Flag.png",
                "currency": "BDT",
                "code": "088",
                "iso3": "DB",
                "phone_code": "+88",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T05:30:37.999Z",
                "updatedAt": "2024-10-30T05:43:07.363Z"
            }
        }
  }
}
```

### (b) Get business

- #### Endpoint: `/api/v1/api/v1/system/business`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "ABC is fetched successfully!",
    "data": {
        "business": {
            "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
            "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
            "name": "ABC",
            "tag_line": null,
            "descriptions": [
                "A",
                "B"
            ],
            "primary_logo": {
                "key": "darul-maqaam/business/logo/KA-blog_image-1730265005952.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-blog_image-1730265005952.png"
            },
            "secondary_logo": null,
            "email": "check@gmail.com",
            "web_mail": "info@abc.com",
            "primary_phone": "01450000000",
            "secondary_phone": "01450000000",
            "primary_tel": "4529825222",
            "secondary_tel": "4529825222",
            "footer_links": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "footer_get_us": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T05:10:05.957Z",
            "businessBranches": [
                {
                    "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
                    "name": "Uttara",
                    "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
                    "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
                    "email": "uttara.abc@gmail.com",
                    "web_mail": "uttara@abc.com.bd",
                    "primary_phone": "01700000000",
                    "secondary_phone": null,
                    "primary_tel": null,
                    "secondary_tel": null,
                    "descriptions": [],
                    "status": "ACTIVATED",
                    "isDeleted": false,
                    "createdAt": "2024-10-30T05:15:59.395Z",
                    "updatedAt": "2024-10-30T05:18:44.164Z"
                }
            ],
            "socialLinks": {
                "id": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
                "facebook": "https://facebook.com",
                "twitter": null,
                "linkedIn": null,
                "instagram": null,
                "youtube": null,
                "website": null,
                "isDeleted": false,
                "createdAt": "2024-10-30T05:10:05.957Z",
                "updatedAt": "2024-10-30T05:10:05.957Z"
            }
        },
        "location": {
            "id": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
            "state": "Dhaka",
            "city": "Uttara",
            "address_line": "abcd road, sector-03",
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T05:10:05.957Z",
            "country": {
                "id": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                "name": "Bangladesh",
                "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/symbol/Bangladesh_Flag.png",
                "bucket_pathname": "default/symbol/Bangladesh_Flag.png",
                "currency": "BDT",
                "code": "088",
                "iso3": "DB",
                "phone_code": "+88",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T05:30:37.999Z",
                "updatedAt": "2024-10-30T05:43:07.363Z"
            }
        }
    }
}
```



### (d) Update business

- #### Endpoint: `/api/v1/api/v1/system/business`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
    "business" : {
        "name" : "XYZ",
        "email" : "xyz@gmail.com",
        "primary_phone" : "01758474747",
        "primary_tel" : "+889985458545"
    }
}
```

- #### Response:

```json
{
    "success": true,
    "message": "XYZ is updated successfully!",
    "data": {
        "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
        "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
        "name": "XYZ",
        "tag_line": null,
        "descriptions": [
            "A",
            "B"
        ],
        "primary_logo": {
            "key": "darul-maqaam/business/logo/KA-blog_image-1730265005952.png",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-blog_image-1730265005952.png"
        },
        "secondary_logo": null,
        "email": "xyz@gmail.com",
        "web_mail": "info@abc.com",
        "primary_phone": "01758474747",
        "secondary_phone": "01450000000",
        "primary_tel": "+889985458545",
        "secondary_tel": "4529825222",
        "footer_links": [
            {
                "url": "https://abcd.com",
                "label": "ABC"
            }
        ],
        "footer_get_us": [
            {
                "url": "https://abcd.com",
                "label": "ABC"
            }
        ],
        "createdAt": "2024-10-30T05:10:05.957Z",
        "updatedAt": "2024-10-30T08:44:27.471Z"
    }
}
```

### (e) Change Logo

- #### Endpoint: `/api/v1/api/v1/system/business/change-logo`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `primary_logo`       | `Form-Data` | **Optional :** file                            |
| `secondary_logo`       | `Form-Data` | **Optional :** file                            |
| `data`       | `Form-Data` | **Required :** data                            |


- #### Sample Request Body:

```json
{
    "previous_primary_key" : "darul-maqaam/business/logo/KA-blog_image-1730265005952.png",
}
```



- #### Response:

```json
{
    "success": true,
    "message": "XYZ logo changed successfully!",
    "data": {
        "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
        "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
        "name": "XYZ",
        "tag_line": null,
        "descriptions": [
            "A",
            "B"
        ],
        "primary_logo": {
            "key": "darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png",
            "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png"
        },
        "secondary_logo": null,
        "email": "xyz@gmail.com",
        "web_mail": "info@abc.com",
        "primary_phone": "01758474747",
        "secondary_phone": "01450000000",
        "primary_tel": "+889985458545",
        "secondary_tel": "4529825222",
        "footer_links": [
            {
                "url": "https://abcd.com",
                "label": "ABC"
            }
        ],
        "footer_get_us": [
            {
                "url": "https://abcd.com",
                "label": "ABC"
            }
        ],
        "createdAt": "2024-10-30T05:10:05.957Z",
        "updatedAt": "2024-10-30T08:55:44.354Z"
    }
}
```

##

### 1.3 Branch Config:

### API Reference

### (a) Create a branch

- #### Endpoint: `/api/v1/system/branch/create`
- #### Method: `POST`
- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
    "branch": {
        "name": "Uttara",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000"
    },
    "location": {
        "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
        "state": "Dhaka",
        "city": "Uttara",
        "address_line": "abcd road, sector-03"
    }
}
```

- #### Response:

```json
{
    "success": true,
    "message": "Branch is create successfully!",
    "data": {
        "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
        "name": "Uttara",
        "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000",
        "secondary_phone": null,
        "primary_tel": null,
        "secondary_tel": null,
        "summary": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-30T05:15:59.395Z",
        "updatedAt": "2024-10-30T05:18:44.164Z",
        "business": {
            "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
            "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
            "name": "XYZ",
            "tag_line": null,
            "descriptions": [
                "A",
                "B"
            ],
            "primary_logo": {
                "key": "darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png"
            },
            "secondary_logo": null,
            "email": "xyz@gmail.com",
            "web_mail": "info@abc.com",
            "primary_phone": "01758474747",
            "secondary_phone": "01450000000",
            "primary_tel": "+889985458545",
            "secondary_tel": "4529825222",
            "footer_links": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "footer_get_us": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T08:55:44.354Z"
        },
        "location": {
            "id": "51114750-0c45-4b79-b95f-eb13d3aca44e",
            "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
            "state": "Dhaka",
            "city": "Uttara",
            "address_line": "abcd road, sector-03",
            "createdAt": "2024-10-30T05:15:59.395Z",
            "updatedAt": "2024-10-30T05:15:59.395Z",
            "country": {
                "id": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                "name": "Bangladesh",
                "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/symbol/Bangladesh_Flag.png",
                "bucket_pathname": "default/symbol/Bangladesh_Flag.png",
                "currency": "BDT",
                "code": "088",
                "iso3": "DB",
                "phone_code": "+88",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T05:30:37.999Z",
                "updatedAt": "2024-10-30T05:43:07.363Z"
            }
        }
    }
}
```

### (b) Get all branches

- #### Endpoint: `/api/v1/system/branch`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                           |
| :----------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                 |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_.                   |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`name`_. _`Example: ?searchTerm=dhaka`_.                                            |
| `businessId`  | **(Optional) :** "businessId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "businessId" field. _`Example: ?businessId={id}`_. |
| `status`  | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Branches are fetched successfully!",
    "data": {
        "meta": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "data": [
            {
                "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
                "name": "Uttara",
                "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
                "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
                "email": "uttara.abc@gmail.com",
                "web_mail": "uttara@abc.com.bd",
                "primary_phone": "01700000000",
                "secondary_phone": null,
                "primary_tel": null,
                "secondary_tel": null,
                "summary": "",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-30T05:15:59.395Z",
                "updatedAt": "2024-10-30T05:18:44.164Z",
                "business": {
                    "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
                    "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
                    "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
                    "name": "XYZ",
                    "tag_line": null,
                    "descriptions": [
                        "A",
                        "B"
                    ],
                    "primary_logo": {
                        "key": "darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png",
                        "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png"
                    },
                    "secondary_logo": null,
                    "email": "xyz@gmail.com",
                    "web_mail": "info@abc.com",
                    "primary_phone": "01758474747",
                    "secondary_phone": "01450000000",
                    "primary_tel": "+889985458545",
                    "secondary_tel": "4529825222",
                    "footer_links": [
                        {
                            "url": "https://abcd.com",
                            "label": "ABC"
                        }
                    ],
                    "footer_get_us": [
                        {
                            "url": "https://abcd.com",
                            "label": "ABC"
                        }
                    ],
                    "createdAt": "2024-10-30T05:10:05.957Z",
                    "updatedAt": "2024-10-30T08:55:44.354Z"
                },
                "location": {
                    "id": "51114750-0c45-4b79-b95f-eb13d3aca44e",
                    "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                    "state": "Dhaka",
                    "city": "Uttara",
                    "address_line": "abcd road, sector-03",
                    "createdAt": "2024-10-30T05:15:59.395Z",
                    "updatedAt": "2024-10-30T05:15:59.395Z",
                    "country": {
                        "id": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                        "name": "Bangladesh",
                        "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/symbol/Bangladesh_Flag.png",
                        "bucket_pathname": "default/symbol/Bangladesh_Flag.png",
                        "currency": "BDT",
                        "code": "088",
                        "iso3": "DB",
                        "phone_code": "+88",
                        "status": "ACTIVATED",
                        "isDeleted": false,
                        "createdAt": "2024-10-20T05:30:37.999Z",
                        "updatedAt": "2024-10-30T05:43:07.363Z"
                    }
                }
            }
        ]
    }
}
```

### (c) Get single branch

- #### Endpoint: `/api/v1/system/branch/id`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Branch is fetched successfully!",
    "data": {
        "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
        "name": "Uttara",
        "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000",
        "secondary_phone": null,
        "primary_tel": null,
        "secondary_tel": null,
        "summary": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-30T05:15:59.395Z",
        "updatedAt": "2024-10-30T05:18:44.164Z",
        "business": {
            "id": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
            "locationId": "a35338d5-163e-490b-aa81-d7b184e9b8dd",
            "socialLinkId": "0f6c38dd-5c9f-459e-8433-830a026eeeba",
            "name": "XYZ",
            "tag_line": null,
            "descriptions": [
                "A",
                "B"
            ],
            "primary_logo": {
                "key": "darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png",
                "url": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/darul-maqaam/business/logo/KA-KA-Logo-1730278540853.png"
            },
            "secondary_logo": null,
            "email": "xyz@gmail.com",
            "web_mail": "info@abc.com",
            "primary_phone": "01758474747",
            "secondary_phone": "01450000000",
            "primary_tel": "+889985458545",
            "secondary_tel": "4529825222",
            "footer_links": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "footer_get_us": [
                {
                    "url": "https://abcd.com",
                    "label": "ABC"
                }
            ],
            "createdAt": "2024-10-30T05:10:05.957Z",
            "updatedAt": "2024-10-30T08:55:44.354Z"
        },
        "location": {
            "id": "51114750-0c45-4b79-b95f-eb13d3aca44e",
            "countryId": "091de05d-1cf7-4d80-9605-3ecad299e8af",
            "state": "Dhaka",
            "city": "Uttara",
            "address_line": "abcd road, sector-03",
            "createdAt": "2024-10-30T05:15:59.395Z",
            "updatedAt": "2024-10-30T05:15:59.395Z",
            "country": {
                "id": "091de05d-1cf7-4d80-9605-3ecad299e8af",
                "name": "Bangladesh",
                "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/symbol/Bangladesh_Flag.png",
                "bucket_pathname": "default/symbol/Bangladesh_Flag.png",
                "currency": "BDT",
                "code": "088",
                "iso3": "DB",
                "phone_code": "+88",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-10-20T05:30:37.999Z",
                "updatedAt": "2024-10-30T05:43:07.363Z"
            }
        }
    }
}
```



### (d) Update branch

- #### Endpoint: `/api/v1/system/branch/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
    "branch" : {
        "name" : "ABCD"
    }
}
```

- #### Response:

```json
{
    "success": true,
    "message": "Branch is updated successfully!",
    "data": {
        "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
        "name": "ABCD",
        "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000",
        "secondary_phone": null,
        "primary_tel": null,
        "secondary_tel": null,
        "summary": "",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-10-30T05:15:59.395Z",
        "updatedAt": "2024-10-30T09:12:52.231Z"
    }
}
```

### (e) Delete branch

- #### Endpoint: `/api/v1/system/branch/:id`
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
    "message": "Branch is deleted successfully!",
    "data": {
        "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
        "name": "ABCD",
        "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000",
        "secondary_phone": null,
        "primary_tel": null,
        "secondary_tel": null,
        "summary": "",
        "status": "ACTIVATED",
        "isDeleted": true,
        "createdAt": "2024-10-30T05:15:59.395Z",
        "updatedAt": "2024-10-30T09:14:09.575Z"
    }
}
```

### (f)  Change status

- #### Endpoint: `/api/v1/system/branch/status/:id`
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
    "message": "Branch status is changed successfully!",
    "data": {
        "id": "088b2e4e-2720-41ef-a31d-b40eba3c9cc3",
        "name": "ABCD",
        "businessId": "095f7b63-3816-40b9-a47b-4fcf5d2ca133",
        "locationId": "51114750-0c45-4b79-b95f-eb13d3aca44e",
        "email": "uttara.abc@gmail.com",
        "web_mail": "uttara@abc.com.bd",
        "primary_phone": "01700000000",
        "secondary_phone": null,
        "primary_tel": null,
        "secondary_tel": null,
        "summary": "",
        "status": "BLOCKED",
        "isDeleted": false,
        "createdAt": "2024-10-30T05:15:59.395Z",
        "updatedAt": "2024-10-30T09:17:43.973Z"
    }
}
```

###


## 2. User Management Configuration for "User Management Module":

The User Management Settings section of the Project Configuration Module in the Management System Software allows administrators to manage and customize user-related configurations. This ensures that the system supports a structured and secure approach to user access, user information assignments, and account management.

##### NOTE:

1. [**USER MANAGEMENT MODULE**](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/user_management.md) is dependency on **Common Configuration Module**.
2. [**USER MANAGEMENT MODULE**](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/user_management.md) is dependency on **User Management Configuration Module**.
3. `SERVICE REQUEST MODULE` is dependency on **Common Configuration Module**.

## 2.1 User Address Config:

The reason for user address configuration is when creating a user so that the system can record his present, permanent or register address.

### 2.1.1 Country

### API Reference

### (a) Create a country

- #### Endpoint: `/api/v1/system/address/country/create`
- #### Method: `POST`

- #### API Key and Body Request by:

| Parameter    | Type        | Description                                    |
| :----------- | :---------- | :--------------------------------------------- |
| `auth_token` | `string`    | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `file`       | `Form-Data` | **Required :** file                            |
| `data`       | `Form-Data` | **Required :** data                            |

- #### Sample Request Body:

```json
{
  "name": "Bangladesh",
  "currency": "BDT",
  "code": "088",
  "iso3": "BD",
  "phone_code": "+88"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "India is created successfully!",
  "data": {
    "id": "64883de2-91d2-43ff-a019-13f281f3613f",
    "name": "India",
    "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/symbol/KA-1719917001108.png",
    "bucket_pathname": "kausar-and-associates/symbol/KA-1719917001108.png",
    "currency": "INR",
    "code": "091",
    "iso3": "IN",
    "phone_code": "+91",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-02T10:43:23.801Z",
    "updatedAt": "2024-07-02T10:43:23.801Z"
  }
}
```

### (b) Get countries

- #### Endpoint: `/api/v1/system/address/country`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                                                           |
| :----------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                                                 |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`currency`_, _`code`_, _`phone_code`_, _`iso3`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`name`_, _`currency`_, _`code`_, _`phone_code`_, _`iso3`_. _`Example: ?searchTerm=bangladesh`_.                    |

- #### Response:

```json
{
    "success": true,
    "message": "Countries retrieve successfully!",
    "data": {
        "meta": {
            "total": 2,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "64883de2-91d2-43ff-a019-13f281f3613f",
                "name": "India",
                "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/symbol/KA-1719917001108.png",
                "bucket_pathname": "kausar-and-associates/symbol/KA-1719917001108.png",
                "currency": "INR",
                "code": "091",
                "iso3": "IN",
                "phone_code": "+91",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-07-02T10:43:23.801Z",
                "updatedAt": "2024-07-02T10:43:23.801Z"
            },
            ...
        ]
    }
}
```

### (c) Update country

- #### Endpoint: `/api/v1/system/address/country/:countryId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "name": "Bangladesh",
  "currency": "BDT",
  "code": "088",
  "iso3": "BD",
  "phone_code": "+88"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Bangladesh is updated successfully!",
  "data": {
    "id": "baafa3da-a579-40d0-81be-5157149f5032",
    "name": "Bangladesh",
    "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/symbol/KA-1719643823049.png",
    "bucket_pathname": "kausar-and-associates/symbol/KA-1719643823049.png",
    "currency": "BDT",
    "code": "088",
    "iso3": "DB",
    "phone_code": "+880",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-06-29T06:50:26.217Z",
    "updatedAt": "2024-07-02T11:03:41.847Z"
  }
}
```

### (d) Delete country

- #### Endpoint: `/api/v1/system/address/country/:countryId`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Bangladesh is deleted successfully!",
  "data": {
    "id": "baafa3da-a579-40d0-81be-5157149f5032",
    "name": "Bangladesh",
    "symbol": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/symbol/KA-1719643823049.png",
    "bucket_pathname": "kausar-and-associates/symbol/KA-1719643823049.png",
    "currency": "BDT",
    "code": "088",
    "iso3": "DB",
    "phone_code": "+880",
    "status": "ACTIVATED",
    "isDeleted": true,
    "createdAt": "2024-06-29T06:50:26.217Z",
    "updatedAt": "2024-07-02T11:03:41.847Z"
  }
}
```

###

###

### 2.1.2 Division

### API Reference

### (a) Create a division

- #### Endpoint: `/api/v1/system/address/division/create`
- #### Method: `POST`
- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
  "name": "Dhaka"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Mymensing is created successfully!",
  "data": {
    "id": "1df5be06-2d18-4e31-93b8-02dd85326a8a",
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "name": "Mymensing",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-02T11:44:13.194Z",
    "updatedAt": "2024-07-02T11:44:13.194Z"
  }
}
```

### (b) Get divisions

- #### Endpoint: `/api/v1/system/address/division`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                           |
| :----------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                     |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                 |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_.                   |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                             |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`name`_. _`Example: ?searchTerm=dhaka`_.                                            |
| `countryId`  | **(Optional) :** "countryId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "countryId" field. _`Example: ?countryId={id}`_. |

- #### Response:

```json
{
  "success": true,
  "message": "Division retrieve successfully!",
  "data": {
    "meta": {
      "total": 2,
      "page": 1,
      "limit": 10
    },
    "data": [
      {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-06-29T06:51:26.661Z"
      },
      {
        "id": "1df5be06-2d18-4e31-93b8-02dd85326a8a",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Mymensing",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-07-02T11:44:13.194Z",
        "updatedAt": "2024-07-02T11:44:13.194Z"
      }
    ]
  }
}
```

### (c) Update division

- #### Endpoint: `/api/v1/system/address/division/:divisionId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "name": "Dhaka"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Dhaka is updated successfully!",
  "data": {
    "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "name": "Dhaka",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-06-29T06:51:26.661Z",
    "updatedAt": "2024-07-02T11:48:10.451Z"
  }
}
```

### (d) Delete division

- #### Endpoint: `/api/v1/system/address/division/:divisionId`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Dhaka is deleted successfully!",
  "data": {
    "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "name": "Dhaka",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-06-29T06:51:26.661Z",
    "updatedAt": "2024-07-02T11:48:10.451Z"
  }
}
```

###

###

### 2.1.3 District

### API Reference

### (a) Create a district

- #### Endpoint: `/api/v1/system/address/district/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
  "name": "Manikganj"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Manikganj is created successfully!",
  "data": {
    "id": "e5e24342-1d9a-46cd-860f-ea004968552e",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "name": "Manikganj",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:05:03.959Z",
    "updatedAt": "2024-07-02T12:05:03.959Z"
  }
}
```

### (b) Get districts

- #### Endpoint: `/api/v1/system/address/district`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                                              |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                        |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                    |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`name`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_.                      |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`name`_. _`Example: ?searchTerm=manikganj`_.                                           |
| `divisionId` | **(Optional) :** "divisionId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "divisionId" field. _`Example: ?divisionId={id}`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Districts retrieve successfully!",
    "data": {
        "meta": {
            "total": 3,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
                "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
                "name": "Dhaka",
                "status": "ACTIVATED",
                "isDeleted": false,
                "createdAt": "2024-06-29T06:53:04.958Z",
                "updatedAt": "2024-06-29T06:53:04.958Z"
            },
            ...
        ]
    }
}
```

### (c) Update district

- #### Endpoint: `/api/v1/system/address/district/:districtId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "name": "Mymensing"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Mymensing is updated successfully!",
  "data": {
    "id": "e5e24342-1d9a-46cd-860f-ea004968552e",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "name": "Mymensing",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:05:03.959Z",
    "updatedAt": "2024-07-02T12:10:32.346Z"
  }
}
```

### (d) Delete district

- #### Endpoint: `/api/v1/system/address/district/:districtId`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |

- #### Response:

```json
{
  "success": true,
  "message": "Mymensing is deleted successfully!",
  "data": {
    "id": "e5e24342-1d9a-46cd-860f-ea004968552e",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "name": "Mymensing",
    "status": "ACTIVATED",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:05:03.959Z",
    "updatedAt": "2024-07-02T12:10:32.346Z"
  }
}
```

###

###

## 2.2 Department

The reason for department configuration is when creating a employee so that the system can record his department and designation.

### API Reference

### (a) Create a department

- #### Endpoint: `/api/v1/system/department/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Accounts Department",
  "identifier": "accounts-department"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Accounts Department is created successfully!",
  "data": {
    "id": "352e797b-caf7-4b64-a578-fa3a6f5a9701",
    "title": "Accounts Department",
    "identifier": "accounts-department",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:26:50.704Z",
    "updatedAt": "2024-07-02T12:26:50.704Z"
  }
}
```

### (b) Get all private departments

- #### Endpoint: `/api/v1/system/department/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                          |
| :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                    |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                            |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`title`_. _`Example: ?searchTerm=account department`_.             |

- #### Response:

```json
{
    "success": true,
    "message": "Departments is retrieve successfully!",
    "data": {
        "meta": {
            "total": 3,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "352e797b-caf7-4b64-a578-fa3a6f5a9701",
                "title": "Accounts Department",
                "identifier": "accounts-department",
                "isDeleted": false,
                "createdAt": "2024-07-02T12:26:50.704Z",
                "updatedAt": "2024-07-02T12:26:50.704Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public departments

- #### Endpoint: `/api/v1/system/department/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**    | **Description**                                                                                                                                                                          |
| :----------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`       | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                    |
| `limit`      | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                |
| `sortBy`     | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=name`_. |
| `sortOrder`  | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                            |
| `searchTerm` | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`title`_. _`Example: ?searchTerm=account department`_.             |

- #### Response:

```json
{
    "success": true,
    "message": "Departments is retrieve successfully!",
    "data": {
        "meta": {
            "total": 3,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "352e797b-caf7-4b64-a578-fa3a6f5a9701",
                "title": "Accounts Department",
                "identifier": "accounts-department",
                "isDeleted": false,
                "createdAt": "2024-07-02T12:26:50.704Z",
                "updatedAt": "2024-07-02T12:26:50.704Z"
            },
            ...
        ]
    }
}
```


### (d) Update department

- #### Endpoint: `/api/v1/system/department/:departmentId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Accounts Department"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Accounts Department is updated successfully!",
  "data": {
    "id": "352e797b-caf7-4b64-a578-fa3a6f5a9701",
    "title": "Accounts Department",
    "identifier": "accounts-department",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:26:50.704Z",
    "updatedAt": "2024-07-02T12:30:01.899Z"
  }
}
```

### (e) Delete department

- #### Endpoint: `/api/v1/system/department/:departmentId`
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
  "message": "Accounts Department is deleted successfully!",
  "data": {
    "id": "352e797b-caf7-4b64-a578-fa3a6f5a9701",
    "title": "Accounts Department",
    "identifier": "accounts-department",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:26:50.704Z",
    "updatedAt": "2024-07-02T12:30:01.899Z"
  }
}
```

###

###

## 2.3 Designation

The reason for designation configuration is when creating a employee so that the system can record his designation.

### API Reference

### (a) Create a designation

- #### Endpoint: `/api/v1/system/designation/create`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
  "title": "Adviser",
  "identifier": "adviser"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Adviser is created successfully!",
  "data": {
    "id": "137acec0-07c9-4129-a94d-8fa692582f1e",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "title": "Adviser",
    "identifier": "adviser",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:35:20.483Z",
    "updatedAt": "2024-07-02T12:35:20.483Z"
  }
}
```

### (b) Get all private designations

- #### Endpoint: `/api/v1/system/designation/private`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Query Parameter:

| **Query**      | **Description**                                                                                                                                                                                                    |
| :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`         | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                              |
| `limit`        | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                          |
| `sortBy`       | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.                          |
| `sortOrder`    | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                      |
| `searchTerm`   | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`title`_. _`Example: ?searchTerm=adviser`_.                                                  |
| `departmentId` | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId={id}`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Designations are retrieve successfully!",
    "data": {
        "meta": {
            "total": 4,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "137acec0-07c9-4129-a94d-8fa692582f1e",
                "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Adviser",
                "identifier": "adviser",
                "isDeleted": false,
                "createdAt": "2024-07-02T12:35:20.483Z",
                "updatedAt": "2024-07-02T12:35:20.483Z"
            },
            ...
        ]
    }
}
```

### (c) Get all public designations

- #### Endpoint: `/api/v1/system/designation/public`
- #### Method: `GET`

- #### Query Parameter:

| **Query**      | **Description**                                                                                                                                                                                                    |
| :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`         | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                              |
| `limit`        | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=15`._                                                                                                                          |
| `sortBy`       | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`title`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=title`_.                          |
| `sortOrder`    | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                      |
| `searchTerm`   | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following field: _`title`_. _`Example: ?searchTerm=adviser`_.                                                  |
| `departmentId` | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId={id}`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Designations are retrieve successfully!",
    "data": {
        "meta": {
            "total": 4,
            "page": 1,
            "limit": 10
        },
        "data": [
            {
                "id": "137acec0-07c9-4129-a94d-8fa692582f1e",
                "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Adviser",
                "identifier": "adviser",
                "isDeleted": false,
                "createdAt": "2024-07-02T12:35:20.483Z",
                "updatedAt": "2024-07-02T12:35:20.483Z"
            },
            ...
        ]
    }
}
```

### (d) Update designation

- #### Endpoint: `/api/v1/system/designation/:designationId`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |

- #### Sample Request Body:

```json
{
  "title": "Adviser"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Adviser is updated successfully!",
  "data": {
    "id": "137acec0-07c9-4129-a94d-8fa692582f1e",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "title": "Adviser",
    "identifier": "adviser",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:35:20.483Z",
    "updatedAt": "2024-07-02T12:36:54.269Z"
  }
}
```

### (e) Delete designation

- #### Endpoint: `/api/v1/system/designation/:designationId`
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
  "message": "Adviser Department is deleted successfully!",
  "data": {
    "id": "137acec0-07c9-4129-a94d-8fa692582f1e",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "title": "Adviser",
    "identifier": "adviser",
    "isDeleted": false,
    "createdAt": "2024-07-02T12:35:20.483Z",
    "updatedAt": "2024-07-02T12:36:54.269Z"
  }
}
```

###

###
