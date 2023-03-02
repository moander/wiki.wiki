```js
import { GoogleAuth } from 'google-auth-library'

const baseURL = 'https://api.example.com'

const apiClient = await new GoogleAuth().getIdTokenClient(baseURL)

await apiClient.request({
    baseURL,
    url: '/v1/whoAmI'
})
```