Welcome to the marketplace wiki!
# Configuration

The following table lists the configurable parameters of the MaxAI Agents chart and their default values.

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `global.aws.images.backend.registry` | The Docker registry for the backend image | `709825985650.dkr.ecr.us-east-1.amazonaws.com/zs-personalize-ai` |
| `global.aws.images.backend.image` | The name of the backend Docker image | `maxai-agent-backend` |
| `global.aws.images.backend.tag` | The tag of the backend Docker image | `2.1.22` |
| `global.aws.images.backend.pullPolicy` | The pull policy for the backend Docker image | `Always` |
| `global.aws.images.ui.registry` | The Docker registry for the UI image | `709825985650.dkr.ecr.us-east-1.amazonaws.com/zs-personalize-ai` |
| `global.aws.images.ui.image` | The name of the UI Docker image | `maxai-agents-ui` |
| `global.aws.images.ui.tag` | The tag of the UI Docker image | `v1` |
| `global.aws.images.ui.pullPolicy` | The pull policy for the UI Docker image | `Always` |
| `global.aws.images.maxaiparser.registry` | The Docker registry for the parser image | `709825985650.dkr.ecr.us-east-1.amazonaws.com/zs-personalize-ai` |
| `global.aws.images.maxaiparser.image` | The name of the parser Docker image | `maxai-agent-parser` |
| `global.aws.images.maxaiparser.tag` | The tag of the parser Docker image | `1.0.0` |
| `global.aws.images.maxaiparser.pullPolicy` | The pull policy for the parser Docker image | `IfNotPresent` |
