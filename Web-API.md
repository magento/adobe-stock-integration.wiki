Web API

| Route                               | HTTP Method | Description                   | Resource  |
|-------------------------------------|-------------|-------------------------------|-----------|
| /V1/adobe-stock/save/:mediaId       | POST        | Save preview asset            | admin |
| /V1/adobe-stock/license/:mediaId    | POST        | License asset                 | admin |
| /V1/adobe-stock/search/             | POST        | Search for assets             | admin |
| /V1/adobe-stock/callback/:requestId | POST        | Authorization callback        | admin |
| /V1/adobe-stock/check/:mediaId      | POST        | Check if mediaId was licensed | admin |