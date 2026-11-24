# Listing a plugin

Phosphor's Marketplace lists the official plugins, then the ones linked on the wiki page [Plugins](Plugins). To list
yours, put it on GitHub, `phosphor-plugin.json` and the script it names, and add a line to that page. Anyone the
repository lets edit its wiki can add one.

## The line

The line is a link, in one of two forms:

- `https://github.com/<owner>/<repo>`: the manifest is at the top of the repository's default branch.
- `https://github.com/<owner>/<repo>/tree/<branch>/<path>`: the manifest is in that folder of that branch. The branch
  is one part of the address, so a branch with a `/` in its name can't be used.

Each part of the address is letters, digits, `.`, `_` and `-`. A `.git` at the end of the repository's name is left
off, and so is anything after a `#` or a `?`, so a link copied from the browser works. Words around the link don't
matter: every link of either form on the page is a listing, in page order, and anything else on the page is ignored.
The same repository and folder twice is one listing.

## What's checked

When the list is built, each listing's manifest is read from the head of its branch, as Phosphor reads one when it
installs it ([docs/plugins.md, Writing a plugin](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#writing-a-plugin)),
and the script it names is fetched. A listing is left out when:

- its manifest isn't there (a wrong path, a private or deleted repository), or Phosphor refuses it;
- the script the manifest names isn't there;
- the manifest is over 64 KB or the script over 1 MB;
- its id starts `phosphor.`, kept for the official plugins;
- a listing before it has the same id: the official plugins come first, then the wiki's in page order.

The list is built by the copy of Phosphor it's served with, so a manifest that names a plugin API level higher than that
copy's is left out until a release that has the level. A listing that can't be reached for a while (GitHub not
answering, say) keeps the entry it had.

The list keeps the commit it read and a hash of each file. Phosphor installs from the Marketplace only those files at
that commit: if a file has changed since, the install is refused until the list is built again. Nothing in that is a
review. The list never looks inside the script.

## When the list changes

phosphor.work's list is built again when the wiki is edited, once a day, and with each release. next.phosphor.work's is
built with each change to Phosphor itself. Each build takes the head of your branch as it is then, so a push shows after
the next build.

- **An update**: raise `version` in the manifest. The Marketplace offers an Update only for a higher version than the
  one a person has; a changed file at the same version isn't one. What a new version has to leave alone so people's
  drawings don't change is in
  [docs/plugins.md, A new version of a plugin](https://github.com/jejacks0n/phosphor/blob/main/docs/plugins.md#a-new-version-of-a-plugin).
- **Taking it off**: remove your line. At the next build the plugin leaves the Marketplace. People who installed it keep
  it, and their Plugins dialog says it's no longer listed.
- **Moving it**: change the line to the new address. The id stays the plugin's, so people keep it; their Marketplace
  card says **Replace** rather than **Update**, since it now comes from somewhere else.
