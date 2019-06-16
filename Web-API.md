# Overview

![image](https://user-images.githubusercontent.com/2028541/59567727-42e85900-9069-11e9-9995-717c90e78313.png)

# Web API

| Route                                  | HTTP Method | Request Body |Description        | Resource  |
|----------------------------------------|---------|------------------|------------------|-----------|
| /V1/adobe-stock/search/                | GET    | keywords, filters, sorting, pagination | Search for assets             | admin |
| /V1/adobe-stock/preview/save/:mediaId  | POST    | empty | Save preview asset            | admin |
| /V1/adobe-stock/callback/:requestId    | POST    | tokens and user profile info | Authorization callback        | anonymous |
| /V1/adobe-stock/license/:mediaId       | POST    | empty | Save license asset                 | admin |
| /V1/adobe-stock/asset/get/:mediaId | POST    | version of asset (preview/licensed) | Save licensed asset            | admin |
