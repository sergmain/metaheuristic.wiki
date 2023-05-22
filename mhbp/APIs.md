[To table of content](table-of-content)

For defining an API, which will be used as an end-point for LLM, yaml-based descriptor need to be used.

For POST-based API (i.e OpenAI):
```yaml
version: 2
code: openai-provider:1.0
scheme:
  auth:
    code: openai
  request:
    type: post
    uri: https://api.openai.com/v1/completions
    prompt:
      place: text
      replace: $prompt$
      text: |+
        {
          "model": "text-davinci-003",
          "prompt": "$prompt$",
          "temperature": 0.9,
          "max_tokens": 150,
          "top_p": 1,
          "frequency_penalty": 0,
          "presence_penalty": 0.6,
          "stop": [" Human:", " AI:"]
        }
  response:
    type: json
    path: $['choices'][0]['message']['content']
```
> !!! The value of field /scheme/auth/code must be the same as in your /auth/code authentication definition. 

> In this example field 'text' contains json which will be send as body of POST request. \
> Response is in json format. Actual value of response is defined with json-path. \
> You can find more info about json-path here - https://goessner.net/articles/JsonPath/



For testing purpose any API end-point can be used. Only one requirement is to use GET or POST based API.
MHBP has built-in a stub API for such testing. It can be accessed at http://localhost:8080/rest/v1/provider/simple/stub/question

For GET-based API:
```yaml
version: 2
code: simple-provider-localhost:1.0
scheme:
  auth:
    code: simple
  request:
    type: get
    uri: http://localhost:8080/rest/v1/provider/simple/stub/question
    prompt:
      place: uri
      param: q
  response:
    type: text
```
> Response is in plain text, no additional transformation will be done.


Full JSON scheme is here - https://github.com/sergmain/mhbp/blob/main/src/main/resources/schemas/api-schemas-v2.json

