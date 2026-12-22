# parrot.tools.working_memory.tests.test_integration_workflow

[View source](https://github.com/phenobarbital/ai-parrot/blob/3.1.2/packages/ai-parrot/src/parrot/tools/working_memory/tests/test_integration_workflow.py)

Integration tests for WorkingMemoryToolkit FEAT-074 changes.

Covers end-to-end workflows mixing DataFrames and generic entries,
the full AnswerMemory bridge roundtrip, and backward compatibility.

## Alias `AnswerMemory`

Re-exported from [`parrot.memory.AnswerMemory`](API-Reference-parrot.memory).

## Alias `EntryType`

Re-exported from [`parrot.tools.working_memory.EntryType`](API-Reference-parrot.tools.working_memory).

## Alias `GenericEntry`

Re-exported from [`parrot.tools.working_memory.GenericEntry`](API-Reference-parrot.tools.working_memory).

## Class `TestAnswerMemoryRoundtrip`

Save interaction → recall → import → get_result → verify content.

### Method `TestAnswerMemoryRoundtrip.test_full_roundtrip`

`test_full_roundtrip()`

## Class `TestBackwardCompatFull`

Existing TestFullWorkflow-style operations must be unaffected.

### Method `TestBackwardCompatFull.test_store_compute_merge`

`test_store_compute_merge()`

### Method `TestBackwardCompatFull.test_compute_filter`

`test_compute_filter()`

## Class `TestFuzzyRecallRoundtrip`

Save 3 interactions → query by substring → import → verify.

### Method `TestFuzzyRecallRoundtrip.test_fuzzy_recall_most_recent`

`test_fuzzy_recall_most_recent()`

### Method `TestFuzzyRecallRoundtrip.test_fuzzy_recall_no_match`

`test_fuzzy_recall_no_match()`

### Method `TestFuzzyRecallRoundtrip.test_search_stored_after_recall`

`test_search_stored_after_recall()`

## Class `TestMixedWorkflow`

Store DataFrame + generic entries together, list, retrieve, drop.

### Method `TestMixedWorkflow.test_mixed_store_list_get_drop`

`test_mixed_store_list_get_drop()`

## Alias `WorkingMemoryToolkit`

Re-exported from [`parrot.tools.working_memory.WorkingMemoryToolkit`](API-Reference-parrot.tools.working_memory).

## Attribute `pytestmark`
