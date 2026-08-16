# Auth (NextAuth) is not included in scaffold defaults

Standard T3-stack setups commonly default to including NextAuth.js. We decided to omit it entirely from the scaffold, documenting in the README how to add it later.

Auth strategy and provider choice vary significantly per downstream project (and often per client requirement), and an unused auth config is more work to rip out cleanly than to add when actually needed. This is an explicit boundary, not an oversight — a reader expecting the T3 default to include auth should know it was left out on purpose.
