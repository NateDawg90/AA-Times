# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AA Times ("App Academy Times") is a Rails 5 application that recreates a New York Times-style homepage as a front-end/layout exercise. There is no real backend yet — no models, no database tables beyond Rails defaults, and a single route. The work in this repo is almost entirely in the view layer: ERB partials, SCSS components, and vanilla JS components (dropdown, modal, sidebar).

`docs/copy/*.txt` contains the actual placeholder article/nav copy used in the views, and `docs/screenshots/*` contains target screenshots for each section (masthead, main nav, sections nav/sidebar, search modal, grid, main content) — use these as the visual/content spec when building or adjusting a section.

## Commands

- Install dependencies: `bundle install`
- Run the dev server: `rails server` (Puma, default port 3000)
- Run the full test suite: `rails test` (or `rake test`)
- Run a single test file: `rails test test/controllers/static_pages_controller_test.rb`
- Run a single test by line number: `rails test test/controllers/static_pages_controller_test.rb:6`
- Console: `rails console`
- DB setup (sqlite3, rarely needed since there are no models): `rails db:create db:migrate`

There is no linter (no Rubocop config) and no CI config in this repo.

## Architecture

- **Single route / single page**: `config/routes.rb` only defines `root to: 'static_pages#index'`. `StaticPagesController#index` is empty — the page is built entirely by composing partials in `app/views/static_pages/index.html.erb`.
- **View composition**: `index.html.erb` renders, in order: `shared/main_nav`, `shared/masthead`, `shared/sections_nav`, `shared/search_modal`, `shared/main_content`. Each corresponds to a distinct page region. The layout (`app/views/layouts/application.html.erb`) is minimal — just asset tags plus a Font Awesome CDN link.
- **Partial-to-stylesheet-to-script mapping**: each view partial in `app/views/shared/_*.html.erb` has a matching SCSS file in `app/assets/stylesheets/components/_*.scss` (e.g. `_masthead.html.erb` ↔ `_masthead.scss`). The sidebar/dropdown/modal partials also have matching JS in `app/assets/javascripts/components/*.js`. When changing one of these UI sections, check for and update all three (partial, SCSS, JS) together.
- **SCSS load order**: `app/assets/stylesheets/application.scss` is the manifest — it imports `base/reset`, then `base/colors`/`base/fonts`/`base/layout`, then `base/grid`, then `components/*` (glob). Base files define shared variables/mixins consumed by component files, so changes to colors/fonts/grid belong in `base/`, and section-specific styling belongs in `components/`.
- **JS via asset pipeline (Sprockets), no module bundler**: `app/assets/javascripts/application.js` is the manifest (`//= require` directives, standard Rails 5 default). Component JS files are plain scripts relying on global scope/jQuery (`jquery-rails` gem is included), not ES modules.
- Tests live under `test/` following standard Rails Minitest conventions (`ActionDispatch::IntegrationTest` for controllers), but the only existing test file (`static_pages_controller_test.rb`) is currently empty/commented out.
