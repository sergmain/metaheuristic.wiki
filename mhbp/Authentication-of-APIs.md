[To table of content](table-of-content)

For defining an authentication of API you need to use yaml-based descriptor.

For OpenAI
```yaml
version: 1
auth:
  code: openai
  type: token
  token:
    place: header
    env: OPENAI_API_KEY
```
> OPENAI_API_KEY is a name of OS environment variable


For authentication of BASIC-based API
```yaml
version: 1
auth:
  code: simple
  type: basic
  basic:
    username: q
    password: '123'
```

Full JSON scheme is here - https://github.com/sergmain/mhbp/blob/main/src/main/resources/schemas/auth-schemas-v1.json

