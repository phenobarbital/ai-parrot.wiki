# parrot.security

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.3/packages/ai-parrot/src/parrot/security/__init__.py)

Security utilities for AI-Parrot.

Includes prompt injection detection, query validation, vault credential
utilities relocated from parrot.handlers in FEAT-203, and the shared
command-sanitizer engine relocated from parrot_tools in FEAT-252.

## Alias `AbstractKMSSigner`

Re-exported from [`parrot.security.audit_ledger.AbstractKMSSigner`](API-Reference-parrot.security.audit_ledger).

## Alias `AuditLedger`

Re-exported from [`parrot.security.audit_ledger.AuditLedger`](API-Reference-parrot.security.audit_ledger).

## Alias `AuditLedgerEntry`

Re-exported from [`parrot.security.audit_ledger.AuditLedgerEntry`](API-Reference-parrot.security.audit_ledger).

## Alias `CommandRule`

Re-exported from [`parrot.security.command_sanitizer.CommandRule`](API-Reference-parrot.security.command_sanitizer).

## Alias `CommandSanitizer`

Re-exported from [`parrot.security.command_sanitizer.CommandSanitizer`](API-Reference-parrot.security.command_sanitizer).

## Alias `CommandSecurityError`

Re-exported from [`parrot.security.command_sanitizer.CommandSecurityError`](API-Reference-parrot.security.command_sanitizer).

## Alias `CommandVerdict`

Re-exported from [`parrot.security.command_sanitizer.CommandVerdict`](API-Reference-parrot.security.command_sanitizer).

## Alias `LocalHMACSigner`

Re-exported from [`parrot.security.audit_ledger.LocalHMACSigner`](API-Reference-parrot.security.audit_ledger).

## Alias `OutputScrubber`

Re-exported from [`parrot.security.redaction.OutputScrubber`](API-Reference-parrot.security.redaction).

## Alias `PromptInjectionDetector`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionDetector`](API-Reference-parrot.security.prompt_injection).

## Alias `PromptInjectionException`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionException`](API-Reference-parrot.security.prompt_injection).

## Alias `PythonCodeSanitizer`

Re-exported from [`parrot.security.python_sanitizer.PythonCodeSanitizer`](API-Reference-parrot.security.python_sanitizer).

## Alias `PythonExecutionPolicy`

Re-exported from [`parrot.security.python_sanitizer.PythonExecutionPolicy`](API-Reference-parrot.security.python_sanitizer).

## Alias `QueryLanguage`

Re-exported from [`parrot.security.query_validator.QueryLanguage`](API-Reference-parrot.security.query_validator).

## Alias `QueryValidator`

Re-exported from [`parrot.security.query_validator.QueryValidator`](API-Reference-parrot.security.query_validator).

## Alias `ScrubPolicy`

Re-exported from [`parrot.security.redaction.ScrubPolicy`](API-Reference-parrot.security.redaction).

## Alias `SecurityEventLogger`

Re-exported from [`parrot.security.prompt_injection.SecurityEventLogger`](API-Reference-parrot.security.prompt_injection).

## Alias `SecurityLevel`

Re-exported from [`parrot.security.command_sanitizer.SecurityLevel`](API-Reference-parrot.security.command_sanitizer).

## Alias `SecurityPolicy`

Re-exported from [`parrot.security.command_sanitizer.SecurityPolicy`](API-Reference-parrot.security.command_sanitizer).

## Alias `THREAT_LEVEL_ORDER`

Re-exported from [`parrot.security.prompt_injection.THREAT_LEVEL_ORDER`](API-Reference-parrot.security.prompt_injection).

## Alias `ThreatLevel`

Re-exported from [`parrot.security.prompt_injection.ThreatLevel`](API-Reference-parrot.security.prompt_injection).

## Alias `VAULT_CRED_COLLECTION`

Re-exported from [`parrot.security.vault_utils.VAULT_CRED_COLLECTION`](API-Reference-parrot.security.vault_utils).

## Alias `ValidationResult`

Re-exported from [`parrot.security.command_sanitizer.ValidationResult`](API-Reference-parrot.security.command_sanitizer).

## Alias `create_vault_credential`

Re-exported from [`parrot.security.vault_utils.create_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `data_analysis_profile`

Re-exported from [`parrot.security.python_sanitizer.data_analysis_profile`](API-Reference-parrot.security.python_sanitizer).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `derive_key_fingerprint`

Re-exported from [`parrot.security.audit_ledger.derive_key_fingerprint`](API-Reference-parrot.security.audit_ledger).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](API-Reference-parrot.security.credentials_utils).

## Alias `general_profile`

Re-exported from [`parrot.security.python_sanitizer.general_profile`](API-Reference-parrot.security.python_sanitizer).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `list_vault_credentials`

Re-exported from [`parrot.security.vault_utils.list_vault_credentials`](API-Reference-parrot.security.vault_utils).

## Alias `max_threat_level`

Re-exported from [`parrot.security.prompt_injection.max_threat_level`](API-Reference-parrot.security.prompt_injection).

## Alias `oauth2_vault_name`

Re-exported from [`parrot.security.vault_utils.oauth2_vault_name`](API-Reference-parrot.security.vault_utils).

## Alias `reset_vault_keyring`

Re-exported from [`parrot.security.vault_utils.reset_vault_keyring`](API-Reference-parrot.security.vault_utils).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](API-Reference-parrot.security.vault_utils).

## Alias `vault_credential_exists`

Re-exported from [`parrot.security.vault_utils.vault_credential_exists`](API-Reference-parrot.security.vault_utils).
