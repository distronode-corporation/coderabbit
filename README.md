# coderabbit

Organization-wide settings for the [CodeRabbit](https://www.coderabbit.ai) AI code reviewer.

CodeRabbit applies `.coderabbit.yaml` here to every repository it reviews in this organization
that has no `.coderabbit.yaml` of its own. A repository's own `.coderabbit.yaml` overrides this
file for that repository: by default it replaces these settings entirely, and it inherits the
fields it leaves out only when it sets `inheritance: true`. Change the shared settings here.

Schema: https://coderabbit.ai/integrations/schema.v2.json
