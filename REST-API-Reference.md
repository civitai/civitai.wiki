# Introduction

This article describes how to use the Civitai REST API. We are going to be describing the HTTP method, path, and parameters for every operation. The API will return the response status code, response headers, and a response body.

> This is still in active development and will be updated once more endpoints are made available for the public

## Civitai API v1

### Creators
 - [GET /api/v1/creators](#get-apiv1creators)

### Images
- [GET /api/v1/images](#get-apiv1images)

### Models
 - [GET /api/v1/models](#get-apiv1models)

### Model
 - [GET /api/v1/models/:modelId](#get-apiv1modelsmodelid)

### Model Version
 - [GET /api/v1/model-versions/:modelVersionId](#get-apiv1models-versionsmodelversionid)
 - [GET /api/v1/model-versions/by-hash/:hash](#get-apiv1models-versionsby-hashhash)

### Tags
 - [GET /api/v1/tags](#get-apiv1tags)

### GET /api/v1/creators

#### Endpoint URL

`https://civitai.com/api/v1/creators`

#### Query Parameters

| Name | Type | Description |
|---|---|---|
| limit `(OPTIONAL)` | number | The number of results to be returned per page. This can be a number between 0 and 200. By default, each page will return 20 results. If set to 0, it'll return all the creators |
| page `(OPTIONAL)` | number | The page from which to start fetching creators |
| query `(OPTIONAL)` | string | Search query to filter creators by username |

#### Response Fields

| Name | Type | Description |
|---|---|---|
| username | string | The username of the creator |
| modelCount | number | The amount of models linked to this user |
| link | string | Url to get all models from this user |
| metadata.totalItems | string | The total number of items available |
| metadata.currentPage | string | The the current page you are at |
| metadata.pageSize | string | The the size of the batch |
| metadata.totalPages | string | The total number of pages |
| metadata.nextPage | string | The url to get the next batch of items |
| metadata.prevPage | string | The url to get the previous batch of items |

#### Example

The following example shows a request to get the first 3 model tags from our database:
```sh
curl https://civitai.com/api/v1/creators?limit=3 \
-H "Content-Type: application/json" \
-X GET
```

This would yield the following response:
```json
{
  "items": [
    {
      "username": "Civitai",
      "modelCount": 848,
      "link": "https://civitai.com/api/v1/models?username=Civitai"
    },
    {
      "username": "JustMaier",
      "modelCount": 8,
      "link": "https://civitai.com/api/v1/models?username=JustMaier"
    },
    {
      "username": "maxhulker",
      "modelCount": 2,
      "link": "https://civitai.com/api/v1/models?username=maxhulker"
    }
  ],
  "metadata": {
    "totalItems": 46,
    "currentPage": 1,
    "pageSize": 3,
    "totalPages": 16,
    "nextPage": "https://civitai.com/api/v1/creators?limit=3&page=2"
  }
}
```

### GET /api/v1/images

#### Endpoint URL

`https://civitai.com/api/v1/images`

#### Query Parameters

| Name | Type | Description |
|---|---|---|
| limit `(OPTIONAL)` | number | The number of results to be returned per page. This can be a number between 0 and 200. By default, each page will return 100 results. |
| postId `(OPTIONAL)` | number | The ID of a post to get images from |
| modelId `(OPTIONAL)` | number | The ID of a model to get images from (model gallery) |
| modelVersionId `(OPTIONAL)` | number | The ID of a model version to get images from (model gallery filtered to version) |
| username `(OPTIONAL)` | string | Filter to images from a specific user |
| nsfw `(OPTIONAL)` | boolean | Filter to images that contain mature content flags or not (undefined returns both) |
| sort `(OPTIONAL)` | enum `(Most Reactions, Most Comments, Newest)` | The order in which you wish to sort the results |
| period `(OPTIONAL)`| enum `(AllTime, Year, Month, Week, Day)` | The time frame in which the images will be sorted |
| page `(OPTIONAL)` | number | The page from which to start fetching creators |

#### Response Fields

| Name | Type | Description |
|---|---|---|
| id | number | The id of the image |
| url | string | The url of the image at it's source resolution |
| hash | string | The blurhash of the image |
| width | number | The width of the image |
| height | number | The height of the image |
| nsfw | boolean | If the image has any mature content labels |
| createdAt | date | The date the image was posted |
| postId | number | The ID of the post the image belongs to |
| stats.cryCount | number | The number of cry reactions |
| stats.laughCount | number | The number of laugh reactions |
| stats.likeCount | number | The number of like reactions |
| stats.heartCount | number | The number of heart reactions |
| stats.commentCount | number | The number of comment reactions |
| meta | object | The generation parameters parsed or input for the image |
| username | string | The username of the creator |
| metadata.totalItems | string | The total number of items available |
| metadata.currentPage | string | The the current page you are at |
| metadata.pageSize | string | The the size of the batch |
| metadata.totalPages | string | The total number of pages |
| metadata.nextPage | string | The url to get the next batch of items |
| metadata.prevPage | string | The url to get the previous batch of items |

#### Example

The following example shows a request to get the first image:
```sh
curl https://civitai.com/api/v1/images?limit=1 \
-H "Content-Type: application/json" \
-X GET
```

This would yield the following response:
```json
{
  "items": [
    {
      "id": 469632,
      "url": "https://imagecache.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/cc5caabb-e05f-4976-ff3c-7058598c4e00/width=1024/cc5caabb-e05f-4976-ff3c-7058598c4e00.jpeg",
      "hash": "UKHU@6H?_ND*_3M{t84o^+%MD%xuXSxasAt7",
      "width": 1024,
      "height": 1536,
      "nsfw": false,
      "createdAt": "2023-04-11T15:33:12.500Z",
      "postId": 138779,
      "stats": {
        "cryCount": 0,
        "laughCount": 0,
        "likeCount": 0,
        "dislikeCount": 0,
        "heartCount": 0,
        "commentCount": 0
      },
      "meta": {
        "Size": "512x768",
        "seed": 234871805,
        "Model": "Meina",
        "steps": 35,
        "prompt": "<lora:setsunaTokage_v10:0.6>, green hair, long hair, standing, (ribbed dress), zettai ryouiki, choker, (black eyes), looking at viewer, adjusting hair, hand in own hair, street, grin, sharp teeth, high ponytail, [Style of boku no hero academia]",
        "sampler": "DPM++ SDE Karras",
        "cfgScale": 7,
        "Clip skip": "2",
        "Hires upscale": "2",
        "Hires upscaler": "4x-AnimeSharp",
        "negativePrompt": "(worst quality, low quality, extra digits:1.3), easynegative,",
        "Denoising strength": "0.4"
      },
      "username": "Cooler_Rider"
    }
  ],
  "metadata": {
    "totalItems": 181278,
    "currentPage": 1,
    "pageSize": 1,
    "totalPages": 181278,
    "nextPage": "http://civitai.com/api/v1/images?limit=1&sort=Newest&nsfw=false&page=2"
  }
}
```

### GET /api/v1/models

#### Endpoint URL

`https://civitai.com/api/v1/models`

#### Query Parameters

| Name | Type | Description |
|---|---|---|
| limit `(OPTIONAL)` | number | The number of results to be returned per page. This can be a number between 1 and 200. By default, each page will return 100 results |
| page `(OPTIONAL)` | number | The page from which to start fetching models |
| query `(OPTIONAL)` | string | Search query to filter models by name |
| tag `(OPTIONAL)` | string | Search query to filter models by tag |
| username `(OPTIONAL)` | string | Search query to filter models by user |
| types `(OPTIONAL)` | enum[] `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses)` | The type of model you want to filter with. If none is specified, it will return all types |
| sort `(OPTIONAL)` | enum `(Highest Rated, Most Downloaded, Newest)` | The order in which you wish to sort the results |
| period `(OPTIONAL)`| enum `(AllTime, Year, Month, Week, Day)` | The time frame in which the models will be sorted |
| rating `(OPTIONAL)` | number | The rating you wish to filter the models with. If none is specified, it will return models with any rating |
| favorites `(OPTIONAL)` `(AUTHED)` | boolean | Filter to favorites of the authenticated user (this requires an API token or session cookie) |
| hidden `(OPTIONAL)` `(AUTHED)` | boolean | Filter to hidden models of the authenticated user (this requires an API token or session cookie) |
| primaryFileOnly `(OPTIONAL)` | boolean | Only include the primary file for each model (This will use your preferred format options if you use an API token or session cookie) |
| allowNoCredit `(OPTIONAL)` | boolean | Filter to models that require or don't require crediting the creator |
| allowDerivatives `(OPTIONAL)` | boolean | Filter to models that allow or don't allow creating derivatives |
| allowDifferentLicenses `(OPTIONAL)` | boolean | Filter to models that allow or don't allow derivatives to have a different license |
| allowCommercialUse `(OPTIONAL)` | enum `(None, Image, Rent, Sell)` | Filter to models based on their commercial permissions |

#### Response Fields

| Name | Type | Description |
|---|---|---|
| id | number | The identifier for the model |
| name | string | The name of the model |
| description | string | The description of the model (HTML) |
| type | enum `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses)` | The model type |
| nsfw | boolean | Whether the model is NSFW or not |
| tags | string[] | The tags associated with the model |
| mode | enum `(Archived, TakenDown)` \| null | The mode in which the model is currently on. If `Archived`, files field will be empty. If `TakenDown`, images field will be empty |
| creator.username | string | The name of the creator |
| creator.image | string \| null | The url of the creators avatar |
| stats.downloadCount | number | The number of downloads the model has |
| stats.favoriteCount | number | The number of favorites the model has |
| stats.commentCount | number | The number of comments the model has |
| stats.ratingCount | number | The number of ratings the model has |
| stats.rating | number | The average rating of the model |
| modelVersions.id | number | The identifier for the model version |
| modelVersions.name | string | The name of the model version |
| modelVersions.description| string | The description of the model version (usually a changelog) |
| modelVersions.createdAt | Date | The date in which the version was created |
| modelVersions.downloadUrl | string | The download url to get the model file for this specific version |
| modelVersions.trainedWords | string[] | The words used to trigger the model |
| modelVersions.files.sizeKb | number | The size of the model file |
| modelVersions.files.format | string | The format of the file ('pickle' or 'safetensor') |
| modelVersions.files.pickleScanResult | string | Status of the pickle scan ('Pending', 'Success', 'Danger', 'Error') |
| modelVersions.files.virusScanResult | string | Status of the virus scan ('Pending', 'Success', 'Danger', 'Error') |
| modelVersions.files.scannedAt | Date \| null | The date in which the file was scanned |
| modelVersions.files.primary | boolean \| undefined | If the file is the primary file for the model version |
| modelVersions.images.url | string | The url for the image |
| modelVersions.images.nsfw | string | Whether or not the image is NSFW (note: if the model is NSFW, treat all images on the model as NSFW) |
| modelVersions.images.width | number | The original width of the image |
| modelVersions.images.height | number | The original height of the image |
| modelVersions.images.hash | string | The [blurhash](https://blurha.sh/) of the image |
| modelVersions.images.meta | object \| null | The generation params of the image |
| modelVersions.stats.downloadCount | number | The number of downloads the model has |
| modelVersions.stats.ratingCount | number | The number of ratings the model has |
| modelVersions.stats.rating | number | The average rating of the model |
| metadata.totalItems | string | The total number of items available |
| metadata.currentPage | string | The the current page you are at |
| metadata.pageSize | string | The the size of the batch |
| metadata.totalPages | string | The total number of pages |
| metadata.nextPage | string | The url to get the next batch of items |
| metadata.prevPage | string | The url to get the previous batch of items |

**Note:** The download url uses a `content-disposition` header to set the filename correctly. Be sure to enable that header when fetching the download. For example, with `wget`:
```
wget https://civitai.com/api/download/models/{modelVersionId} --content-disposition
```

#### Example

The following example shows a request to get the first 3 `TextualInversion` models from our database:
```sh
curl https://civitai.com/api/v1/models?limit=3&types=TextualInversion \
-H "Content-Type: application/json" \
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
    "totalItems": 967,
    "currentPage": 1,
    "pageSize": 3,
    "totalPages": 323,
    "nextPage": "https://civitai.com/api/v1/models?limit=3&types=TextualInversion&page=2"
  }
}
```

### GET /api/v1/models/:modelId

#### Endpoint URL

`https://civitai.com/api/v1/models/:modelId`

#### Response Fields

| Name | Type | Description |
|---|---|---|
| id | number | The identifier for the model |
| name | string | The name of the model |
| description | string | The description of the model (HTML) |
| type | enum `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses)` | The model type |
| nsfw | boolean | Whether the model is NSFW or not |
| tags| string[] | The tags associated with the model |
| mode | enum `(Archived, TakenDown)` \| null | The mode in which the model is currently on. If `Archived`, files field will be empty. If `TakenDown`, images field will be empty |
| creator.username | string | The name of the creator |
| creator.image | string \| null | The url of the creators avatar |
| modelVersions.id | number | The identifier for the model version |
| modelVersions.name | string | The name of the model version |
| modelVersions.description| string | The description of the model version (usually a changelog) |
| modelVersions.createdAt | Date | The date in which the version was created |
| modelVersions.downloadUrl | string | The download url to get the model file for this specific version |
| modelVersions.trainedWords | string[] | The words used to trigger the model |
| modelVersions.files.sizeKb | number | The size of the model file |
| modelVersions.files.format | string | The format of the file ('pickle' or 'safetensor') |
| modelVersions.files.pickleScanResult | string | Status of the pickle scan ('Pending', 'Success', 'Danger', 'Error') |
| modelVersions.files.virusScanResult | string | Status of the virus scan ('Pending', 'Success', 'Danger', 'Error') |
| modelVersions.files.scannedAt | Date \| null | The date in which the file was scanned |
| modelVersions.images.url | string | The url for the image |
| modelVersions.images.nsfw | string | Whether or not the image is NSFW (note: if the model is NSFW, treat all images on the model as NSFW) |
| modelVersions.images.width | number | The original width of the image |
| modelVersions.images.height | number | The original height of the image |
| modelVersions.images.hash | string | The [blurhash](https://blurha.sh/) of the image |
| modelVersions.images.meta | object \| null | The generation params of the image |

**Note:** The download url uses a `content-disposition` header to set the filename correctly. Be sure to enable that header when fetching the download. For example, with `wget`:
```
wget https://civitai.com/api/download/models/{modelVersionId} --content-disposition
```

#### Example

The following example shows a request to get the first 3 `TextualInversion` models from our database:
```sh
curl https://civitai.com/api/v1/models/1102 \
-H "Content-Type: application/json" \
-X GET
```

This would yield the following response:
```json
{
  "id": 1102,
  "name": "SynthwavePunk",
  "description": "<p>This is a 50/50 Merge of <a target=\"_blank\" rel=\"ugc\" href=\"https://civitai.com/models/1061\">Synthwave</a> and <a target=\"_blank\" rel=\"ugc\" href=\"https://civitai.com/models/1087\">InkPunk</a> you can use both of their keywords and use prompt weighting to balance between these two cool and complimentary styles.</p><p><strong>I'm on the search for V3!</strong> Check out these <a rel=\"ugc\" href=\"https://civitai.com/models/2856/synthpunk-search\">potential candidates</a> and let me know which you prefer and if either of them are good enough to be the latest version of this model.</p>",
  "type": "Checkpoint",
  "poi": false,
  "nsfw": false,
  "allowNoCredit": true,
  "allowCommercialUse": "Sell",
  "allowDerivatives": true,
  "allowDifferentLicense": true,
  "creator": {
    "username": "justmaier",
    "image": "https://cdn.discordapp.com/avatars/303445765865603073/a_42042dcc2eb7bdd70faeb2270b07e6d9.jpg"
  },
  "tags": [
    "style",
    "punk",
    "synthwave",
    "merge"
  ],
  "modelVersions": [
    {
      "id": 1144,
      "name": "V2",
      "createdAt": "2022-11-30T01:14:36.498Z",
      "updatedAt": "2022-12-23T22:36:26.197Z",
      "trainedWords": [
        "snthwve style",
        "nvinkpunk"
      ],
      "baseModel": "SD 1.5",
      "files": [
        {
          "name": "synthwavepunk_v2.ckpt",
          "id": 196,
          "sizeKB": 2082690.173828125,
          "type": "Model",
          "format": "PickleTensor",
          "pickleScanResult": "Success",
          "pickleScanMessage": "No Pickle imports",
          "virusScanResult": "Success",
          "scannedAt": "2022-12-07T10:52:53.433Z",
          "hashes": {

          },
          "downloadUrl": "http://localhost:3000/api/download/models/1144"
        }
      ],
      "images": [
        {
          "url": "https://imagecache.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/3cabeab1-a1c9-4a02-ac76-3a9ed69a1700/width=450",
          "nsfw": false,
          "width": 512,
          "height": 704,
          "hash": "UGH,Y~2o0Y=@5O||S=ENA7vy4.JC9#B-=|rx",
          "meta": {
            "Size": "512x704",
            "seed": 785137026,
            "steps": 30,
            "prompt": "snthwve style nvinkpunk drunken beautiful woman as delirium from sandman, (hallucinating colorful soap bubbles), by jeremy mann, by sandra chevrier, by dave mckean and richard avedon and maciej kuciara, punk rock, tank girl, high detailed, 8k",
            "sampler": "Euler a",
            "cfgScale": 7,
            "Model hash": "27ea8c02",
            "negativePrompt": "cartoon, 3d, ((disfigured)), ((bad art)), ((deformed)), ((poorly drawn)), ((extra limbs)), ((close up)), ((b&w)), weird colors, blurry"
          }
        }
      ],
      "downloadUrl": "http://localhost:3000/api/download/models/1144"
    }
  ]
}
```

### GET /api/v1/models-versions/:modelVersionId

#### Endpoint URL

`https://civitai.com/api/v1/model-versions/:id`

#### Response Fields

| Name | Type | Description |
|---|---|---|
| id | number | The identifier for the model version |
| name | string | The name of the model version |
| description| string | The description of the model version (usually a changelog) |
| model.name | string | The name of the model |
| model.type | enum `(Checkpoint, TextualInversion, Hypernetwork, AestheticGradient, LORA, Controlnet, Poses)` | The model type |
| model.nsfw | boolean | Whether the model is NSFW or not |
| model.poi | boolean | Whether the model is of a person of interest or not |
| model.mode | enum `(Archived, TakenDown)` \| null | The mode in which the model is currently on. If `Archived`, files field will be empty. If `TakenDown`, images field will be empty |
| modelId | number | The identifier for the model |
| createdAt | Date | The date in which the version was created |
| downloadUrl | string | The download url to get the model file for this specific version |
| trainedWords | string[] | The words used to trigger the model |
| files.sizeKb | number | The size of the model file |
| files.format | string | The format of the file ('pickle' or 'safetensor') |
| files.pickleScanResult | string | Status of the pickle scan ('Pending', 'Success', 'Danger', 'Error') |
| files.virusScanResult | string | Status of the virus scan ('Pending', 'Success', 'Danger', 'Error') |
| files.scannedAt | Date \| null | The date in which the file was scanned |
| stats.downloadCount | number | The number of downloads the model has |
| stats.ratingCount | number | The number of ratings the model has |
| stats.rating | number | The average rating of the model |
| images.url | string | The url for the image |
| images.nsfw | string | Whether or not the image is NSFW (note: if the model is NSFW, treat all images on the model as NSFW) |
| images.width | number | The original width of the image |
| images.height | number | The original height of the image |
| images.hash | string | The [blurhash](https://blurha.sh/) of the image |
| images.meta | object \| null | The generation params of the image |

**Note:** The download url uses a `content-disposition` header to set the filename correctly. Be sure to enable that header when fetching the download. For example, with `wget`:
```
wget https://civitai.com/api/download/models/{modelVersionId} --content-disposition
```

#### Example

The following example shows a request to get a model version from our database:
```sh
curl https://civitai.com/api/v1/modelVersions/1318 \
-H "Content-Type: application/json" \
-X GET
```

This would yield the following response:
```json
{
  "id": 1318,
  "name": "toad",
  "createdAt": "2022-12-08T19:58:49.765Z",
  "updatedAt": "2022-12-08T20:24:50.330Z",
  "trainedWords": [
    "ttdddd"
  ],
  "modelId": 1244,
  "modelName": "froggy style",
  "files": [
    {
      "sizeKB": 2546414.971679688,
      "format": "PickleTensor",
      "pickleScanResult": "Success",
      "pickleScanMessage": "**Detected Pickle imports (3)**\n```\ncollections.OrderedDict\ntorch.HalfStorage\ntorch._utils._rebuild_tensor_v2\n```",
      "virusScanResult": "Success",
      "scannedAt": "2022-12-08T20:15:36.133Z"
    }
  ],
  "images": [
    {
      "url": "https://imagecache.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/c6ed4a9d-ae75-463b-7762-da0455cc5700/width=450",
      "nsfw": false,
      "width": 832,
      "height": 832,
      "hash": "U8Civ__MTeSP?utJ9IDj?^Ek=}RQyEE1-Vr=",
      "meta": null
    },
    {
      "url": "https://imagecache.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/ed1af033-e944-49ae-5957-f516710f8c00/width=450",
      "nsfw": false,
      "width": 1024,
      "height": 1024,
      "hash": "UMECq1DkIoMy_LIVD+Rk-oRjMytRslWBoeoe",
      "meta": null
    }
  ],
  "downloadUrl": "https://civitai.com/api/download/models/1318"
}
```

### GET /api/v1/models-versions/by-hash/:hash

#### Endpoint URL

`https://civitai.com/api/v1/model-versions/by-hash/:hash`

#### Response Fields

[Same as standard model-versions endpoint](#response-fields-3)

**Note:** We support the following hash algorithms: AutoV1, AutoV2, SHA256, CRC32, and Blake3

**Note 2:** We are still in the process of hashing older files, so these results are incomplete

### GET /api/v1/tags

#### Endpoint URL

`https://civitai.com/api/v1/tags`

#### Query Parameters

| Name | Type | Description |
|---|---|---|
| limit `(OPTIONAL)` | number | The number of results to be returned per page. This can be a number between 1 and 200. By default, each page will return 20 results. If set to 0, it'll return all the tags |
| page `(OPTIONAL)` | number | The page from which to start fetching tags |
| query `(OPTIONAL)` | string | Search query to filter tags by name |

#### Response Fields

| Name | Type | Description |
|---|---|---|
| name | string | The name of the tag |
| modelCount | number | The amount of models linked to this tag |
| link | string | Url to get all models from this tag |
| metadata.totalItems | string | The total number of items available |
| metadata.currentPage | string | The the current page you are at |
| metadata.pageSize | string | The the size of the batch |
| metadata.totalPages | string | The total number of pages |
| metadata.nextPage | string | The url to get the next batch of items |
| metadata.prevPage | string | The url to get the previous batch of items |

#### Example

The following example shows a request to get the first 3 model tags from our database:
```sh
curl https://civitai.com/api/v1/tags?limit=3 \
-H "Content-Type: application/json" \
-X GET
```

This would yield the following response:
```json
{
  "items": [
    {
      "name": "Pepe Larraz",
      "modelCount": 1,
      "link": "https://civitai.com/api/v1/models?tag=Pepe Larraz"
    },
    {
      "name": "comic book",
      "modelCount": 7,
      "link": "https://civitai.com/api/v1/models?tag=comic book"
    },
    {
      "name": "style",
      "modelCount": 91,
      "link": "https://civitai.com/api/v1/models?tag=style"
    }
  ],
  "metadata": {
    "totalItems": 200,
    "currentPage": 1,
    "pageSize": 3,
    "totalPages": 67,
    "nextPage": "https://civitai.com/api/v1/tags?limit=3&page=2"
  }
}
```