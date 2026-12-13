# Rive loading animation

Working examples of a **Rive loading animation** on the web: a character plays `loading` while a request runs, then `happy` or `sad` when it finishes. Also a loading button with a tiny character inside, a full page preloader, and a poster image so the box is never empty while the `.riv` file downloads.

**[Live demo](https://charmotion.github.io/rive-loading-animation/)** · plain HTML, no build step · `@rive-app/canvas` 2.59

<img src="docs/screenshot.png" width="640" alt="Rive loading animation demo: a fox character looks sad after a failed request, an owl inside a Saved button looks happy">

## Quick answer

```js
const r = new rive.Rive({
  src: "characters/kiko.riv",
  canvas: document.getElementById("canvas"),
  stateMachine: "CharacterViewModelMachine",
  autoBind: true,
  autoplay: true,
  onLoad: () => r.resizeDrawingSurfaceToCanvas(),
});
const setMood = (n) => { const p = r.viewModelInstance?.number("mood"); if (p) p.value = n; };

async function loadData() {
  setMood(5);                                  // loading
  try {
    const res = await fetch("/api/items");
    if (!res.ok) throw new Error(res.status);
    setMood(1);                                // happy
    return await res.json();
  } catch (err) {
    setMood(4);                                // sad
    throw err;
  } finally {
    setTimeout(() => setMood(0), 2500);        // back to idle
  }
}
```

The animation is chosen by one number on the file's view model. Your code only changes that number when the app's state changes.

## Run it

```bash
git clone https://github.com/charmotion/rive-loading-animation
cd rive-loading-animation
npx serve .
```

Open the printed URL. A `.riv` file will not load from `file://`, so use any local web server.

## Examples

| File | Shows |
|---|---|
| [`index.html`](index.html) | All three loaders on one page (the live demo) |
| [`examples/01-fetch-loader.html`](examples/01-fetch-loader.html) | `withLoader(promise)`: loading while it runs, happy or sad when it settles |
| [`examples/02-page-preloader.html`](examples/02-page-preloader.html) | Full page preloader that waits for the `load` event, stays at least 600 ms, fades out and calls `cleanup()` |
| [`examples/03-loading-button.html`](examples/03-loading-button.html) | A 40 px character inside a button, `aria-busy` while sending, accents turned off at small size |
| [`examples/04-no-blank-flash.html`](examples/04-no-blank-flash.html) | Poster image until `onLoad`, `<link rel="preload">` for the `.riv`, `prefers-reduced-motion` keeps the still |

## Questions this repo answers

### How do I make a loading animation with Rive?

Put a state for "loading" in the file's state machine and switch to it from code while you wait. These characters use one number, `mood`: 5 is loading. Set it before the request starts and set it to something else when it ends. The same file then covers the waiting, the success and the error, so you do not need a separate spinner.

### How do I show the result after loading, success or error?

Switch the same number again in `try` / `catch`: `mood = 1` (happy) when the request worked, `mood = 4` (sad) when it failed, then back to `0` (idle) after a couple of seconds in `finally`. [`01-fetch-loader.html`](examples/01-fetch-loader.html) wraps this in a `withLoader(promise)` helper you can put around any `fetch()`.

### How do I show a Rive animation until the page has loaded?

Put the canvas in a fixed overlay, start Rive right away, and hide the overlay on `window`'s `load` event. Keep it visible for a minimum time (600 ms here) so it does not flash on fast connections, and call `r.cleanup()` after the fade to free the canvas. Add `<link rel="preload" href="your.riv" as="fetch" crossorigin>` so the file starts downloading before the script runs. See [`02-page-preloader.html`](examples/02-page-preloader.html).

### Why is my Rive canvas empty for a moment before it plays?

The runtime and the `.riv` file are still downloading. Give the canvas a background image (a still frame of the same character) and remove it in `onLoad`. If the file fails to load, `onLoadError` fires and the poster simply stays. Each character in [free-rive-mascots](https://github.com/charmotion/free-rive-mascots) ships posters for every mood.

### How do I put a small Rive animation inside a button?

A canvas inside the button, drawn at about 3 times its CSS size (`width="120"` for 40 px) so it stays sharp, and `resizeDrawingSurfaceToCanvas()` in `onLoad`. Set `aria-busy="true"` and `disabled` while the action runs. At small sizes, turn off extras with the boolean `accents` property.

### Can the animation show real progress, like 0 to 100%?

Not with these character files: `loading` is a loop, not a progress bar. For real progress, add a number property (for example `progress`) to the view model in the Rive editor, bind it to the animation, and set `r.viewModelInstance.number("progress").value` as bytes arrive.

### What about users who turn off animations?

Check `matchMedia("(prefers-reduced-motion: reduce)")` and keep the still poster instead of starting Rive, as in [`04-no-blank-flash.html`](examples/04-no-blank-flash.html).

## The characters

Kiko (fox), Owly (owl) and Gummo come from [free-rive-mascots](https://github.com/charmotion/free-rive-mascots). Every file has the same contract, so you can swap one for another without code changes.

| `mood` | Animation | | `mood` | Animation |
|:---:|---|---|:---:|---|
| 0 | idle | | 5 | loading |
| 1 | happy | | 6 | listening |
| 2 | wave | | 7 | talking |
| 3 | thinking | | 8 | sleeping |
| 4 | sad | | 9 | attention |

- View model `Character`: number `mood`, boolean `accents`
- State machines: `CharacterViewModelMachine` (Data Binding), `CharacterStateMachine` (inputs `mood`, `accents`), `LaunchStateMachine` (plays an intro once, then idles)

## More examples

- [rive-data-binding-example](https://github.com/charmotion/rive-data-binding-example): Data Binding in plain JavaScript
- [react-rive-state-machine-example](https://github.com/charmotion/react-rive-state-machine-example): the same characters driven by React state
- [nextjs-rive-animation-example](https://github.com/charmotion/nextjs-rive-animation-example): Rive in the Next.js App Router
- [animated-ai-chatbot-avatar](https://github.com/charmotion/animated-ai-chatbot-avatar): a chat avatar that listens, thinks and talks
- [jetpack-compose-rive-example](https://github.com/charmotion/jetpack-compose-rive-example): Android and Jetpack Compose
- [swiftui-mascot-example](https://github.com/charmotion/swiftui-mascot-example): SwiftUI and Xcode
- Rive docs: [Web runtime](https://rive.app/docs/runtimes/web/web-js) and [Data Binding](https://rive.app/docs/runtimes/data-binding)

## License

Code: MIT ([LICENSE](LICENSE)). Characters (`characters/*.riv`, `posters/*`): CC BY 4.0 ([LICENSE-CHARACTERS](LICENSE-CHARACTERS)). Credit them as "Mascot by Charmotion (charmotion.app)".

---

Want your own character like these? They were made with [Charmotion](https://charmotion.app), which turns one character image into a Rive file with this view model, the state machines, web code and videos. Not affiliated with Rive.
