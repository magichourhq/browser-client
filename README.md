# Magic Hour Browser Client

[![npm](https://img.shields.io/npm/v/@magichourhq/browser-client)](https://www.npmjs.com/package/@magichourhq/browser-client)

Browser client for the [Magic Hour API](https://docs.magichour.ai), published to npm as `@magichourhq/browser-client`.

It's built for Magic Hour integrations that run in a web page, such as the Canva app, where requests go straight from the browser to the API. It covers what those integrations share:

- Upload an image to use as input.
- Start an image or video generation, with request bodies typed from [`@magichourhq/api-types`](https://github.com/magichourhq/api-types).
- Wait for the generation to finish, then download the result.
- Turn API failures into errors with the API's error `code` and message. Errors never include the API key, and storage errors never include signed URLs.
- Give apps that translate their UI a catalog of every error message, with stable IDs.

```sh
npm install @magichourhq/browser-client
```

> [!WARNING]
> Anyone using the page can read the API key. Use the key of the person using your app, never a shared key.

Run this in a local browser app that supports TypeScript and top-level `await`. Enter [your API key](https://magichour.ai/developer?tab=api-keys) and click **Generate one image** to spend credits. The console shows the project ID and download size.

```ts
import { MagicHourClient } from "@magichourhq/browser-client";

const apiKey = await new Promise<string>((resolve) => {
  const input = document.createElement("input");
  input.type = "password";
  input.placeholder = "Your Magic Hour API key";
  const button = document.createElement("button");
  button.textContent = "Generate one image (uses credits)";
  button.onclick = () => {
    const key = input.value.trim();
    if (!key) return;
    input.remove();
    button.remove();
    resolve(key);
  };
  document.body.append(input, button);
});

const client = new MagicHourClient({ apiKey });
const id = await client.create("ai-image-generator", {
  image_count: 1,
  style: { prompt: "A red apple on a white table" },
});
console.log("Image project", id);
const project = await client.wait(id, "image");
const bytes = await client.download(project.downloads[0].url);
console.log("Downloaded bytes", bytes.length);
```

The client never retries a request that starts a paid generation. If that request fails and the API did not clearly reject it, the error says the generation may have started, so check the account before trying again.

When the API returns `insufficient_credits`, `MagicHourError` exposes `creditShortfall`, `creditsAvailable`, `creditsRequired`, `model`, `resolution`, and `nextAction` when the response includes them. Send `model` and `resolution` back when you retry to keep the price in `creditsRequired`.

Supported browsers: Chrome 66, Edge 79, Firefox 60, Safari 12.1, iOS Safari 12.2, Samsung Internet 9, Opera 53, and later versions.
