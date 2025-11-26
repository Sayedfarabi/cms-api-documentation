# USER MANAGEMENT MODULE:

The User Management Module in the User Management, Content Management, Service Request Management are designed to allow administrators to customize and manage various aspects of the system's users, preferences, and operational parameters. This module ensures that the application can be tailored to meet the specific needs and workflows of the company.

## 1. User Management:

The User Management of the Project Modules in the Management System Software allows administrators to manage and customize authenticate users. This ensures that the system supports a structured and secure approach to user access, user information assignments, content management, service request management and account management.

#### NOTE:

1. `USER MANAGEMENT MODULE` is dependency on [**Common Configuration Module**](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/system_configuration.md).

2. `USER MANAGEMENT MODULE` is dependency on [**User Management Configuration Module**](https://github.com/hotchpotch-innovations/KausarAssociateServer/blob/main/system_configuration.md).

3. `SERVICE REQUEST MODULE` is dependency on **User Management Module**.

## 1.1 User

The reason for user is when creating a user so that the system can record his data and manage user authorization and authentication.

### API Reference

### (a) Create Super Admin

- #### Endpoint: `/api/v1/user/create-super-admin`
- #### Method: `POST`
- #### API Key and Body Request by:

| Parameter    | Type        | Description                                    |
| :----------- | :---------- | :--------------------------------------------- |
| `auth_token` | `string`    | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `file`       | `Form-Data` | **Optional :** file                            |
| `data`       | `Form-Data` | **Required :** data                            |

- #### Sample Request Body:

```json
{
  "password": "user123",
  "admin": {
    "name": "Kausar Hossain",
    "email": "hossain.kausar@gmail.com",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "web_mail": "info@kausar-and-associates.com",
    "phone": "+8801700000001",
    "gender": "MALE"
  },
  "social_links": {
    "facebook": "https://facebook_example",
    "twitter": "https://twitter_example",
    "linkedIn": "https://linkedIn_example",
    "instagram": "https://instagram_example"
  },
  "present_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  },
  "permanent_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Kausar Hossain is created successfully!",
  "data": {
    "id": "cb0b9a44-829c-4324-991a-4a9b0187bf22",
    "gu_id": "KAL-23LF004",
    "name": "Kausar Hossain",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "email": "hossain.kausar@gmail.com",
    "web_mail": "info@kausar-and-associates.com",
    "phone": "+8801700000002",
    "gender": "MALE",
    "socialLinkId": "48ea85dc-bfdc-4406-bf89-e60aaf487f62",
    "presentAddressId": "550ef654-31bf-471a-a67d-d62fa8d9bf45",
    "permanentAddressId": "dd1b4045-2baa-409e-b427-131f80163c92",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-03T07:06:49.221Z",
    "updatedAt": "2024-07-03T07:06:49.221Z"
  }
}
```

### (b) Create Admin

- #### Endpoint: `/api/v1/user/create-admin`
- #### Method: `POST`
- #### API Key and Body Request by:

| Parameter    | Type        | Description                                     |
| :----------- | :---------- | :---------------------------------------------- |
| `auth_token` | `string`    | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string`    | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `file`       | `Form-Data` | **Optional :** file                             |
| `data`       | `Form-Data` | **Required :** data                             |

- #### Sample Request Body:

```json
{
  "password": "user123",
  "admin": {
    "name": "Pallab Ghoshal",
    "email": "ghoshal.pallab@gmail.com",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "web_mail": "admin@kausar-and-associates.com",
    "phone": "+8801700000010",
    "gender": "MALE"
  },
  "social_links": {
    "facebook": "https://facebook_example",
    "twitter": "https://twitter_example",
    "linkedIn": "https://linkedIn_example",
    "instagram": "https://instagram_example"
  },
  "present_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  },
  "permanent_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Pallab Ghoshal is created successfully!",
  "data": {
    "id": "cb0b9a44-829c-4324-991a-4a9b0187bf22",
    "gu_id": "KAL-23LF005",
    "name": "Pallab Ghoshal",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "email": "ghoshal.pallab@gmail.com",
    "web_mail": "admin@kausar-and-associates.com",
    "phone": "+8801700000010",
    "gender": "MALE",
    "socialLinkId": "48ea85dc-bfdc-4406-bf89-e60aaf487f62",
    "presentAddressId": "550ef654-31bf-471a-a67d-d62fa8d9bf45",
    "permanentAddressId": "dd1b4045-2baa-409e-b427-131f80163c92",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-03T07:06:49.221Z",
    "updatedAt": "2024-07-03T07:06:49.221Z"
  }
}
```

### (c) Create Employee

- #### Endpoint: `/api/v1/user/create-employee`
- #### Method: `POST`
- #### API Key and Body Request by:

| Parameter    | Type        | Description                                     |
| :----------- | :---------- | :---------------------------------------------- |
| `auth_token` | `string`    | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string`    | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string`    | **User Role Permitted :** **`ADMIN`**           |
| `file`       | `Form-Data` | **Optional :** file                             |
| `data`       | `Form-Data` | **Required :** data                             |

- #### Sample Request Body:

```json
{
  "password": "user123",
  "admin": {
    "name": "Taufique Hasan",
    "email": "hasan.taufique@gmail.com",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "web_mail": "emp@kausar-and-associates.com",
    "phone": "+8801700000011",
    "gender": "MALE"
  },
  "social_links": {
    "facebook": "https://facebook_example",
    "twitter": "https://twitter_example",
    "linkedIn": "https://linkedIn_example",
    "instagram": "https://instagram_example"
  },
  "present_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  },
  "permanent_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Taufique Hasan is created successfully!",
  "data": {
    "id": "cb0b9a44-829c-4324-991a-4a9b0187bf22",
    "gu_id": "KAL-23LF006",
    "name": "Taufique Hasan",
    "departmentId": "d420df2a-3235-42e0-a919-1d48aa5045ca",
    "designationId": "70d64869-1495-4aa7-8cb2-9c83b3b04900",
    "email": "hasan.taufique@gmail.com",
    "web_mail": "emp@kausar-and-associates.com",
    "phone": "+8801700000011",
    "gender": "MALE",
    "socialLinkId": "48ea85dc-bfdc-4406-bf89-e60aaf487f62",
    "presentAddressId": "550ef654-31bf-471a-a67d-d62fa8d9bf45",
    "permanentAddressId": "dd1b4045-2baa-409e-b427-131f80163c92",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-03T07:06:49.221Z",
    "updatedAt": "2024-07-03T07:06:49.221Z"
  }
}
```

### (d) Create Client

- #### Endpoint: `/api/v1/user/create-client`
- #### Method: `POST`
- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Optional :** file |
| `data`    | `Form-Data` | **Required :** data |

- #### Sample Request Body:

```json
{
  "password": "user123",
  "client": {
    "clientTypeId": "4883e8af-0793-46ff-a2e3-061a366a92cc",
    "name_of_entity": "ABC",
    "owner_name": "Shamim Ahmed",
    "email": "abc@gmail.com",
    "phone": "+8801700000010",
    "gender": "MALE"
  }
}
```

##### NOTE: If "clientTypeId" (client type) is 'company' then "name_of_entity" is required.

- #### Response:

```json
{
  "success": true,
  "message": "User is created successfully!",
  "data": {
    "id": "0c630240-9ddc-4c62-b4fe-fed1b4e1fa60",
    "gu_id": "KAL-23LF00003",
    "name_of_entity": "ABC",
    "owner_name": "Shamim Ahmed",
    "father_name": null,
    "mother_name": null,
    "email": "abc@gmail.com",
    "nid": null,
    "trade_license": null,
    "incorporation": null,
    "e_tin": null,
    "e_bin": null,
    "circle": null,
    "zone": null,
    "phone": "+8801700000010",
    "gender": "MALE",
    "clientTypeId": "4883e8af-0793-46ff-a2e3-061a366a92cc",
    "registerAddressId": null,
    "presentAddressId": null,
    "permanentAddressId": null,
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-03T07:22:16.910Z",
    "updatedAt": "2024-07-03T07:22:16.910Z"
  }
}
```

### (e) Get All User

- #### Endpoint: `/api/v1/user/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |

##### NOTE:

1. `DEV_SUPER_ADMIN` can fetched available role user for: **DEV_SUPER_ADMIN**, **SUPER_ADMIN**, **ADMIN**, **EMPLOYEE** and **CLIENT**.
2. `SUPER_ADMIN` can fetched available role user for: **ADMIN**, **EMPLOYEE** and **CLIENT**.
3. `ADMIN` can fetched available role user for: **EMPLOYEE** and **CLIENT**.

- #### Query Parameter:

| **Query**      | **Description**                                                                                                                                                                                                            |
| :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`         | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                      |
| `limit`        | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                   |
| `sortBy`       | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`gu_id`_, _`role`_, _`email`_, _`status`_, _`createdAt`_, _`updatedAt`_. _`Example: ?sortBy=gu_id`_. |
| `sortOrder`    | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                              |
| `searchTerm`   | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`gu_id`_, _`email`_. _`Example: ?searchTerm=taufique.hasan@gmail.com`_.                             |
| `status`       | **(Optional) :** "status" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "status" field. _`Example: ?status=ACTIVATED`_.                      |
| `account_type` | **(Optional) :** "account\*type" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "account*type" field. *`Example: ?account_type=PRIVATE`\_.    |
| `role`         | **(Optional) :** "role" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "role" field. _`Example: ?role=ADMIN`_.                                |

- #### Response:

```json
{
  "success": true,
  "message": "Users data fetched!",
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 1
  },
  "data": [
    {
      "id": "df9d8a8e-1c9f-443f-ae09-01f0ef4c88e2",
      "gu_id": "KAL-23LF002",
      "email": "taufique.hasan@gmail.com",
      "role": "ADMIN",
      "needsPasswordChange": true,
      "status": "ACTIVATED",
      "account_type": "PRIVATE",
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "admin": {
        "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
        "gu_id": "KAL-23LF002",
        "name": "Toufique Hasan",
        "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
        "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
        "email": "taufique.hasan@gmail.com",
        "web_mail": "lawyer-taufique@kausar-and-associates.com",
        "phone": "+8801700000022",
        "gender": "MALE",
        "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
        "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
        "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
        "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
        "profile_image_changedAt": null,
        "bucket_pathname": null,
        "isDeleted": false,
        "createdAt": "2024-07-02T08:09:27.168Z",
        "updatedAt": "2024-07-02T08:09:27.168Z"
      },
      "employee": null,
      "client": null
    }
  ]
}
```

### (f) Change User Status

- #### Endpoint: `/api/v1//user/status/:gu_id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**           |

##### NOTE:

1. `DEV_SUPER_ADMIN` can change status available for: **DEV_SUPER_ADMIN**, **SUPER_ADMIN**, **ADMIN**, **EMPLOYEE** and **CLIENT**.
2. `SUPER_ADMIN` can change status available for: **ADMIN**, **EMPLOYEE** and **CLIENT**.
3. `ADMIN` can change status available for: **EMPLOYEE** and **CLIENT**.

- #### Response:

```json
{
  "success": true,
  "message": "User status is changed successfully!",
  "data": {
    "id": "c874436a-9af6-4f55-a4c8-c95eaf6012d6",
    "gu_id": "KAL-23LF003",
    "account_type": "PRIVATE",
    "email": "pallab1.kausarassociates@gmail.com",
    "password": "$2b$12$Mu1TQ4BFEhNq23QTTNLwK.NY98qFqCJ/zWlAZxmxVj0UWG6Y1AkNC",
    "role": "EMPLOYEE",
    "passwordChangedAt": null,
    "needsPasswordChange": true,
    "status": "BLOCKED",
    "isDeleted": false,
    "createdAt": "2024-07-02T08:12:48.046Z",
    "updatedAt": "2024-07-03T09:08:17.441Z"
  }
}
```

### (g) Get Own Profile

- #### Endpoint: `/api/v1/user/me`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |
| `auth_token` | `string` | **User Role Permitted :** **`EMPLOYEE`**        |
| `auth_token` | `string` | **User Role Permitted :** **`CLIENT`**          |

- #### Response:

```json
{
  "success": true,
  "message": "My profile data fetched!",
  "data": {
    "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
    "gu_id": "KAL-23LF002",
    "email": "taufique.hasan@gmail.com",
    "needsPasswordChange": true,
    "role": "ADMIN",
    "status": "ACTIVATED",
    "name": "Toufique Hasan",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
    "web_mail": "lawyer-taufique@kausar-and-associates.com",
    "phone": "+8801700000022",
    "gender": "MALE",
    "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
    "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
    "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-02T08:09:27.168Z",
    "updatedAt": "2024-07-02T08:09:27.168Z",
    "department": {
      "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Client Service Department",
      "identifier": "client-service",
      "isDeleted": false,
      "createdAt": "2024-07-02T07:46:22.131Z",
      "updatedAt": "2024-07-02T07:46:22.131Z"
    },
    "designation": {
      "id": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
      "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Lawyer",
      "identifier": "lawyer",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:05:36.658Z",
      "updatedAt": "2024-07-02T08:05:36.658Z"
    },
    "presentAddress": {
      "id": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "permanentAddress": {
      "id": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "socialLink": {
      "id": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
      "facebook": "https://facebook_example",
      "twitter": "https://twitter_example",
      "linkedIn": "https://linkedIn_example",
      "instagram": "https://instagram_example",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z"
    }
  }
}
```

### (h) Change Own Profile Photo

- #### Endpoint: `/api/v1/user/change-profile-image`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                 |
| :----------- | :------- | :------------------------------------------ |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**       |
| `auth_token` | `string` | **User Role Permitted :** **`EMPLOYEE`**    |
| `auth_token` | `string` | **User Role Permitted :** **`CLIENT`**      |

- #### Body Request by:

| Parameter | Type        | Description         |
| :-------- | :---------- | :------------------ |
| `file`    | `Form-Data` | **Required :** file |

##### NOTE: Functionally implementation for day limitation for change profile image. User can not change profile image until the limitation day is over. This is fully controlled by system administration.

- #### Response:

```json
{
  "success": true,
  "message": "Your profile image changed successfully!"
}
```

### (i) Update Own Profile

- #### Endpoint: `/api/v1/user/update-my-profile`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                |
| :----------- | :------- | :----------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**       |
| `auth_token` | `string` | **User Role Required :** **`EMPLOYEE`**    |
| `auth_token` | `string` | **User Role Required :** **`CLIENT`**      |

- #### Sample Request Body:

- ##### For Client:

```json
{
  "name_of_entity": "",
  "owner_name": "",
  "phone": "",
  "father_name": "",
  "mother_name": "",
  "nid": "",
  "trade_license": "",
  "incorporation": "",
  "e_tin": "",
  "e_bin": "",
  "zone": "",
  "circle": "",
  "present_address": {
    "countryId": "",
    "divisionId": "",
    "districtId": ""
  },
  "permanent_address": {
    "countryId": "",
    "divisionId": "",
    "districtId": ""
  },
  "register_address": {
    "countryId": "",
    "divisionId": "",
    "districtId": ""
  }
}
```

- ##### For Employee, Admin or Super Admin:

```json
{
  "name": "",
  "departmentId": "",
  "designationId": "",
  "web_mail": "",
  "phone": "",
  "present_address": {
    "countryId": "",
    "divisionId": "",
    "districtId": ""
  },
  "permanent_address": {
    "countryId": "",
    "divisionId": "",
    "districtId": ""
  },
  "social_links": {
    "facebook": "{URL}",
    "twitter": "{URL}",
    "linkedIn": "{URL}",
    "instagram": "{URL}"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Your profile updated successfully!",
  "data": null
}
```

##

## 1.2 Auth

The reason for auth is when login, changing password, reset password a user so that the system can verification his data and manage user authentication.

### (a) User login

- #### Endpoint: `/api/v1/auth/login`
- #### Method: `POST`

- #### Sample Request Body:

```json
{
  "email": "hossain.kausar@gmail.com",
  "password": "user123"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Logged in successfully!",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJndV9pZCI6IktBTC0yM0xGMDAyIiwiZW1haWwiOiJ0YXVmaXF1ZS5oYXNhbkBnbWFpbC5jb20iLCJyb2xlIjoiQURNSU4iLCJpYXQiOjE3MjAwMDUyMjgsImV4cCI6MTcyMDA5MTYyOH0.f-sY5m_e5TCaOWvoCZgrqq_SWGj21AfYYqSY47N-YHU",
    "needPasswordChange": true
  }
}
```

##### NOTE: If the user (without client) is first time login and "needPasswordChange" value is true then should be change password of the user.

### (b) User change password

- #### Endpoint: `/api/v1/auth/change-password`
- #### Method: `POST`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**           |
| `auth_token` | `string` | **User Role Required :** **`EMPLOYEE`**        |
| `auth_token` | `string` | **User Role Required :** **`CLIENT`**          |

- #### Sample Request Body:

```json
{
  "oldPassword": "user123",
  "newPassword": "user456"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Password Changed successfully"
}
```

### (c) Refresh Token

- #### Endpoint: `/api/v1/auth/refresh-token`
- #### Method: `POST`

- #### Response:

```json
{
  "success": true,
  "message": "Access token generated successfully!",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJndV9pZCI6IktBTC0yM0xGMDAyIiwiZW1haWwiOiJ0YXVmaXF1ZS5oYXNhbkBnbWFpbC5jb20iLCJyb2xlIjoiQURNSU4iLCJpYXQiOjE3MjAwMDUyMjgsImV4cCI6MTcyMDA5MTYyOH0.f-sY5m_e5TCaOWvoCZgrqq_SWGj21AfYYqSY47N-YHU",
    "needPasswordChange": false
  }
}
```

### (d) User forgot password

- #### Endpoint: `/api/v1/auth/forgot-password`
- #### Method: `POST`

- #### Sample Request Body:

```json
{
  "email": "hossain.kausar@gmail.com"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Check your email!"
}
```

##### NOTE: When the user request to forgot password for reset the password then must be check his email and he will be get a link for reset password.

### (e) User reset password

- #### Endpoint: `/api/v1/auth/reset-password`
- #### Method: `POST`

- #### Sample Request Body:

```json
{
  "id": "d3920129-7353-4ce7-8f50-edd434128793",
  "password": "user#2016"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Password Reset done!",
  "data": null
}
```

##

## 1.3 Admin

The reason for admin is when manage admin a dev super admin or super admin user so that the system can verification his data and manage admin.

### (a) Get All Admin

- #### Endpoint: `/api/v1/admin/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |

##### NOTE:

1. `DEV_SUPER_ADMIN` can fetched available role user for: **SUPER_ADMIN** and **ADMIN**.
2. `SUPER_ADMIN` can fetched available role user for: **ADMIN**.

- #### Query Parameter:

| **Query**       | **Description**                                                                                                                                                                                                                                       |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`          | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                 |
| `limit`         | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                              |
| `sortBy`        | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`gu_id`_, _`name`_, _`email`_, _`web_mail`_, _`phone`_, _`createdAt`_, _`updatedAt`_, etc. _`Example: ?sortBy=gu_id`_.          |
| `sortOrder`     | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                         |
| `searchTerm`    | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`gu_id`_, _`email`_, _`name`_, etc. _`Example: ?searchTerm=taufique`_.                                                         |
| `departmentId`  | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId=819638a7-6145-4d9f-bbcd-18ed4c37988b`_.    |
| `designationId` | **(Optional) :** "designationId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "designationId" field. _`Example: ?designationId=b270af88-9815-44b5-8fd7-fa1abb0c1d2e`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Admin data fetched successfully!",
    "meta": {
        "page": 1,
        "limit": 10,
        "total": 1
    },
    "data": [
        {
            "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
            "gu_id": "KAL-23LF002",
            "email": "taufique.hasan@gmail.com",
            "name": "Toufique Hasan",
            "designation": {
                "id": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
                "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Lawyer",
                "identifier": "lawyer",
                "isDeleted": false,
                "createdAt": "2024-07-02T08:05:36.658Z",
                "updatedAt": "2024-07-02T08:05:36.658Z"
            },
            "department": {
                "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Client Service Department",
                "identifier": "client-service",
                "isDeleted": false,
                "createdAt": "2024-07-02T07:46:22.131Z",
                "updatedAt": "2024-07-02T07:46:22.131Z"
            },
            "web_mail": "lawyer-taufique@kausar-and-associates.com",
            "phone": "+8801700000022",
            "gender": "MALE",
            "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/user-profile/KA-1720001314703.png",
            "createdAt": "2024-07-02T08:09:27.168Z",
            "updatedAt": "2024-07-03T10:08:37.591Z"
        },
        ...
    ]
}
```

### (b) Get Single Admin

- #### Endpoint: `/api/v1/admin/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |

##### NOTE:

1. `DEV_SUPER_ADMIN` can fetched available role user for: **SUPER_ADMIN** and **ADMIN**.
2. `SUPER_ADMIN` can fetched available role user for: **ADMIN**.

- #### Response:

```json
{
  "success": true,
  "message": "Toufique Hasan data fetched successfully!",
  "data": {
    "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
    "gu_id": "KAL-23LF002",
    "name": "Toufique Hasan",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
    "email": "taufique.hasan@gmail.com",
    "web_mail": "lawyer-taufique@kausar-and-associates.com",
    "phone": "+8801700000022",
    "gender": "MALE",
    "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
    "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
    "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/user-profile/KA-1720001314703.png",
    "profile_image_changedAt": 1720001317590,
    "bucket_pathname": "kausar-and-associates/user-profile/KA-1720001314703.png",
    "isDeleted": false,
    "createdAt": "2024-07-02T08:09:27.168Z",
    "updatedAt": "2024-07-03T10:08:37.591Z",
    "socialLink": {
      "id": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
      "facebook": "https://facebook_example",
      "twitter": "https://twitter_example",
      "linkedIn": "https://linkedIn_example",
      "instagram": "https://instagram_example",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z"
    },
    "presentAddress": {
      "id": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "permanentAddress": {
      "id": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "designation": {
      "id": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
      "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Lawyer",
      "identifier": "lawyer",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:05:36.658Z",
      "updatedAt": "2024-07-02T08:05:36.658Z"
    },
    "department": {
      "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Client Service Department",
      "identifier": "client-service",
      "isDeleted": false,
      "createdAt": "2024-07-02T07:46:22.131Z",
      "updatedAt": "2024-07-02T07:46:22.131Z"
    }
  }
}
```

### (c) Update a Admin

- #### Endpoint: `/api/v1/admin/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |

- #### Sample Request Body:

```json
{
  "present_address": {
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2"
  },
  "permanent_address": {
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2"
  },
  "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e"
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Toufique Hasan data updated successfully!",
  "data": {
    "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
    "gu_id": "KAL-23LF002",
    "name": "Toufique Hasan",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
    "email": "taufique.hasan@gmail.com",
    "web_mail": "lawyer-taufique@kausar-and-associates.com",
    "phone": "+8801700000022",
    "gender": "MALE",
    "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
    "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
    "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/user-profile/KA-1720001314703.png",
    "profile_image_changedAt": 1720001317590,
    "bucket_pathname": "kausar-and-associates/user-profile/KA-1720001314703.png",
    "isDeleted": false,
    "createdAt": "2024-07-02T08:09:27.168Z",
    "updatedAt": "2024-07-04T04:52:36.057Z"
  }
}
```

### (d) Delete Admin

- #### Endpoint: `/api/v1/admin/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |

- #### Response:

```json
{
  "success": true,
  "message": "Toufique Hasan data deleted successfully!",
  "data": {
    "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
    "gu_id": "KAL-23LF002",
    "name": "Toufique Hasan",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
    "email": "taufique.hasan@gmail.com",
    "web_mail": "lawyer-taufique@kausar-and-associates.com",
    "phone": "+8801700000022",
    "gender": "MALE",
    "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
    "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
    "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/user-profile/KA-1720001314703.png",
    "profile_image_changedAt": 1720001317590,
    "bucket_pathname": "kausar-and-associates/user-profile/KA-1720001314703.png",
    "isDeleted": true,
    "createdAt": "2024-07-02T08:09:27.168Z",
    "updatedAt": "2024-07-04T04:55:37.138Z"
  }
}
```

##

## 1.4 Employee

The reason for employee is when manage employee a dev super admin, super admin or admin user so that the system can verification his data and manage employee data.

### (a) Get All Employee

- #### Endpoint: `/api/v1/employee/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |

- #### Query Parameter:

| **Query**       | **Description**                                                                                                                                                                                                                                       |
| :-------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`          | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                 |
| `limit`         | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                              |
| `sortBy`        | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`gu_id`_, _`name`_, _`email`_, _`web_mail`_, _`phone`_, _`createdAt`_, _`updatedAt`_, etc. _`Example: ?sortBy=gu_id`_.          |
| `sortOrder`     | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                         |
| `searchTerm`    | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`gu_id`_, _`email`_, _`name`_, etc. _`Example: ?searchTerm=pallab`_.                                                           |
| `departmentId`  | **(Optional) :** "departmentId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "departmentId" field. _`Example: ?departmentId=819638a7-6145-4d9f-bbcd-18ed4c37988b`_.    |
| `designationId` | **(Optional) :** "designationId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "designationId" field. _`Example: ?designationId=590bd67c-1c95-435b-b446-b89333e65333`_. |

- #### Response:

```json
{
    "success": true,
    "message": "Employee data fetched successfully!",
    "meta": {
        "page": 1,
        "limit": 10,
        "total": 1
    },
    "data": [
        {
            "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
            "gu_id": "KAL-23LF003",
            "email": "pallab1.kausarassociates@gmail.com",
            "name": "Pallab Emp",
            "department": {
                "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Client Service Department",
                "identifier": "client-service",
                "isDeleted": false,
                "createdAt": "2024-07-02T07:46:22.131Z",
                "updatedAt": "2024-07-02T07:46:22.131Z"
            },
            "designation": {
                "id": "590bd67c-1c95-435b-b446-b89333e65333",
                "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Associate Lawyer",
                "identifier": "associate-lawyer",
                "isDeleted": false,
                "createdAt": "2024-07-02T07:50:10.421Z",
                "updatedAt": "2024-07-02T07:56:49.677Z"
            },
            "web_mail": "pallab@kausarandassociates.com.bd",
            "phone": "+8801700000000",
            "gender": "MALE",
            "isPublished": false,
            "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
            "createdAt": "2024-07-02T08:12:48.046Z",
            "updatedAt": "2024-07-02T08:12:48.046Z"
        },
        ...
    ]
}
```

### (b) Get Single Employee

- #### Endpoint: `/api/v1/employee/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |

- #### Response:

```json
{
  "success": true,
  "message": "Pallab Emp data fetched successfully!",
  "data": {
    "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
    "gu_id": "KAL-23LF003",
    "name": "Pallab Emp",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "590bd67c-1c95-435b-b446-b89333e65333",
    "email": "pallab1.kausarassociates@gmail.com",
    "web_mail": "pallab@kausarandassociates.com.bd",
    "phone": "+8801700000000",
    "gender": "MALE",
    "isPublished": false,
    "presentAddressId": "ebf2e95e-c7f1-4aad-8853-d2f0aed6bd51",
    "permanentAddressId": "78bd9b50-4c24-4b5c-a201-f86c21b463c1",
    "socialLinkId": "318145ae-6463-4866-b2c1-8af90cad2bfb",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-02T08:12:48.046Z",
    "updatedAt": "2024-07-02T08:12:48.046Z",
    "socialLink": {
      "id": "318145ae-6463-4866-b2c1-8af90cad2bfb",
      "facebook": "https://facebook_example",
      "twitter": "https://twitter_example",
      "linkedIn": "https://linkedIn_example",
      "instagram": "https://instagram_example",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:12:48.046Z",
      "updatedAt": "2024-07-02T08:12:48.046Z"
    },
    "presentAddress": {
      "id": "ebf2e95e-c7f1-4aad-8853-d2f0aed6bd51",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:12:48.046Z",
      "updatedAt": "2024-07-02T08:12:48.046Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "permanentAddress": {
      "id": "78bd9b50-4c24-4b5c-a201-f86c21b463c1",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:12:48.046Z",
      "updatedAt": "2024-07-02T08:12:48.046Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "department": {
      "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Client Service Department",
      "identifier": "client-service",
      "isDeleted": false,
      "createdAt": "2024-07-02T07:46:22.131Z",
      "updatedAt": "2024-07-02T07:46:22.131Z"
    },
    "designation": {
      "id": "590bd67c-1c95-435b-b446-b89333e65333",
      "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Associate Lawyer",
      "identifier": "associate-lawyer",
      "isDeleted": false,
      "createdAt": "2024-07-02T07:50:10.421Z",
      "updatedAt": "2024-07-02T07:56:49.677Z"
    }
  }
}
```

### (c) Update a Employee

- #### Endpoint: `/api/v1/employee/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**           |

- #### Sample Request Body:

```json
{
  "present_address": {
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2"
  },
  "permanent_address": {
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Pallab Emp data updated successfully!",
  "data": {
    "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
    "gu_id": "KAL-23LF003",
    "name": "Pallab Emp",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "590bd67c-1c95-435b-b446-b89333e65333",
    "email": "pallab1.kausarassociates@gmail.com",
    "web_mail": "pallab@kausarandassociates.com.bd",
    "phone": "+8801700000000",
    "gender": "MALE",
    "isPublished": false,
    "presentAddressId": "ebf2e95e-c7f1-4aad-8853-d2f0aed6bd51",
    "permanentAddressId": "78bd9b50-4c24-4b5c-a201-f86c21b463c1",
    "socialLinkId": "318145ae-6463-4866-b2c1-8af90cad2bfb",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-02T08:12:48.046Z",
    "updatedAt": "2024-07-02T08:12:48.046Z"
  }
}
```

### (d) Delete Employee

- #### Endpoint: `/api/v1/employee/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**           |

- #### Response:

```json
{
  "success": true,
  "message": "Pallab Emp data deleted successfully!",
  "data": {
    "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
    "gu_id": "KAL-23LF003",
    "name": "Pallab Emp",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "590bd67c-1c95-435b-b446-b89333e65333",
    "email": "pallab1.kausarassociates@gmail.com",
    "web_mail": "pallab@kausarandassociates.com.bd",
    "phone": "+8801700000000",
    "gender": "MALE",
    "isPublished": false,
    "presentAddressId": "ebf2e95e-c7f1-4aad-8853-d2f0aed6bd51",
    "permanentAddressId": "78bd9b50-4c24-4b5c-a201-f86c21b463c1",
    "socialLinkId": "318145ae-6463-4866-b2c1-8af90cad2bfb",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-02T08:12:48.046Z",
    "updatedAt": "2024-07-02T08:12:48.046Z"
  }
}
```

### (e) Employee Publish on website

- #### Endpoint: `/api/v1/change-publish/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |

- #### Response:

```json
{
  "success": true,
  "message": "Pallab Emp publish changed successfully!",
  "data": {
    "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
    "gu_id": "KAL-23LF003",
    "name": "Pallab Emp",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "590bd67c-1c95-435b-b446-b89333e65333",
    "email": "pallab1.kausarassociates@gmail.com",
    "web_mail": "pallab@kausarandassociates.com.bd",
    "phone": "+8801700000000",
    "gender": "MALE",
    "isPublished": true,
    "presentAddressId": "ebf2e95e-c7f1-4aad-8853-d2f0aed6bd51",
    "permanentAddressId": "78bd9b50-4c24-4b5c-a201-f86c21b463c1",
    "socialLinkId": "318145ae-6463-4866-b2c1-8af90cad2bfb",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-02T08:12:48.046Z",
    "updatedAt": "2024-07-04T05:37:32.850Z"
  }
}
```

### (f) Get All Published Employee

- #### Endpoint: `/api/v1/published-team`
- #### Method: `GET`

- #### Response:

```json
{
    "success": true,
    "message": "Team data fetched successfully!",
    "meta": {
        "page": 1,
        "limit": 10,
        "total": 1
    },
    "data": [
        {
            "id": "e29bbd93-4a46-49e8-8fc9-0c094a6acb41",
            "gu_id": "KAL-23LF003",
            "email": "pallab1.kausarassociates@gmail.com",
            "name": "Pallab Emp",
            "department": {
                "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Client Service Department",
                "identifier": "client-service",
                "isDeleted": false,
                "createdAt": "2024-07-02T07:46:22.131Z",
                "updatedAt": "2024-07-02T07:46:22.131Z"
            },
            "designation": {
                "id": "590bd67c-1c95-435b-b446-b89333e65333",
                "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
                "title": "Associate Lawyer",
                "identifier": "associate-lawyer",
                "isDeleted": false,
                "createdAt": "2024-07-02T07:50:10.421Z",
                "updatedAt": "2024-07-02T07:56:49.677Z"
            },
            "socialLink": {
                "id": "318145ae-6463-4866-b2c1-8af90cad2bfb",
                "facebook": "https://facebook_example",
                "twitter": "https://twitter_example",
                "linkedIn": "https://linkedIn_example",
                "instagram": "https://instagram_example",
                "isDeleted": false,
                "createdAt": "2024-07-02T08:12:48.046Z",
                "updatedAt": "2024-07-02T08:12:48.046Z"
            },
            "web_mail": "pallab@kausarandassociates.com.bd",
            "phone": "+8801700000000",
            "gender": "MALE",
            "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png"
        },
        ...
    ]
}
```

##

## 1.5 Client

The reason for client is when manage client a dev super admin, super admin or admin user so that the system can verification his data and manage clients.

### (a) Get All Client

- #### Endpoint: `/api/v1/client/`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |

- #### Query Parameter:

| **Query**      | **Description**                                                                                                                                                                                                                                                                            |
| :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `page`         | **(Optional) :** Specifies the page number for paginated results. Default is 1. _`Example: ?page=2`_.                                                                                                                                                                                      |
| `limit`        | **(Optional):** Sets the number of items per page. Default is 10. _`Example: ?limit=5`._                                                                                                                                                                                                   |
| `sortBy`       | **(Optional) :** Specifies the field by which the results should be sorted. Only applicable to the following fields: _`gu_id`_, _`owner_name`_, _`email`_, _`phone`_, _`createdAt`_, _`updatedAt`_, etc. _`Example: ?sortBy=gu_id`_.                                                       |
| `sortOrder`    | **(Optional) :** Determines the sorting order, either 'asc' (ascending) or 'desc' (descending). _`Example: ?sortOrder=desc`_.                                                                                                                                                              |
| `searchTerm`   | **(Optional) :** Specifies the field by which the results should be fetched. Only applicable to the following fields: _`gu_id`_, _`email`_, _`owner_name`_, _`name_of_entity`_, _`nid`_, _`trade_license`_, _`incorporation`_, _`e_tin`_, _`phone`_, etc. _`Example: ?searchTerm=shamim`_. |
| `clientTypeId` | **(Optional) :** "clientTypeId" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "clientTypeId" field. _`Example: ?clientTypeId=4883e8af-0793-46ff-a2e3-061a366a92cc`_.                                         |
| `gender`       | **(Optional) :** "gender" field is a character sensitive field which must be fully matched then the results should be fetched. Only applicable to the "gender" field. _`Example: ?gender=MALE`_.                                                                                           |

- #### Response:

```json
{
    "success": true,
    "message": "Client data fetched successfully!",
    "meta": {
        "page": 1,
        "limit": 10,
        "total": 1
    },
    "data": [
        {
            "id": "0c630240-9ddc-4c62-b4fe-fed1b4e1fa60",
            "gu_id": "KAL-23LF00003",
            "email": "abc@gmail.com",
            "owner_name": "Shamim Ahmed",
            "name_of_entity": "ABC",
            "clientType": {
                "id": "4883e8af-0793-46ff-a2e3-061a366a92cc",
                "title": "Company",
                "identifier": "company",
                "isDeleted": false,
                "createdAt": "2024-06-29T07:14:04.039Z",
                "updatedAt": "2024-07-03T04:24:27.302Z"
            },
            "phone": "+8801700000010",
            "gender": "MALE",
            "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
            "createdAt": "2024-07-03T07:22:16.910Z",
            "updatedAt": "2024-07-03T07:22:16.910Z"
        },
        ...
    ]
}
```

### (b) Get Single Client

- #### Endpoint: `/api/v1/client/:id`
- #### Method: `GET`

- #### API Key:

| Parameter    | Type     | Description                                     |
| :----------- | :------- | :---------------------------------------------- |
| `auth_token` | `string` | **User Role Permitted :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Permitted :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Permitted :** **`ADMIN`**           |

- #### Response:

```json
{
  "success": true,
  "message": "Toufique Hasan data fetched successfully!",
  "data": {
    "id": "1c51ea30-0975-4ae7-b515-3ad6ecdba70c",
    "gu_id": "KAL-23LF002",
    "name": "Toufique Hasan",
    "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
    "designationId": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
    "email": "taufique.hasan@gmail.com",
    "web_mail": "lawyer-taufique@kausar-and-associates.com",
    "phone": "+8801700000022",
    "gender": "MALE",
    "socialLinkId": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
    "presentAddressId": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
    "permanentAddressId": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/kausar-and-associates/user-profile/KA-1720001314703.png",
    "profile_image_changedAt": 1720001317590,
    "bucket_pathname": "kausar-and-associates/user-profile/KA-1720001314703.png",
    "isDeleted": false,
    "createdAt": "2024-07-02T08:09:27.168Z",
    "updatedAt": "2024-07-03T10:08:37.591Z",
    "socialLink": {
      "id": "2ec20dce-0b3a-4dc3-8347-552d0691c7c1",
      "facebook": "https://facebook_example",
      "twitter": "https://twitter_example",
      "linkedIn": "https://linkedIn_example",
      "instagram": "https://instagram_example",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z"
    },
    "presentAddress": {
      "id": "2c5a05fe-f687-40c4-8b6c-5cc46a08db8c",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "permanentAddress": {
      "id": "6fd70f8d-3969-4a8c-8483-52664e84f18b",
      "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
      "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
      "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
      "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:09:27.168Z",
      "updatedAt": "2024-07-02T08:09:27.168Z",
      "country": {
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
      },
      "division": {
        "id": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:51:26.661Z",
        "updatedAt": "2024-07-02T11:48:10.451Z"
      },
      "district": {
        "id": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
        "name": "Dhaka",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:04.958Z",
        "updatedAt": "2024-06-29T06:53:04.958Z"
      },
      "thana": {
        "id": "dc770feb-e431-4af9-b152-dabefb2bc085",
        "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
        "name": "Uttara (East)",
        "status": "ACTIVATED",
        "isDeleted": false,
        "createdAt": "2024-06-29T06:53:54.480Z",
        "updatedAt": "2024-06-29T06:53:54.480Z"
      }
    },
    "designation": {
      "id": "b270af88-9815-44b5-8fd7-fa1abb0c1d2e",
      "departmentId": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Lawyer",
      "identifier": "lawyer",
      "isDeleted": false,
      "createdAt": "2024-07-02T08:05:36.658Z",
      "updatedAt": "2024-07-02T08:05:36.658Z"
    },
    "department": {
      "id": "819638a7-6145-4d9f-bbcd-18ed4c37988b",
      "title": "Client Service Department",
      "identifier": "client-service",
      "isDeleted": false,
      "createdAt": "2024-07-02T07:46:22.131Z",
      "updatedAt": "2024-07-02T07:46:22.131Z"
    }
  }
}
```

### (c) Update a Client

- #### Endpoint: `/api/v1/client/:id`
- #### Method: `PATCH`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |
| `auth_token` | `string` | **User Role Required :** **`ADMIN`**           |

- #### Sample Request Body:

```json
{
  "present_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  },
  "permanent_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  },
  "register_address": {
    "countryId": "baafa3da-a579-40d0-81be-5157149f5032",
    "divisionId": "7abd2ad6-d5ea-45a3-a4de-d5d98ad72631",
    "districtId": "f781ca5f-cbc8-414e-a5c4-d782d7c936f2",
    "address_line": "House No: 32/C(7th Floor, Flat: 7-E), Road: 02, Sector: 03"
  }
}
```

- #### Response:

```json
{
  "success": true,
  "message": "Shamim Ahmed data updated successfully!",
  "data": {
    "id": "0c630240-9ddc-4c62-b4fe-fed1b4e1fa60",
    "gu_id": "KAL-23LF00003",
    "name_of_entity": "ABC",
    "owner_name": "Shamim Ahmed",
    "father_name": null,
    "mother_name": null,
    "email": "abc@gmail.com",
    "nid": null,
    "trade_license": null,
    "incorporation": null,
    "e_tin": null,
    "e_bin": null,
    "circle": null,
    "zone": null,
    "phone": "+8801700000010",
    "gender": "MALE",
    "clientTypeId": "4883e8af-0793-46ff-a2e3-061a366a92cc",
    "registerAddressId": "dcca61a3-0c6a-4d8f-922c-ff1ffe1613c7",
    "presentAddressId": "e339c5d3-2cc3-4904-b6f4-3be7835675ad",
    "permanentAddressId": "52159296-4f5c-4fc3-811c-e6c970605aaa",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": false,
    "createdAt": "2024-07-03T07:22:16.910Z",
    "updatedAt": "2024-07-04T06:04:37.491Z"
  }
}
```

### (d) Delete Client

- #### Endpoint: `/api/v1/client/:id`
- #### Method: `DELETE`

- #### API Key:

| Parameter    | Type     | Description                                    |
| :----------- | :------- | :--------------------------------------------- |
| `auth_token` | `string` | **User Role Required :** **`DEV_SUPER_ADMIN`** |
| `auth_token` | `string` | **User Role Required :** **`SUPER_ADMIN`**     |

- #### Response:

```json
{
  "success": true,
  "message": "Shamim Ahmed data deleted successfully!",
  "data": {
    "id": "0c630240-9ddc-4c62-b4fe-fed1b4e1fa60",
    "gu_id": "KAL-23LF00003",
    "name_of_entity": "ABC",
    "owner_name": "Shamim Ahmed",
    "father_name": null,
    "mother_name": null,
    "email": "abc@gmail.com",
    "nid": null,
    "trade_license": null,
    "incorporation": null,
    "e_tin": null,
    "e_bin": null,
    "circle": null,
    "zone": null,
    "phone": "+8801700000010",
    "gender": "MALE",
    "clientTypeId": "4883e8af-0793-46ff-a2e3-061a366a92cc",
    "registerAddressId": "dcca61a3-0c6a-4d8f-922c-ff1ffe1613c7",
    "presentAddressId": "e339c5d3-2cc3-4904-b6f4-3be7835675ad",
    "permanentAddressId": "52159296-4f5c-4fc3-811c-e6c970605aaa",
    "profile_image": "https://hotch-potch-2016.s3.us-east-2.amazonaws.com/default/user/Sample_User_Icon.png",
    "profile_image_changedAt": null,
    "bucket_pathname": null,
    "isDeleted": true,
    "createdAt": "2024-07-03T07:22:16.910Z",
    "updatedAt": "2024-07-04T06:12:03.761Z"
  }
}
```

##
