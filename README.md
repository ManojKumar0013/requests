# Requests · Python HTTP client

<img src="docs/_static/requests-sidebar.png" alt="Requests project logo" width="170">

This repository is Manoj Kumar’s fork of **Requests**, the Python HTTP library maintained upstream by the Python Software Foundation and its contributors. Use it to read the implementation, run the tests or develop a contribution.

[Upstream project](https://github.com/psf/requests) · [Official documentation](https://requests.readthedocs.io/) · [Package on PyPI](https://pypi.org/project/requests/)

## Make a request

With Python **3.10 or later**, install the published package using `python -m pip install requests`.

```python
import requests

response = requests.get(
    "https://httpbin.org/get",
    params={"project": "requests"},
    timeout=10,
)
response.raise_for_status()
print(response.json()["args"])
```

The example sends a query parameter and prints the echoed JSON object. Use a timeout so a stalled connection does not leave the caller waiting indefinitely.

## Choose the right entry point

![HTTP request flow through a session and transport adapter to a response](docs/images/guide.png)

| Need | Start with |
| --- | --- |
| One request with query parameters | `requests.get(url, params=..., timeout=...)` |
| Send a JSON body | `requests.post(url, json=..., timeout=...)` |
| Reuse cookies and connections | A `requests.Session()` context manager |
| Download incrementally | `stream=True` and `response.iter_content()` |

## Develop from this checkout

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m pytest tests
```

The development requirements install the checkout in editable mode and include the test dependencies. The example activation command is for a POSIX shell. If Git rejects an old upstream commit timestamp during cloning, see [the upstream note](https://github.com/psf/requests/issues/2690).

[Public API](src/requests/api.py) · [Sessions](src/requests/sessions.py) · [Quickstart](docs/user/quickstart.rst) · [Advanced use](docs/user/advanced.rst) · [License](LICENSE) · [Notices](NOTICE)
