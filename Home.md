# Wikilink (externallinks) wiki

Wikilink's documentation now lives in the repository, next to the code it
describes, so the two stay in sync. This wiki is kept as signposts to those
locations.

## In the repository

* [App structure](https://github.com/WikipediaLibrary/externallinks/blob/master/docs/app-structure.md): the Program / Organisation / Collection / URLPattern model
* [Data tracking](https://github.com/WikipediaLibrary/externallinks/blob/master/docs/data-tracking.md): how link events and username lists are collected
* [README](https://github.com/WikipediaLibrary/externallinks/blob/master/README.md): local development, example data, running tests
* [Developer and maintainer notes](https://github.com/WikipediaLibrary/externallinks/blob/master/DEVELOPERS.md): deployment model, testing on a throwaway VM, backup and restore

## Deployment

Wikilink deploys with the CloudVPS Compose Deploy toolkit (rootless docker
compose). See the [Moderator Tools Cloud VPS docs](https://www.mediawiki.org/wiki/Moderator_Tools/Development/Cloud_VPS)
for the team playbook, and the [toolkit repository](https://gitlab.wikimedia.org/repos/modtools/cloudvps-compose-deploy).

Issues are tracked on [Phabricator](https://phabricator.wikimedia.org/tag/wikilink-tool/).
