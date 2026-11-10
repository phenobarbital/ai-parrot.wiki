# parrot.handlers.studio._base

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.3/packages/ai-parrot-server/src/parrot/handlers/studio/_base/__init__.py)

Studio shared base view — session/ownership/PBAC helpers (FEAT-467 TASK-2511).

``StudioBaseView`` is the common ancestor for every ``handlers/studio/*``
view. It intentionally carries NO endpoint behavior — only the plumbing
every Studio handler needs: session/user resolution, ownership
enforcement (with admin/superuser bypass), traversal-safe path
resolution, and fail-open PBAC checks under the ``astudio:<area>``
resource namespace (spec §2 — PBAC ids namespaced ``astudio:<area>``,
superuser/admin bypasses ownership, fail-open when no PDP is configured).

It is a package since the oversize-module split (owner decision D1): the view
class lives here; the PBAC and storage/access helper groups are mixins in
``_pbac.py`` / ``_storage.py`` and the slug/path helpers + ``StudioUser`` in
``_helpers.py``. Every name importable from the old ``_base.py`` is re-exported.

## Alias `AUTH_SESSION_OBJECT`

Re-exported from [`parrot.handlers.studio._base._helpers.AUTH_SESSION_OBJECT`](API-Reference-parrot.handlers.studio._base._helpers).

## Alias `STUDIO_SLUG_RE`

Re-exported from [`parrot.handlers.studio._base._helpers.STUDIO_SLUG_RE`](API-Reference-parrot.handlers.studio._base._helpers).

## Alias `SUPERUSER_GROUP`

Re-exported from [`parrot.handlers.studio._base._helpers.SUPERUSER_GROUP`](API-Reference-parrot.handlers.studio._base._helpers).

## Class `StudioBaseView`

Shared base for every ``/api/v1/astudio/*`` handler.

Subclasses are expected to be decorated ``@is_authenticated()`` +
``@user_session()`` at the class definition site (pattern:
``CredentialsHandler`` credentials.py:69-71, ``VectorStoreHandler``
handler.py:35-37) — this base class does NOT apply those decorators
itself so concrete handlers control (and make visible) their own auth
requirements.

Unlike ``AbstractModel``-based views, plain ``BaseView`` subclasses do
NOT get ``self._session`` populated automatically (that only happens
for ``AbstractModel`` — see ``navigator/views/abstract.py:395-397``,
and the equivalent gotcha documented at
``handlers/comm_center.py:670-676``). Every helper below resolves the
session explicitly via ``await self.session()``.

## Alias `StudioUser`

Re-exported from [`parrot.handlers.studio._base._helpers.StudioUser`](API-Reference-parrot.handlers.studio._base._helpers).

## Alias `is_valid_slug`

Re-exported from [`parrot.handlers.studio._base._helpers.is_valid_slug`](API-Reference-parrot.handlers.studio._base._helpers).

## Alias `resolve_safe_path`

Re-exported from [`parrot.handlers.studio._base._helpers.resolve_safe_path`](API-Reference-parrot.handlers.studio._base._helpers).
