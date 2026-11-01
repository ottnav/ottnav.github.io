---
title: "API for client subaccounts"
section: business
order: 480
legacy: [api-to-manage-client-subaccounts]
summary: "Create, edit and delete client subaccounts with HTTP requests to the account API instead of OttNav Companion."
---

Everything you do with client subaccounts in [OttNav Companion]({% link _faq/about/companion.md %}) can also be done
with HTTP requests, for example from your billing system. The endpoints are under `https://api.ott-nav.com/account/`.

First log in to get a session id (`sessionId` in the reply), then pass it as `session` to the other calls.

## Log in: `login` (`POST`)

- Arguments (form fields): `login`, `pass`
- Returns: a JSON object of your account, including `sessionId` and the subaccounts in `users` (each with its `login`,
  `name` and `slots`)

## Create a subaccount: `addsub` (`GET`)

- Arguments: `session`, `name` (a title to recognize the subaccount by), `slots` (how many device slots to give it)
- Returns: `{"<login>": "<password>"}`, the credentials of the new subaccount to pass to your client

## Delete a subaccount: `rmsubacc` (`GET`)

- Arguments: `session`, `login`
- Returns: the account object, as `login` does

## Change a subaccount: `editsubacc` (`GET`)

- Arguments: `session`, `login`
- Optional arguments, the ones you want to change: `name`, `pwd` (new password), `slots`
- Returns: the account object, as `login` does

How subaccounts work for you and your clients: [Giving Premium to your clients]({% link _faq/business/resellers.md %}).
