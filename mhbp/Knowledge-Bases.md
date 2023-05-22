[To table of content](table-of-content)

Knowledge Base is a collection of prompts with expected answers.

Prompts from KB will be used to query API and evaluate quality of LLM based on its answers.


We support two type of definition of KB - git-based and inline.


Git-based KB (i.e. OpenAI's evels repo):
```yaml
version: 1
kb:
  code: openai
  type: openai
  git:
    repo: https://github.com/openai/evals.git
    branch: main
    commit: origin
    kbPaths:
      - evals: evals/registry/evals
        data: evals/registry/data
```

Inline KB:
```yaml
version: 1
kb:
 code: mhbp-sample
 type: mhbp
 inline:
  - p: answer 2+2 with digits only
    a: 4
  - p: answer square root of 9 with only digits
    a: 3
```

Full JSON scheme is here - https://github.com/sergmain/mhbp/blob/main/src/main/resources/schemas/kb-schemas-v1.json

