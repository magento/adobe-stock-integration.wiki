## Branch naming strategy

| Branch Name             | Purpose                                                      |
|-------------------------|--------------------------------------------------------------|
| {version}-develop       | Development branch - the pull request should be created towards develop branches |
| {version}-master       | Stable branch. Updated from develop branch regulary in sync with Magento mainline   |
| {version}-release    | Release branch, includes versions in composer.json, corresponds to published package  |
| {version}-alpha{number} | Alpha release branch corresponds to alpha packages         |
| {version}-beta{number}  | Beta release branch corresponds to beta packages                |

## Branches list

| Magento Version | Development branch | Release branch |
|-----------------|--------------------|----------------|
| 2.3.4           | 1.0.0-develop      | 1.0.0          |
| 2.3.5           | 1.0.1-develop      | 1.0.1          |
| 2.3.6           | 1.0.2-develop      | 1.0.2          |
| 2.3.7           | 1.0.3-develop      | 1.0.3          |
| 2.3.x           | 1.0-develop        | N/A            |
| 2.4.0           | 2.0.0-develop      | 2.0.0          |
| 2.4.1           | 2.1.0-develop      | 2.1.0          |
| 2.4.2           | 2.1.1-develop      | 2.1.1          |
| 2.4.x           | develop            | N/A            |
| 2.5.0           | future-develop     | N/A            |