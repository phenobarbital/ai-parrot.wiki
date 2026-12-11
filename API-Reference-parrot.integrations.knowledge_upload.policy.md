# parrot.integrations.knowledge_upload.policy

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-integrations/src/parrot/integrations/knowledge_upload/policy.py)

Authorization policy: username OR group allow-list, deny by default.

## Alias `EmployeeProfile`

Re-exported from [`parrot.auth.userinfo.EmployeeProfile`](API-Reference-parrot.auth.userinfo).

## Class `UploadPolicy`

Username-or-group allow-list; deny by default.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `allowed_usernames` | `Iterable[str]` |  |  |
| `allowed_groups` | `Iterable[str]` |  |  |

### Method `UploadPolicy.is_allowed`

Return whether the profile matches either configured allow-list.

`is_allowed(profile: EmployeeProfile | None) -> bool`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `profile` | `EmployeeProfile \| None` |  |  |

Returns: `bool`

## Alias `UploaderIdentity`

Re-exported from [`parrot.integrations.knowledge_upload.models.UploaderIdentity`](API-Reference-parrot.integrations.knowledge_upload.models).

## Alias `UserInfoService`

Re-exported from [`parrot.auth.userinfo.UserInfoService`](API-Reference-parrot.auth.userinfo).

## Attribute `logger`

## Function `resolve_profile`

Resolve a navigator id first, then fall back to an email address.

`resolve_profile(identity: UploaderIdentity, userinfo: UserInfoService) -> EmployeeProfile | None`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `identity` | `UploaderIdentity` |  |  |
| `userinfo` | `UserInfoService` |  |  |

Returns: `EmployeeProfile | None`
