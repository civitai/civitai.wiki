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
| tags| string[] | The tags associated with the model |
| modelVersions.id | number | The identifier for the model version |
| modelVersions.name | string | The name of the model version |
| modelVersions.createdAt | Date | The date in which the version was created |
| modelVersions.downloadUrl | string | The download url to get the model file for this specific version |
| modelVersions.trainedWords | string[] | The words used to trigger the model |
| metadata.nextPage | string | The url to get the next batch of models |

**Note:** The download url uses a `content-disposition` header to set the filename correctly. Be sure to enable that header when fetching the download. For example, with `wget`:
```
wget https://civitai.com/api/download/models/{modelId} --content-disposition
```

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
    "items": [
        {
            "id": 64,
            "name": "Redshift Diffusion",
            "type": "Checkpoint",
            "nsfw": false,
            "tags": [
                "render",
                "3d",
                "style"
            ],
            "modelVersions": [
                {
                    "id": 73,
                    "name": "v1",
                    "createdAt": "2022-11-13T02:43:39.839Z",
                    "trainedWords": [
                        "redshift style"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/73"
                }
            ]
        },
        {
            "id": 23,
            "name": "Arcane Diffusion",
            "type": "Checkpoint",
            "nsfw": false,
            "tags": [
                "style",
                "Anime",
                "Arcane",
                "League of Legends ",
                "nitrosocke"
            ],
            "modelVersions": [
                {
                    "id": 23,
                    "name": "V1",
                    "createdAt": "2022-11-04T19:41:24.643Z",
                    "trainedWords": [
                        "arcane style"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/23"
                },
                {
                    "id": 25,
                    "name": "V3",
                    "createdAt": "2022-11-04T19:45:47.336Z",
                    "trainedWords": [
                        "arcane style"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/25"
                },
                {
                    "id": 24,
                    "name": "V2",
                    "createdAt": "2022-11-04T19:42:47.336Z",
                    "trainedWords": [
                        "arcane style"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/24"
                }
            ]
        },
        {
            "id": 1087,
            "name": "Inkpunk Diffusion",
            "type": "Checkpoint",
            "nsfw": false,
            "tags": [
                "style",
                "illustration",
                "Yoji Shinkawa",
                "flcl",
                "gorillaz",
                "punk"
            ],
            "modelVersions": [
                {
                    "id": 1138,
                    "name": "v2",
                    "createdAt": "2022-11-28T20:32:37.237Z",
                    "trainedWords": [
                        "nvinkpunk"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/1138"
                },
                {
                    "id": 1087,
                    "name": "v1",
                    "createdAt": "2022-11-25T16:47:49.287Z",
                    "trainedWords": [
                        "nvinkpunk"
                    ],
                    "downloadUrl": "https://civitai.com/api/download/models/1087"
                }
            ]
        }
    ],
    "metadata": {
        "nextPage": "https://civitai.com/api/v1/models?limit=3&cursor=1070"
    }
}
```