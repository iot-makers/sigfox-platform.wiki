Below are the **mandatory** environment variables you have to set:

| NAME        | VALUE                                        |
|:------------|:---------------------------------------------|
| MONGO_URL   | A MongoDB URI connection string              |
| SECRET      | A secret used to encrypt connector passwords |


Below are the **optional** environment variables you can set:

| NAME            | VALUE                                            |
|:----------------|:-------------------------------------------------|
| CLUSTER         | true or false (uses the Node.js 10 clustering)   |
| MAILGUN_API_KEY | A Mailgun API key in order to use email services |
| MAILGUN_DOMAIN  | A Mailgun domain in order to use email services  |
| HERE_APP_ID     | A Here application ID                            |
| HERE_APP_CODE   | A Here application code                          |
