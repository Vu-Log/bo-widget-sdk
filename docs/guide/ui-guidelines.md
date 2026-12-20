---
description: UI best practices for a BO widget - theme, locale, feedback with notify, loading and error states, navigation, accessibility, secrets, cleanup.
---

# UI guidelines

A widget is a page of the BO. These practices keep it consistent with the BO and robust when the BO changes around it.

## Follow the BO theme

Use the BO palette and typography, read with `getTheme()` and updated on `themeChanged`. Support the light and dark `mode`. See [Layout and isolation](./layout-and-isolation#follow-the-bo-theme).

## Follow the locale

Read the locale with `getContext()` and follow `localeChanged`: the user can switch it while the widget is open.

```ts
const { locale, timezone, currency } = await bo.getContext();
render(locale);
bo.on('localeChanged', ({ locale }) => render(locale));
```

`locale` is `language_COUNTRY` with an underscore (`en_GB`, `fr_FR`), not a BCP 47 tag. `Intl` refuses it as is: replace the underscore first.

```ts
const tag = (locale ?? 'en_GB').replace('_', '-'); // 'en-GB'
new Intl.DateTimeFormat(tag, { timeZone: timezone ?? undefined }).format(date);
new Intl.NumberFormat(tag, { style: 'currency', currency: currency ?? 'EUR' }).format(amount);
```

To pick your own translations, try the exact locale, then its language (`locale.split('_')[0]`), then a default.

`locale`, `timezone` and `currency` can be `null`: have a fallback.

Labels of the manifest (`menu.label`, `settings[].label`) are records keyed by language (`en`, `fr`) or by exact BO locale (`fr_FR`). For the menu entry, the BO takes the exact locale, then its language, then `en`: give one per language your users use.

## Feedback

Show the result of an action with the BO snackbar rather than a custom toast or `alert`:

```ts
await bo.notify({ message: 'Report exported', severity: 'success' });
```

`severity` is `success`, `info` (default), `warning` or `error`. The widget needs the `notify` permission. An empty message rejects with `INVALID_PAYLOAD`.

## Loading and error states

Every request is async: show a loading state until the initial state is read, and an error state when a request fails.

The BO only sees the errors thrown synchronously when it inserts the element. **Show the others in the widget**: a failed `connect`, a rejected request, an API error. Every template has a `role="alert"` area for this. A widget that stays blank on an error is hard to support.

Ignore the errors of a widget being removed: `reason: 'disposed'`, or `DISCONNECTED` after your own `disconnect()`.

## Navigation

Move the BO with `navigate`, never with `window.location` or `history`:

```ts
await bo.navigate({ path: '/app/vehicles' }); // a BO route under the current fleet
await bo.navigate({ path: 'details/1' }); // relative to the widget's view
```

The widget needs the `navigate` permission. An external URL rejects with `INVALID_PAYLOAD`. For sub-routes of the widget, use `getContext().basename` as the base of your router and follow `routeChanged`. With React, `useBoRouter()` gives `basename`, `location` and `navigate`.

### Sub-routes

The BO shows the widget on its view and on every sub-route of it. A Web Component shares the BO page URL, so a widget with several screens can keep them in it: a deep link or a reload opens the same screen. Give `basename` to your router:

```tsx
import { useMemo } from 'react';
import { useBoRouter } from '@vulog/bo-widget-react';
import { createBrowserRouter, RouterProvider } from 'react-router';

const Routes = () => {
  const { basename } = useBoRouter();
  const router = useMemo(() => createBrowserRouter(routes, { basename }), [basename]);
  return <RouterProvider router={router} />;
};
```

Move between the screens of the widget with the router itself (`Link`, `router.navigate`): the router does not see `navigate` of the BO, which changes the URL without telling it. Keep `navigate` for the routes of the BO (`/app/vehicles`). `navigate({ path: 'details/1' })` still resolves under `basename`, and the BO then pushes `routeChanged` with the full path.

In an iframe, the widget page has its own URL, which stays the same: no request gives the BO route, and a reload opens the first screen. Route from `routeChanged` (`location` of `useBoRouter()`, `null` until the first one), with a memory router, not from the iframe URL.

In dev, the fake BO uses `/__bo-widget` as `basename`, the path of its page, and serves its sub-routes on reload. Keep that default: with another `dev.context.basename`, the page URL is outside it and the router matches nothing (the dev server and the fake BO warn).

## Accessibility

- Use semantic elements (`header`, `main`, `button`, `label`) and the components of your UI library, which handle focus and keyboard.
- Give errors `role="alert"`, so that screen readers announce them.
- Keep dialogs inside the shadow root, so that focus stays in them. With MUI, use 7.3.6 or later.
- Respect the BO theme contrast in both modes.

## In BO V2

[BO V2](./back-office-v2) gives the widget its design tokens as CSS variables on the document root, which inherit through the shadow root, and writes the display preferences of the user on its element. The rules that keep a widget consistent with it:

- **Spacing and densities.** The user chooses a density, `comfort` (rows of 44 px, controls of 34 px) or `compact` (32 and 30), written as `data-density` on the element of the widget. Read the sizes from the variables of the document root (`--row-height`, `--control-height`, `--page-x`, `--page-y`, `--font-size-ui`…) rather than numbers, so that the widget follows the preference without code. The page margins follow the density and the width.
- **44 px touch targets.** With `(pointer: coarse)`, every target has at least 44 px, whatever the density (`--tap-size` is 44 px), and text inputs are at 16 px so that iOS does not zoom.
- **Light and dark.** The user chooses light, dark or system; the host sets the `dark` class and the `color-scheme` on the document root, and the tokens take their dark values. Check every screen in both modes, and keep the contrast of the audit: 4.5:1 for a text, 3:1 for what shows a state (a field outline, a focus ring).
- **Accessibility.** Keep the focus visible: never remove an outline without replacing it (the `--ring` token is the one of the host). Give every field a label, and every error `role="alert"` so that screen readers announce it; use `aria-live` for what changes without a reload. Keep the keyboard shortcuts of the host free (Ctrl/⌘+K, `/`, `?`, the keys of a list): see [The BO V2 back office](./back-office-v2#keyboard-shortcuts-of-the-host).

## No secrets in the bundle

The widget bundle is public. Never put a secret, an API key or a token in the code, in `widget.config.ts` or in a setting. A setting that needs a secret belongs to your backend. `.env.local` holds your development values and is never committed.

Set texts with `textContent` or your framework's binding, never `innerHTML` with data of the BO or of an API.

## Clean up

When the widget is removed, release everything it holds:

- call `bo.disconnect()`;
- remove the listeners added with `on` (the function it returns), timers and observers;
- abort pending `authFetch` calls with an `AbortSignal`;
- unmount the framework root.

`connectedCallback` can run again when the element is moved: reuse `this.shadowRoot`, and expect `disconnectedCallback` to run before `connect()` resolves. The templates show how in each framework: see [Examples](../examples/react-mui).
