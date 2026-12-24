# A server-evaluated key is for ONE user

This is absolute and applies to every FeatureHub SDK, spec, document, test and example:

- With a server-evaluated API key, one config / connection / provider is for ONE user. It must NEVER, under any
  circumstances, be used for more than one user.
- Every other user gets a NEW config / connection / provider. When someone else signs in, close the old one and
  create a new one. Never change the context to another user.
- The one user may change their own context (their plan or country, say). They then have to WAIT for the new results.
- A server handling many users uses a client-evaluated key.

Never design for, test, document, or describe a bug as, two users sharing a server-evaluated provider: it is
forbidden, not an edge case. Examples of a context change must be one user whose own attributes change, never
"ling" changing to "orm". Follow this in what you tell other sessions and agents too.
The spec is `providers.context_change.single_context.one_user` in `featurehub-sdk-docs/specs/featurehub-protocol.yaml`.
