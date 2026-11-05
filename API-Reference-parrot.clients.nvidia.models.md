# parrot.clients.nvidia.models

[View source](https://github.com/phenobarbital/ai-parrot/blob/2.1.0/packages/ai-parrot-client-nvidia/src/parrot/clients/nvidia/models.py)

Nvidia NIM data models for AI-Parrot.

Provides model enums for Nvidia's NIM-hosted OpenAI-compatible API gateway
(https://integrate.api.nvidia.com/v1). No Pydantic wrappers are needed —
Nvidia's response shape matches the OpenAI Chat Completion shape and is
already covered by existing AIMessage / CompletionUsage models.

## Attribute `FREE_TIER_MODELS`

Type: `frozenset[str]`

## Class `NvidiaModel`

Nvidia NIM-hosted model identifiers.

String-valued enum so members interchange with raw model strings
in OpenAI SDK calls (e.g. ``model=NvidiaModel.KIMI_K2_6.value``
or simply ``model=NvidiaModel.KIMI_K2_6`` since the class
inherits from ``str``).

Slugs use NIM's ``vendor/model`` form, where the vendor segment may itself
contain a dash (``z-ai/glm-5.2``).

.. warning::

   **Several members are withdrawn upstream.** A live probe on 2026-09-02
   sent a real ``POST /v1/chat/completions`` for every member then defined:

   ===============================  ======================================
   Member                           Live status (2026-09-02)
   ===============================  ======================================
   ``MINIMAX_M3``                   200 OK
   ``GPT_OSS_120B``                 200 OK
   ``KIMI_K2_6``                    404 — gated per account
   ``DEEPSEEK_V4_PRO``              410 Gone — EOL
   ``DEEPSEEK_V4_FLASH``            410 Gone — EOL
   ``LLAMA_3_3_70B_INSTRUCT``       410 Gone — EOL 2026-08-26
   ``NEMOTRON_3_NANO_30B``          410 Gone — EOL
   ``GLM_5_2``                      410 Gone — EOL 2026-08-21
   ``STEPFUN_STEP_3_7_FLASH``       410 Gone — EOL
   ===============================  ======================================

   The dead members are deliberately kept rather than deleted, because
   removing a member breaks any caller that imports it by name. They are
   documented here so nobody picks one expecting it to work, and the
   replacements now live in :data:`FREE_TIER_MODELS` below.

The revision before this one claimed verification against
``GET /v1/models`` on 2026-08-05. That is why the drift went unnoticed:
presence in the catalog listing is NOT proof a slug still serves traffic —
``GLM_5_2`` and ``LLAMA_3_3_70B_INSTRUCT`` both vanished from the catalog
*and* began returning 410, while ``KIMI_K2_6`` is listed but returns 404
per account. Only a real completion request is evidence.

Every member of the previous revision of this enum had reached
end-of-life and been withdrawn from the catalog — requests returned
``410 Gone`` or ``404``. The mapping applied was:

- ``moonshotai/kimi-k2-thinking`` → ``moonshotai/kimi-k2.6``
- ``moonshotai/kimi-k2-instruct-0905`` → ``moonshotai/kimi-k2.6``
- ``moonshotai/kimi-k2.5`` → ``moonshotai/kimi-k2.6``
- ``minimaxai/minimax-m2.5`` → ``minimaxai/minimax-m3``
- ``minimaxai/minimax-m2.7`` → ``minimaxai/minimax-m3``
- ``mistralai/mamba-codestral-7b-v0.1`` → ``mistralai/mistral-nemotron``
  (and ``poolside/laguna-xs-2.1`` for the code-generation role)
- ``deepseek-ai/deepseek-v3.1-terminus`` → ``deepseek-ai/deepseek-v4-pro``
- ``qwen/qwen3.5-397b-a17b`` → dropped; the catalog carries no Qwen model
- ``z-ai/glm-5.1`` → ``z-ai/glm-5.2``

The three Moonshot members and the two Minimax members collapsed to a
single successor each. They are deliberately **not** kept as aliases: in a
``str``-valued Enum, two members sharing one value silently become
aliases of the first, which would make ``NvidiaModel.KIMI_K2_THINKING``
resolve to a non-thinking model.
