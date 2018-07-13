Below are the **mandatory** environment variables to set:

| NAME        | VALUE                                        |
|:------------|:---------------------------------------------|
| MONGO_URL   | A MongoDB URI connection string              |
| SECRET      | A secret used to encrypt connector passwords |


Below are the **optional** environment variables to set:

| NAME            | VALUE                                            |
|:----------------|:-------------------------------------------------|
| CLUSTER         | true or false (uses the Node.js 10 clustering    |
| MAILGUN_API_KEY | A Mailgun API key in order to use email services |
| MAILGUN_DOMAIN  | A Mailgun domain in order to use email services  |
