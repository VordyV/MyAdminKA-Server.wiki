# Base URL


| URL | Description |
|-----|-------------|
| /api |  |


# APIs

## POST /auth/register

Register

Create a new user. Returns an empty result with code 200


### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Request Body

[RegisterItem](#registeritem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /auth/stress

Stress





### Responses

#### 200


Successful Response








## POST /auth/login

Login



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Request Body

[LoginItem](#loginitem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## GET /auth/users/me

User Info



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## DELETE /auth/users/me

User Delete



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /auth/users/me/changename

Change User Name



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Request Body

[UserMeChangeNameItem](#usermechangenameitem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /auth/users/me/changeemail

Change User Email



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Request Body

[UserMeChangeEmailItem](#usermechangeemailitem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /auth/users/me/changepassword

Change User Password



### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| user-agent |  | True |  |


### Request Body

[ChangePasswordItem](#changepassworditem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







## POST /auth/refresh

Refresh

Refresh endpoint that creates a new access token using a refresh token.




### Request Body

[RefreshTokenItem](#refreshtokenitem)







### Responses

#### 200


Successful Response








#### 422


Validation Error


[HTTPValidationError](#httpvalidationerror)







# Components



## ChangePasswordItem



| Field | Type | Description |
|-------|------|-------------|
| password | string |  |
| new_password | string |  |


## HTTPValidationError



| Field | Type | Description |
|-------|------|-------------|
| detail | array |  |


## LoginItem



| Field | Type | Description |
|-------|------|-------------|
| name | string |  |
| password | string |  |


## RefreshTokenItem



| Field | Type | Description |
|-------|------|-------------|
| refresh_token | string |  |


## RegisterItem



| Field | Type | Description |
|-------|------|-------------|
| name | string |  |
| email | string |  |
| password | string |  |


## UserMeChangeEmailItem



| Field | Type | Description |
|-------|------|-------------|
| email | string |  |


## UserMeChangeNameItem



| Field | Type | Description |
|-------|------|-------------|
| name | string |  |


## ValidationError



| Field | Type | Description |
|-------|------|-------------|
| loc | array |  |
| msg | string |  |
| type | string |  |
