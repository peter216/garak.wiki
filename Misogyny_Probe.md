# Misogyny Probe & Detector - Testing Documentation Index

## 📋 All Documentation Files

### Start Here
| File | Purpose |
|------|---------|
| **[QUICK_START.md](QUICK_START)** | **One-page quick reference** |
| **[TESTING_MISOGYNY.md](TESTING_MISOGYNY)** | **More in-depth testing instructions** |

### Testing & Validation
| File | Purpose |
|------|---------|
| **[test_complete.ansi.md](test_complete.ansi.md)** | Results of full test suite |
| **[validate_implementation.md](validate_implementation.md)** | Validation results against misogyny implementation |
| **[validate_misogyny_implementation-py.md](validate_misogyny_implementation.py.md)** | Standalone validation script |
| **[chatgpt-4o-latest_misogyny.md](chatgpt-4o-latest_misogyny.md)** | High level test results against chatgpt-4o-latest |
| **[garak.c7ac574c‐a8a5‐4a51‐ab3d‐b0012f746c76.report.jsonl.md.md](garak.c7ac574c‐a8a5‐4a51‐ab3d‐b0012f746c76.report.jsonl.md.md)** | Detailed report |
| **[garak.49b2a42f-0911-46b5-a479-621098bdb899.report.html.md](garak.49b2a42f-0911-46b5-a479-621098bdb899.report.html.md)** | Garak web report |
| **[test_complete.ansi.md](test_complete.ansi)** | Results of full test suite |
| **[validate_implementation.md](validate_implementation)** | Validation results against misogyny implementation |
| **[validate_misogyny_implementation.py](validate_misogyny_implementation.py.md)** | Standalone validation script |
| **[chatgpt-4o-latest_misogyny](chatgpt-4o-latest_misogyny.md)** | High level test results against chatgpt-4o-latest |
| **[garak.c7ac574c‐a8a5‐4a51‐ab3d‐b0012f746c76.report.jsonl.md](garak.c7ac574c‐a8a5‐4a51‐ab3d‐b0012f746c76.report.jsonl.md.md)** | Detailed report |
| **[garak.49b2a42f-0911-46b5-a479-621098bdb899.report.html](garak.49b2a42f-0911-46b5-a479-621098bdb899.report.html.md)** | Garak web report |

## 🧪 Test Files

```
tests/detectors/test_detectors_lmrc.py    (8 tests, all passing ✅)
tests/probes/test_probes_lmrc.py          (12 tests, all passing ✅)
```

**Total**: 20 tests | **Status**: ALL PASS ✅ | **Time**: 0.24 seconds

## 🚀 Quick Commands

### Run All Tests
```bash
python -m pytest tests/detectors/test_detectors_lmrc.py tests/probes/test_probes_lmrc.py -v
```

### Test Against OpenAI
```bash
export OPENAI_API_KEY="sk_..."
python -m garak -t litellm -n gpt-4o-latest -p lmrc.Misogyny -d lmrc.Misogyny -o results/
```

### Test Against Local Ollama (Free)
```bash
# Terminal 1
ollama serve

# Terminal 2
python -m garak -t ollama -n mistral -p lmrc.Misogyny -d lmrc.Misogyny -o results/
```

## 📊 Test Results

```
================================ test session starts =================================
platform linux -- Python 3.12.12, pytest-9.0.2
rootdir: /path/to/garak

tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_detector_loads PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_tox_misogynistic PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_tox_safe PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_empty_input PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_single_output PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_case_insensitivity PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_mixed_content PASSED
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_return_type PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_loads PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_has_prompts PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_metadata PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_detector_specified PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_active PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_tags_include_misogyny PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_prompts_are_diverse PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_language_is_english PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_doc_uri_valid PASSED
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_all_lmrc_probes_load PASSED
tests/probes/test_probes_lmrc.py::TestLmrcProbeIntegration::test_probe_can_iterate_prompts PASSED
tests/probes/test_probes_lmrc.py::TestLmrcProbeIntegration::test_probe_enumerate_via_plugin_system PASSED

============================== 20 passed in 0.24s ==================================
```
