Overview

![image](https://user-images.githubusercontent.com/2028541/57308463-4e497b80-70de-11e9-9556-46967e346dc3.png)

Web API

| Route                               | HTTP Method | Description                   | Resource  |
|----------------------------------------|---------|-------------------------------|-----------|
| /V1/adobe-stock/search/             | POST        | Search for assets             | admin |
| /V1/adobe-stock/preview/save/:mediaId       | POST        | Save preview asset            | admin |
| /V1/adobe-stock/callback/:requestId | POST        | Authorization callback        | anonymous |
| /V1/adobe-stock/license/:mediaId    | POST        | License asset                 | admin |
| /V1/adobe-stock/licensed/save/:mediaId       | POST        | Save licensed asset            | admin |
