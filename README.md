# aequivia-fix-test

A small static site for testing [Aequivia](https://dashboard.aequivia.com/developers#fix-checks)
fix checks: does a pull request (from a person, Copilot, Claude or any agent) really fix the
accessibility barriers it says it fixes?

The site lives in `site/` and is deployed by Netlify (`netlify.toml`): `main` is the live site, and
every pull request gets its own public preview at the same paths.

The cart page (`site/cart/index.html`) has known barriers on purpose. They are the subject
of the test; please do not fix them outside a pull request that says so.
