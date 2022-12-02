```sh
pnpm init
pnpm add @google-cloud/vision
```

```js
async function quickstart() {
    const { inspect } = require('util')
    const vision = require('@google-cloud/vision');

    const client = new vision.ImageAnnotatorClient();

    const image = 'https://storage.googleapis.com/wmpdev-public/duozink/ai-weight-test/red_786_blur.jpg'

    const [result] = await client.textDetection(image);

    console.log(inspect(result, false, 100, true))
}

quickstart().catch(console.error)
```