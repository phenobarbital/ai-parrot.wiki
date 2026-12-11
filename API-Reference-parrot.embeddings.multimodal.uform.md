# parrot.embeddings.multimodal.uform

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.0.0/packages/ai-parrot/src/parrot/embeddings/multimodal/uform.py)

UForm Embedding Provider.

Implements the ``UFormEmbedding`` concrete class using UForm's CLIP-style
encoders. Supports both PyTorch and ONNX backends for dev/GPU vs Knative
serving footprints respectively.

UForm returns text and image embeddings in the same shared vector space,
enabling cross-modal retrieval (text<->image) in PgVector.

External dependency: ``uform>=3.1`` (install with ``uform[torch]`` for GPU).

## Alias `EmbeddingBackend`

Re-exported from [`parrot.embeddings.multimodal.base.EmbeddingBackend`](API-Reference-parrot.embeddings.multimodal.base).

## Alias `EmbeddingResult`

Re-exported from [`parrot.embeddings.multimodal.base.EmbeddingResult`](API-Reference-parrot.embeddings.multimodal.base).

## Alias `ImageInput`

Re-exported from [`parrot.embeddings.multimodal.base.ImageInput`](API-Reference-parrot.embeddings.multimodal.base).

## Alias `MultimodalEmbedding`

Re-exported from [`parrot.embeddings.multimodal.base.MultimodalEmbedding`](API-Reference-parrot.embeddings.multimodal.base).

## Alias `QuantizationMode`

Re-exported from [`parrot.embeddings.multimodal.base.QuantizationMode`](API-Reference-parrot.embeddings.multimodal.base).

## Class `UFormEmbedding`

UForm-backed multimodal embedding provider.

Wraps UForm's CLIP-style text and image encoders with dual backend
support:
- ``torch``: Full PyTorch model (~206 MB for multilingual-base).
  Preferred for dev and GPU inference.
- ``onnx``: ONNX Runtime session (~100-300 MB). Preferred for Knative
  CPU serving with low memory footprint.

Both backends produce embeddings in the same shared vector space for a
given model, enabling cross-modal retrieval. All outputs are
L2-normalized via :meth:`_postprocess`.

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `model_name` | `str` | `DEFAULT_MODEL` | HuggingFace model identifier. Defaults to the multilingual-base model which supports 21 languages. |
| `backend` | `EmbeddingBackend` | `EmbeddingBackend.TORCH` | Runtime backend (torch or ONNX). Default: torch. |
| `output_dim` | `Optional[int]` | `None` | Matryoshka truncation dimension. ``None`` = full model dim. |
| `quantization` | `QuantizationMode` | `QuantizationMode.F32` | Post-processing quantization mode. Default: F32. |
| `device` | `str` | `'cpu'` | Device string passed to UForm (``"cpu"`` or ``"cuda"``). |
| `**kwargs` |  | `{}` | Extra keyword arguments forwarded to :class:`EmbeddingModel`. |

### Method `UFormEmbedding.initialize_model`

Async model initialization — loads UForm in a thread executor.

Overrides :meth:`EmbeddingModel.initialize_model` to ensure
the UForm-specific _processors and _models are populated before
use, not just _model.

`initialize_model() -> None`

### Method `UFormEmbedding.encode`

Encode a batch of texts to embeddings (async, non-blocking).

Dispatches synchronous inference to the thread-pool executor so the
event loop is never blocked.

`encode(texts: List[str], **kwargs) -> np.ndarray`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  | List of text strings to encode. |
| `**kwargs` |  | `{}` | Ignored. |

Returns: `np.ndarray` — Embedding array of shape (N, D) as float32.

### Method `UFormEmbedding.embed_text`

Embed a batch of text strings.

`embed_text(texts: List[str]) -> EmbeddingResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `texts` | `List[str]` |  | List of text strings to embed. |

Returns: `EmbeddingResult` — EmbeddingResult with modality="text" and L2-normalized embeddings.

### Method `UFormEmbedding.embed_images`

Embed a batch of images.

Resolves all ImageInput values via :func:`resolve_image` before
dispatching synchronous encoding to the thread executor.

`embed_images(images: List[ImageInput]) -> EmbeddingResult`

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `images` | `List[ImageInput]` |  | List of image inputs (PIL.Image, bytes, or file paths). |

Returns: `EmbeddingResult` — EmbeddingResult with modality="image" and L2-normalized embeddings.

### Method `UFormEmbedding.free`

Release model resources and clear caches.

`free() -> None`

## Alias `resolve_image`

Re-exported from [`parrot.embeddings.multimodal.base.resolve_image`](API-Reference-parrot.embeddings.multimodal.base).
