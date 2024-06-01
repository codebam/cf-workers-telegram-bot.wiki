# Getting started

1. Create a repository using the [template repo](https://github.com/codebam/cwtb-consumer).

2. Add your token

```sh
npx wrangler secret put TOKEN
```

3. Configure the webhook `https://your-worker.username.workers.dev/SECRET_TELEGRAM_API_TOKEN?command=set`