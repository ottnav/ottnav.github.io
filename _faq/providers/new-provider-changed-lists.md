---
title: "My lists changed after adding a provider"
section: providers
order: 130
legacy: [my-list-of-channels-messed-up-when-i-added-a-new-provider]
summary: "Favorites, hidden channels or renames moved to another provider's channels after adding one: provider order and Change priority."
---

Your changes to channels (favorites, hidden channels, numbers, names, moves to another category) are linked to the
channel's id, and providers often use the same ids. When they do, the provider that comes first keeps your changes.
Providers come in the order of their names (natural order,
so `2` comes before `10`). So if you set up provider `BBB` and then add `AAA`, `AAA` comes first, and its channels take
over the changes you made for `BBB`'s channels.

Changes to categories are stored by the category name, for every provider alike.

## How to avoid it

Keep the provider you have set up first in the order. Before adding a new provider (or right after, then fix the
names), give the existing one the first place: `Settings > Provider`, select the provider, `Rename`,
`Change priority`, `1`. Its name becomes `1 BBB`. Give the new one `2`.

If your changes have already moved, restore the order the same way: they come back to the channels of the provider
that is first again.

More on several providers: [Managing channels of several providers]({% link _faq/providers/multiple-providers.md %}).
