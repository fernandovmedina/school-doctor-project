# Architecture

Doctor AI is a Next.js app. The model runs in the browser: the X-ray is never
uploaded to a server.

```mermaid
flowchart LR
  subgraph browser["Browser"]
    upload["Choose an X-ray"]
    model["Image model<br/>Teachable Machine, TensorFlow.js"]
    result["Diagnosis and<br/>recommendations"]
  end

  subgraph next["Next.js server"]
    files["Model files<br/>public/models"]
    api["/api/recommendations"]
  end

  auth["Supabase Auth"]
  llm["OpenRouter<br/>gpt-4o-mini"]

  browser -->|sign in| auth
  files -->|loaded once| model
  upload --> model
  model -->|most likely class| result
  model -->|class name only| api
  api --> llm
  llm --> api
  api --> result
```

## Main decisions

- Four classes. The model tells apart COVID, edema, tuberculosis and normal.
  Images are resized to 224 x 224.
- The image stays on the device. Only the name of the predicted class goes
  to the server, to ask for general recommendations.
- The API key stays on the server. The browser calls our route, not
  OpenRouter.

This is a school project. It does not replace a medical diagnosis.
