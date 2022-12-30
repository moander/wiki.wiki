```sh
poetry add python-dotenv
```

```py
import os

from dotenv import load_dotenv

load_dotenv(os.path.join(os.path.dirname(__file__), os.getenv("DOTENV_CONFIG_PATH", ".env")))
```
