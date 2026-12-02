# OpenMinion 0.1 — design notes from building one agent

Written while building Evidence Scout (a single-tool agent that turns a URL into a dated evidence note).
Everything below is something I hit, not something I read about.

## 1. The default session is stateful, and nothing says so

`Agent(...)` without a `session_id` reuses a session, and the brain layer carries state across runs. The
practical effect: a run that ends in a refusal makes the *next* run more likely to refuse, with the same
prompt and the same page text. Pinning `session_id="evidence-scout"` fixed it immediately and reproducibly.

**Suggestion:** either make the default stateless, or make the state visible (`agent.session`), and document
that a session is a conversation rather than a request.

## 2. A refusal poisons the session with no way to reset it

The message ("Missing live-data evidence for a freshness-sensitive answer") is not actionable: it does not
say which sentence triggered it or what evidence would satisfy it. There is no `agent.reset()` and no way to
ask the classifier *why*.

**Suggestion:** return the trigger (the phrase or the claim) and offer a one-call reset.

## 3. `no_proxy` is parsed as a glob and breaks httpx

With `no_proxy` containing `::1`, the SDK's httpx client fails with `InvalidURL: Invalid port: ':1]'`, which
surfaces as a generic provider error. Running with `env -u no_proxy` works.

**Suggestion:** parse the environment with a proper matcher, and include the offending URL in the error.

## 4. Tool permission scopes are under-documented

`@tool(min_scope="READ_ONLY", idempotent=True)` is the safe default, but the docs do not say what happens
when a tool touches the filesystem or the network, or how a scope violation is surfaced to the model. In a
system that runs a model's decisions, that is the part a builder needs to understand most.

**Suggestion:** a table of scopes × side effects, plus one example of a violation and the error the model sees.

## 5. Diagnostics are thin where they matter

When a run fails, the useful information (the tool result that was rejected, the model's raw output, the
classifier's decision) is not in the exception. I ended up logging around the SDK to see what happened.

**Suggestion:** a `verbose` flag that attaches the last tool result and the last model message to raised errors.

## What I would keep

The shape of the API is right: one `Agent`, a list of tools, `agent.run(text) -> result.text`. For a small
agent that does one thing well, it is about as short as it can be. The problems above are all about *state*
and *observability*, which is exactly where a "0.1" should be honest.
