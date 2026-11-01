---
title: "Managing channels of several providers"
section: providers
order: 120
legacy: [having-multiple-providers-how-to-manage-channels]
summary: "Several active providers: fold duplicate channels, merge or split categories, quick provider switch, provider order."
---

Several providers can be active at the same time with premium. Their channels then go into one list. Here is how to keep it tidy.

## A setup that suits most people

1. **Hide what you do not watch**: categories and channels you do not need (the category or channel menu, or
   `Settings > Extended settings > Manage channels`).
2. **Merge categories of the same kind**: by default categories with the same name are merged ("Sports" of provider A
   and "Sports" of provider B become one). Move channels between categories so that, for example, all sports channels
   are in one.
3. **Fold duplicates**: `Settings > Lists settings > Channels > Fold duplicate channels to a single element` (premium).
   Channels with the same name, ignoring quality suffixes like `HD` or `FHD`, become one entry with several sources.

When a folded channel fails to play, the app switches to the next source by itself. To choose a source by hand, open
the channel menu (press and hold OK, or a long tap) and choose `Switch to another media source`; the app remembers
your choice.

## Options for folding duplicates

In `Settings > Lists settings > Channels > Fold duplicate channels to a single element`:

- `What to consider when merging`: by name within one category (the default, so put the duplicates into the same
  category), by name across all categories, or by the TV guide id (`tvg-id`).
- `Preferred name suffixes to be used when folding list of channels`: for example `FHD,HD` to make those sources the
  first choice.
- `Do not switch to a different source on error automatically.`

Without folding, which of two equal channels comes first depends on the sort order and the order of providers (below).

## Categories of different providers

`Settings > Lists settings > Categories > Categories from different providers`:

- `Merge categories if name matches` (default),
- `Prepend category with provider name` ("Provider A - Sports"),
- `Append provider name to category name` ("Sports - Provider A").

To see which provider a channel is from: `Settings > Lists settings > Channels > Show provider name in channel name
when using multiple providers`.

## Quick provider switch {#quick-switch}

`Switch provider` shows the channels of one provider, of several (`Mark manually`) or of all (`All active providers`).
When several providers are active (premium), it is on the home screen, among the categories of the channel list, in the
media library and in the quick actions. There you can also turn
on `Keep favorite channels shown from all providers`. The button itself is controlled by
`Settings > Extended settings > Show quick switch between active providers` (`Expert mode`).

## The order of providers {#provider-order}

Providers are ordered by name, and that order is their priority: with the sort mode `order from provider playlist`
(`Settings > Lists settings > Select sort order > Sort channels by`), the channels of the first provider come first.
To change the order, rename a provider or give it a number: `Settings > Provider`, select the provider, `Rename`,
`Change priority`. The name then starts with that number (`1 My provider`).

The order matters for your changes too: [My lists changed after adding a provider]({% link _faq/providers/new-provider-changed-lists.md %}).

## Your own categories

Tags make categories of your own without moving channels out of the provider's ones:
[My own categories (tags)]({% link _faq/providers/tags.md %}).
