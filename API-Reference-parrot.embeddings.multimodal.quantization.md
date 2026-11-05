# parrot.embeddings.multimodal.quantization

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.1/packages/ai-parrot/src/parrot/embeddings/multimodal/quantization.py)

Quantization and Matryoshka post-processing utilities.

Provides shared model-agnostic post-processing for multimodal embeddings:
- Matryoshka dimension slicing (leading N dims)
- L2 renormalization
- Quantization (f32/f16/i8/b1)
- PgVector column type mapping

All functions are pure (no side effects, no state).

## Attribute `PGVECTOR_TYPE_MAP`

Maps QuantizationMode to the corresponding pgvector SQLAlchemy column type.

Type: `dict[QuantizationMode, str]`

## Alias `QuantizationMode`

Re-exported from [`parrot.embeddings.multimodal.base.QuantizationMode`](API-Reference-parrot.embeddings.multimodal.base).

## Function `l2_normalize`

L2-normalize each row vector to unit length.

Zero vectors are left unchanged (their norm is treated as 1.0) to avoid
NaN values.

`l2_normalize(embeddings: np.ndarray) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embeddings` | `np.ndarray` |  | Float array of shape (N, D) or (D,). |

Returns: `np.ndarray` — Array of the same shape and dtype with each vector having norm == 1.0. Zero vectors are returned unchanged.

## Function `matryoshka_slice`

Slice the leading ``dim`` dimensions from each embedding vector.

This implements the Matryoshka truncation: the first N dimensions of a
Matryoshka-trained embedding already form a high-quality sub-embedding,
so slicing is lossless in the Matryoshka sense.

`matryoshka_slice(embeddings: np.ndarray, dim: int) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embeddings` | `np.ndarray` |  | Float array of shape (N, D) or (D,). |
| `dim` | `int` |  | Number of leading dimensions to keep. Must satisfy 1 <= dim <= D. |

Returns: `np.ndarray` — Array of shape (N, dim) or (dim,) with the same dtype as input.

## Function `postprocess`

Apply the full post-processing pipeline: slice -> normalize -> quantize.

Processing order:
1. Matryoshka slice to ``output_dim`` leading dims (skipped if ``None``).
2. L2 renormalization (always applied; makes cosine == dot).
3. Quantization per ``mode``.

`postprocess(embeddings: np.ndarray, output_dim: int | None, mode: QuantizationMode) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embeddings` | `np.ndarray` |  | Raw embedding array of shape (N, D). |
| `output_dim` | `int \| None` |  | Matryoshka truncation dim. ``None`` skips slicing. |
| `mode` | `QuantizationMode` |  | Quantization mode to apply. |

Returns: `np.ndarray` — Processed embedding array.

## Function `quantize`

Apply the specified quantization to an embedding array.

Quantization modes:
- ``F32``: Passthrough — cast to float32 and return unchanged.
- ``F16``: Downcast to float16 (half precision).
- ``I8``: Scale by 127 and cast to int8 (range: [-127, 127]).
  Best applied to L2-normalized vectors (values in [-1, 1]).
- ``B1``: Binary quantization via ``np.packbits(embeddings > 0, axis=-1)``.
  Changes shape from (N, D) to (N, D//8). D must be divisible by 8.

`quantize(embeddings: np.ndarray, mode: QuantizationMode) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `embeddings` | `np.ndarray` |  | Input embedding array. For ``I8``, should be L2-normalized (values in [-1, 1]) for correct range. For ``B1``, last dimension must be divisible by 8. |
| `mode` | `QuantizationMode` |  | Target quantization mode. |

Returns: `np.ndarray` — Quantized array. Shape is unchanged except for ``B1`` which compresses the last dimension by factor 8.
