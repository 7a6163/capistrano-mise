# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Capistrano plugin that prefixes remote commands with `mise exec --`, so deploys resolve tool versions from the mise config in the release directory. The only runtime dependency is Capistrano ~> 3.0.

## Commands

```sh
bundle install                                            # Gemfile.lock is git-ignored
bundle exec rspec                                         # all specs (also the default rake task)
bundle exec rspec spec/capistrano/mise/commands_spec.rb   # one file
bundle exec rspec spec/capistrano/mise/tasks_spec.rb:122  # one example, by line
bundle exec rspec -e "mise:check"                         # examples matching a description
bundle exec mutant run                                    # mutation testing; fails on any survivor
```

There is no linter.

CI runs rspec across Ruby 3.1–4.0 and mutant on 3.4.

## Architecture

The plugin has two layers that must stay separate:

**`Commands` module** (`lib/capistrano/mise/commands.rb`) — pure-Ruby methods that return shell fragment strings. No Capistrano DSL, no SSHKit, no side effects. This is the only module under mutation testing, and it must stay at 100% kill rate.

**Rake tasks** (`lib/capistrano/tasks/mise.rake`) — the Capistrano integration. Hooks into the deploy lifecycle (`deploy:check` → `mise:check`, `deploy:updating` and, on a rollback, `deploy:reverting` → `mise:install`), reads settings with `fetch`, and delegates shell work to `Commands`. Only loads once `capistrano/deploy` has defined the tasks it hooks, which is why mutant (see `requires` in `.mutant.yml`) loads `Commands` alone.

The separation exists so `Commands` can be loaded and mutated without a Capfile. It uses `extend self` instead of `module_function` so that mutant's mutations reach the methods callers actually use.

## Test setup

`spec_helper.rb` sets up a fake Capistrano environment:

- `RecordingBackend` — an SSHKit backend that captures commands as strings and fails any matching a pattern. Tests assert on the command strings the tasks emit, not on mocked method calls.
- `RecordingOutput` — captures `warn`/`error` messages from inside `on` blocks (must use explicit method definitions because `Kernel#warn` shadows `method_missing`).
- `Capistrano::DSL.extend(Capistrano::DSL)` — makes `.stages` resolve without polluting `Object`.

Each task spec resets `Capistrano::Configuration`, `SSHKit.config`, and re-enables all Rake tasks in `before`.

## Constraints

- `mise.rake` must be required after `capistrano/deploy` — there is a guard that raises if `deploy:check` is not defined yet.
- `mise:map_bins` hooks each stage task (`Capistrano::DSL.stages`), not a deploy task, so stage-level `set` calls are applied before it reads settings.
- `mise:install` hooks `deploy:updating` (not `deploy:updated`) so it runs before `capistrano-bundler`'s hook regardless of require order.
- Config probes in `Commands` spell out the full release path instead of relying on SSHKit's `within`, because SSHKit silently skips `cd` for string commands containing whitespace.
- Tasks read settings outside the `on` block, because inside it `self` is the SSHKit backend.
- Defaults use `set_if_empty`, never `set`: the Capfile is evaluated before `load:defaults`, so `set` would overwrite the user's values.
- `:mise_roles` narrows only `mise:check` and `mise:install`. SSHKit has one command map for all hosts, so the `mise exec` prefix applies everywhere.
- There is deliberately no setting for a tool version. The mise config shipped in the release is the only source of truth.

## Releasing

Update `CHANGELOG.md` (Keep a Changelog), bump `VERSION` in `lib/capistrano/mise/version.rb`, commit, then push a matching `vX.Y.Z` tag. The tag publishes to RubyGems (over OIDC, no stored key), GitHub Packages and GitHub Releases. `release.yml` calls `ci.yml` first and publishes only if it passes. Its publishing job installs no development or test gems, because any gem there could publish; the Rakefile must therefore load without RSpec.
