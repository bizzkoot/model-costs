# model-costs

Pricing-aware model picker for **pi** (https://pi.dev). The built-in `/model`
selector does not show pricing — this extension adds a model picker that shows
the real cost of each model before you switch.

## Features

- **`/model-cost [query]`** — model picker with:
  - per-1M-token input/output cost
  - context window and max output tokens
  - cache read/write rates and pricing tiers
  - reasoning support and modality (text / text+image)
  - **`ctrl+s` set default model** — select the highlighted model and persist it
    as the global default in `~/.pi/agent/settings.json` (matching `/model`);
    the active default is marked with `· default`
  - **`ctrl+o` cost sorting** — cycle through default, input ↑↓, output ↑↓
    and total (input + output) ↑↓; the active mode is shown in the footer
    and persisted globally across sessions
  - same flow as `/model`: arrows to navigate, type to fuzzy-filter, `Tab`
    toggles all/scoped (when scoped models are configured), `Enter` selects,
    `Esc` cancels
- **Footer status** — pricing of the currently active model in the footer
  (on by default; disable in `settings.json` via `"modelCosts": { "showStatus": false }`
  in `~/.pi/agent/settings.json` globally or `.pi/settings.json` per project, where
  project settings override global).

> **Shortcut change note (after `v1.1.1`):** Cost-sort cycling moved from
> `ctrl+s` to `ctrl+o` so `ctrl+s` matches `/model` (`app.models.save` — save
> selected model as default) instead of binding the same shortcut to different
> actions across `/model` and `/model-cost`.

In default order the current model is marked with a ✓ and sorted to the top;
cost sorts rank models purely by price (ties broken by provider/id).

![model-cost picker](images/model-cost.png)

## Install

> Fork of
> [MaurizioFaeddaDev/model-costs](https://github.com/MaurizioFaeddaDev/model-costs)
> — adds global sort persistence, `n/a` unknown-pricing handling, `ctrl+s`
> default-model selection, and `ctrl+o` cost sorting.

```bash
# from this fork
pi install git:github.com/bizzkoot/model-costs

# update this fork later
pi update git:github.com/bizzkoot/model-costs

# or, to try without installing:
pi -e git:github.com/bizzkoot/model-costs
```

> Only interactive (`tui`) mode supports the custom picker. In print/RPC mode
> the command notifies you that it is unavailable.

## Usage

```bash
/model-cost              # browse all models
/model-cost claude       # fuzzy-filter by provider/id/name
/model-cost $0.00        # fuzzy-filter by cost
```

`/model-cost` extends the built-in `/model` selector; the actual model switch
still goes through pi's normal `setModel` path, so API keys are resolved the
same way.

> **Good to know about `ctrl+s` (default model):** When you set a default
> model in `/model-cost`, it saves right away and will be used in `/model-cost`
> and any new `pi` session. The built-in `/model` picker, however, only reads
> the saved default when `pi` starts (or after `/reload`), so it will still
> show the old `· default` label until then. Setting the default in `/model`
> shows up in `/model-cost` right away.

## License

MIT
