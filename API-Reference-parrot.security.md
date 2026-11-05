# parrot.security

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot/src/parrot/security/__init__.py)

Security utilities for AI-Parrot.

Includes prompt injection detection, query validation, vault credential
utilities relocated from parrot.handlers in FEAT-203, and the shared
command-sanitizer engine relocated from parrot_tools in FEAT-252.

## Alias `AbstractKMSSigner`

Re-exported from [`parrot.security.audit_ledger.AbstractKMSSigner`](ref:parrot.security.audit_ledger).

## Alias `AuditLedger`

Re-exported from [`parrot.security.audit_ledger.AuditLedger`](ref:parrot.security.audit_ledger).

## Alias `AuditLedgerEntry`

Re-exported from [`parrot.security.audit_ledger.AuditLedgerEntry`](ref:parrot.security.audit_ledger).

## Alias `CommandRule`

Re-exported from [`parrot.security.command_sanitizer.CommandRule`](ref:parrot.security.command_sanitizer).

## Alias `CommandSanitizer`

Re-exported from [`parrot.security.command_sanitizer.CommandSanitizer`](ref:parrot.security.command_sanitizer).

## Alias `CommandSecurityError`

Re-exported from [`parrot.security.command_sanitizer.CommandSecurityError`](ref:parrot.security.command_sanitizer).

## Alias `CommandVerdict`

Re-exported from [`parrot.security.command_sanitizer.CommandVerdict`](ref:parrot.security.command_sanitizer).

## Alias `LocalHMACSigner`

Re-exported from [`parrot.security.audit_ledger.LocalHMACSigner`](ref:parrot.security.audit_ledger).

## Alias `OutputScrubber`

Re-exported from [`parrot.security.redaction.OutputScrubber`](ref:parrot.security.redaction).

## Alias `PromptInjectionDetector`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionDetector`](ref:parrot.security.prompt_injection).

## Alias `PromptInjectionException`

Re-exported from [`parrot.security.prompt_injection.PromptInjectionException`](ref:parrot.security.prompt_injection).

## Alias `PythonCodeSanitizer`

Re-exported from [`parrot.security.python_sanitizer.PythonCodeSanitizer`](ref:parrot.security.python_sanitizer).

## Alias `PythonExecutionPolicy`

Re-exported from [`parrot.security.python_sanitizer.PythonExecutionPolicy`](ref:parrot.security.python_sanitizer).

## Alias `QueryLanguage`

Re-exported from [`parrot.security.query_validator.QueryLanguage`](ref:parrot.security.query_validator).

## Alias `QueryValidator`

Re-exported from [`parrot.security.query_validator.QueryValidator`](ref:parrot.security.query_validator).

## Alias `ScrubPolicy`

Re-exported from [`parrot.security.redaction.ScrubPolicy`](ref:parrot.security.redaction).

## Alias `SecurityEventLogger`

Re-exported from [`parrot.security.prompt_injection.SecurityEventLogger`](ref:parrot.security.prompt_injection).

## Alias `SecurityLevel`

Re-exported from [`parrot.security.command_sanitizer.SecurityLevel`](ref:parrot.security.command_sanitizer).

## Alias `SecurityPolicy`

Re-exported from [`parrot.security.command_sanitizer.SecurityPolicy`](ref:parrot.security.command_sanitizer).

## Alias `THREAT_LEVEL_ORDER`

Re-exported from [`parrot.security.prompt_injection.THREAT_LEVEL_ORDER`](ref:parrot.security.prompt_injection).

## Alias `ThreatLevel`

Re-exported from [`parrot.security.prompt_injection.ThreatLevel`](ref:parrot.security.prompt_injection).

## Alias `VAULT_CRED_COLLECTION`

Re-exported from [`parrot.security.vault_utils.VAULT_CRED_COLLECTION`](ref:parrot.security.vault_utils).

## Alias `ValidationResult`

Re-exported from [`parrot.security.command_sanitizer.ValidationResult`](ref:parrot.security.command_sanitizer).

## Alias `data_analysis_profile`

Re-exported from [`parrot.security.python_sanitizer.data_analysis_profile`](ref:parrot.security.python_sanitizer).

## Alias `decrypt_credential`

Re-exported from [`parrot.security.credentials_utils.decrypt_credential`](ref:parrot.security.credentials_utils).

## Alias `delete_vault_credential`

Re-exported from [`parrot.security.vault_utils.delete_vault_credential`](ref:parrot.security.vault_utils).

## Alias `derive_key_fingerprint`

Re-exported from [`parrot.security.audit_ledger.derive_key_fingerprint`](ref:parrot.security.audit_ledger).

## Alias `encrypt_credential`

Re-exported from [`parrot.security.credentials_utils.encrypt_credential`](ref:parrot.security.credentials_utils).

## Alias `general_profile`

Re-exported from [`parrot.security.python_sanitizer.general_profile`](ref:parrot.security.python_sanitizer).

## Alias `get_vault_keyring`

Re-exported from [`parrot.security.vault_utils.get_vault_keyring`](ref:parrot.security.vault_utils).

## Alias `max_threat_level`

Re-exported from [`parrot.security.prompt_injection.max_threat_level`](ref:parrot.security.prompt_injection).

## Alias `oauth2_vault_name`

Re-exported from [`parrot.security.vault_utils.oauth2_vault_name`](ref:parrot.security.vault_utils).

## Alias `reset_vault_keyring`

Re-exported from [`parrot.security.vault_utils.reset_vault_keyring`](ref:parrot.security.vault_utils).

## Alias `retrieve_vault_credential`

Re-exported from [`parrot.security.vault_utils.retrieve_vault_credential`](ref:parrot.security.vault_utils).

## Alias `store_vault_credential`

Re-exported from [`parrot.security.vault_utils.store_vault_credential`](ref:parrot.security.vault_utils).
