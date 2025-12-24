# Zed Issue 42323

Currently the Django debugger is not working as expected on Zed. Issue related to
[#42323](https://github.com/zed-industries/zed/issues/42323).

## Requirements

- Zed
- UV

## Installation

```bash
uv sync
```

## How to reproduce

```bash
source .venv/bin/activate
```

1. Open a Django project in Zed.
2. Set a breakpoint in a Django view index under sample_app/views.py.
3. Run the Django server in debug (CTRL+F5).
4. Trigger the view in the browser.
5. Observe that the breakpoint is hit.
6. Uncomment the print("Hello World")

## Expected behavior

The debugger should continue with the Django reload, not hanging and print the
"Hello world" in the terminal. Compare with the command `python manage.py runserver`.

## Actual behavior

The debugger hangs on the reload, having to manually trigger the reload of the
debugger each time.
