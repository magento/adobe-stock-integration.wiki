Overview

![image](https://user-images.githubusercontent.com/2028541/57308463-4e497b80-70de-11e9-9556-46967e346dc3.png)

Web API

| Route                                  | HTTP Method | Request Body |Description        | Resource  |
|----------------------------------------|---------|------------------|------------------|-----------|
| /V1/adobe-stock/search/                | POST    | keywords, filters, sorting, pagination | Search for assets             | admin |
| /V1/adobe-stock/preview/save/:mediaId  | POST    | empty | Save preview asset            | admin |
| /V1/adobe-stock/callback/:requestId    | POST    | tokens and user profile info | Authorization callback        | anonymous |
| /V1/adobe-stock/license/:mediaId       | POST    | empty | Save license asset                 | admin |
| /V1/adobe-stock/asset/get/:mediaId | POST    | version of asset (preview/licensed) | Save licensed asset            | admin |
