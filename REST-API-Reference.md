# Introduction

This article describes how to use the Civitai REST API. We are going to be describing the HTTP method, path, and parameters for every operation. The API will return the response status code, response headers, and a response body.

> This is still in active development and will be updated once more endpoints are made available for the public

## Civitai API v1

### Models
 - [GET /api/v1/models]()


### GET /api/v1/models

#### Endpoint URL

`https://civitai.com/api/v1/models`

#### Query Parameters

| Name | Type | Description |
|---|---|---|
| limit `(OPTIONAL)` | number | The number of results to be returned per page. This can be a number between 1 and 200. By default, each page will return 100 results |
| cursor `(OPTIONAL)` | number | The index from which to start fetching models |
| cursor `(OPTIONAL)` | number | The index from which to start fetching models |
| query `(OPTIONAL)` | string | Search query to filter models by name |
| tag `(OPTIONAL)` | string | Search query to filter models by tag |
| username `(OPTIONAL)` | string | Search query to filter models by user |
| types `(OPTIONAL)` | enum `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient)` | The type of model you want to filter with. If none is specified, it will return all types |
| sort `(OPTIONAL)` | enum `(Highest Rated, Most Downloaded, Newest)` | The order in which you wish to sort the results |
| period `(OPTIONAL)`| enum `(AllTime, Year, Month, Week, Day)` | The time frame in which the models will be sorted |
| rating `(OPTIONAL)` | number | The rating you wish to filter the models with. If none is specified, it will return models with any rating |

#### Response Fields

| Name | Type | Description |
|---|---|---|
| id | number | The identifier for the model |
| name | string | The name of the model |
| type | enum `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient)` | The model type |
| nsfw | boolean | Whether the model is NSFW or not |
| modelVersions.id | number | The identifier for the model version |
| modelVersions.name | string | The name of the model version |
| modelVersions.createdAt | Date | The date in which the version was created |
| modelVersions.downloadUrl | string | The download url to get the model file for this specific version |
| metadata.nextPage | string | The url to get the next batch of models |

#### Example

The following example shows a request to get the first 3 `Textual Inversion` models from our database:
```sh
curl https://civitai.com/api/v1/models?limit=3&type=TextualInversion
-H "Content-Type: application/json"
-X GET
```

This would yield the following response:
```json
{
   "items":[
      {
         "id":1028,
         "name":"cancer_style",
         "type":"TextualInversion",
         "nsfw":false,
         "modelVersions":[
            {
               "id":963,
               "name":"learned embeds",
               "createdAt":"2022-11-17T03:15:16.421Z",
               "downloadUrl":"http://localhost:3000/api/download/models/963"
            }
         ]
      },
      {
         "id":822,
         "name":"sam-yang",
         "type":"TextualInversion",
         "nsfw":false,
         "modelVersions":[
            {
               "id":838,
               "name":"learned embeds",
               "createdAt":"2022-11-17T03:01:29.261Z",
               "downloadUrl":"http://localhost:3000/api/download/models/838"
            }
         ]
      },
      {
         "id":932,
         "name":"anime-background-style-v2",
         "type":"TextualInversion",
         "nsfw":false,
         "modelVersions":[
            {
               "id":914,
               "name":"learned embeds",
               "createdAt":"2022-11-17T03:06:36.449Z",
               "downloadUrl":"http://localhost:3000/api/download/models/914"
            }
         ]
      }
   ],
   "metadata":{
      "nextPage":"http://localhost:3000/api/v1/models?limit=3&types=TextualInversion&sort=Highest%20Rated&cursor=837"
   }
}
```