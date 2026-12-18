# SUPflix · Responsive catalog study

A static movie, TV and anime catalog. The carousel adjusts the number of visible covers to fit the viewport.

## Terminal

Run these commands from the repository root.

```sh
# Python 3 · Press Ctrl+C to stop the server
python -m http.server 8000 --bind 127.0.0.1 --directory "Netflix Clone/public"
```

## Development notes

Open the [local preview](http://127.0.0.1:8000/index.html). Resize the window from 599 to 600 px and then from 999 to 1,000 px. The breakpoints in `js/owl/setup.js` take the carousel from two covers to three and then five.

If the covers stack vertically, check the Network panel. jQuery must load first, followed by Owl Carousel and the setup script. If the console reports `owl is not defined`, inspect the wheel handler registered after initialization.
