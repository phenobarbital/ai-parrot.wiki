# parrot.interfaces.file

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/interfaces/file/__init__.py)

File manager interfaces — re-exported from navigator.utils.file.

This module is a backward-compat shim. The single source of truth
is navigator.utils.file (navigator-api >= 3.0.3). New code SHOULD
import directly from navigator.utils.file; existing code that
uses parrot.interfaces.file continues to work via this shim.

Lazy re-exports:  S3FileManager, GCSFileManager, SharePointFileManager,
                  OneDriveFileManager, GoogleDriveFileManager — loaded on first
                  access via __getattr__ so importing this package does not pull in
                  aioboto3, google-cloud-storage, msgraph, or aiogoogle.

## Alias `FileManagerInterface`

Re-exported from `navigator.utils.file.FileManagerInterface`.

## Alias `FileMetadata`

Re-exported from `navigator.utils.file.FileMetadata`.

## Alias `LocalFileManager`

Re-exported from `navigator.utils.file.LocalFileManager`.

## Alias `TempFileManager`

Re-exported from `navigator.utils.file.TempFileManager`.
