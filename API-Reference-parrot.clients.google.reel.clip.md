# parrot.clients.google.reel.clip

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot-client-google/src/parrot/clients/google/reel/clip.py)

Generated clip record shared by the Veo and Omni adapters (FEAT-564, spec module M2).

## Class `GeneratedReelClip`

One backend-generated video clip for a reel scene, before assembly.

Fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `local_path` | `Path` |  | Local filesystem path to the downloaded/decoded clip. |
| `model` | `str` |  | Exact model id that generated this clip. |
| `backend` | `Literal['veo', 'omni']` |  | Adapter that produced this clip. |
| `submitted_duration_seconds` | `Optional[float]` |  | Covering duration submitted to the provider; None for provider-default backends. |
| `measured_duration_seconds` | `float` |  | Duration measured from the generated media itself. |
| `has_audio` | `bool` |  | Whether the clip file itself carries an audio track. |
| `provider_operation_id` | `Optional[str]` |  | Provider long-running operation id, kept for reconciliation after an ambiguous timeout. |
