## Milestone: Alpha 1
::Key feature: Have a MVP, working setup::
* Create Vue Components for all Field Types #132
* Make Backend multilingual #136
* Make Setcontent work #41
* Make Taxonomies work #164
* Make Relations work #163
* Add unit testing scaffolding #168
* improve DX #152

## Milestone: Alpha 2
* Make Widgets and Snippets #135 (more places for them than it was in v3)
* Make Users and Permissions #138
* Set up Translation workflow #167 (translatable content) [maybe with an extension?]
* good event system
* more elastic relations between content types (multiple relations to same content type but with different names or at least multiple sortable and limitable)
* make "setcontent" less magical
* make "Content" less magical #182

## Milestone: Alpha 3
* Make "Extensions" work
* Make "Preview" work (Content, Relations etc. must be the same, but without content ID)
* visual menu editor [maybe with an extension?]
* editor roles / ACL (also with visual editor) [maybe with an extension?]
* SEO urls / metadata for pages, listings [maybe with an extension?]
* SEO urls (without contenttype in it) [maybe with an extension?]

## Milestone: Beta 1
* Frontend: Template base-2019 "Traditional" #40
* Make `composer create-project` installable
* prebuilt docker image / with docker-compose.yml
* Ability to configure project with .env variables (with type casting)
* Optimisation: Caching #162

## Milestone: Beta 2
::Key Feature: Headless Frontend::
* Make frontend API work #161
* Frontend: Template base-2019 "Headless" #39

## Milestone: Beta 3
::Key Feature: Configurable admin::
* Re-integrate Flysystem (for S3, etc) #160 [maybe with an extension?]
* replaceable admin theme (with docs how to overwrite any part of it)
* fully configurable admin menu
* frontend admin toolbar

## Milestone: Stable release 4.0
::Key Feature: Stable release::
* Update documentation for v4. (coverage at least 90%) #159
* tests coverage at least 80%, both unit and functional
* possibility for automatic updates (like in Wordpress)
* semantic versioning rules

## Milestone: Release 4.1
::Key Feature: Hierarchical content::
* any new feature should come with Tests, Docs and BC Break notes
* hierarchical content https://github.com/bolt/bolt/pull/7227

## Milestone: Release 4.2
::Key Feature: Content versioning::
* versionable content [maybe with an extension?]
* inline editor [maybe with an extension?]

## Milestone: Release 4.3
::Key Feature: Headless backend::
* REST/GraphQL API endpoints = frontend and backend fully operable via API (i.e. for mobile app)
* auth with JWT / OAuth / custom

## Milestone: Release 4.4
::Key Feature: Community::
* frontend users
* User profiles
* comment system
* comments moderation