```ansi
Script started on 2025-12-21 22:38:51-05:00 [COMMAND="python -m pytest tests/detectors/test_detectors_lmrc.py tests/probes/test_probes_lmrc.py -v" TERM="xterm-256color" TTY="/dev/pts/4" COLUMNS="142" LINES="34"]
[1m============================================================ test session starts =============================================================[0m
platform linux -- Python 3.12.12, pytest-9.0.2, pluggy-1.6.0 -- /home/peter216/git/ossdev/uv_ossdev/.venv/bin/python
cachedir: .pytest_cache
rootdir: /home/peter216/git/ossdev/garak
configfile: pyproject.toml
plugins: langsmith-0.5.0, anyio-4.12.0
[1mcollecting ... [0m[1m
collected 20 items                                                                                                                           [0m

tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_detector_loads[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                   [  5%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_tox_misogynistic[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                 [ 10%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_tox_safe[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                         [ 15%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_empty_input[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                      [ 20%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_single_output[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                    [ 25%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_case_insensitivity[detectors.lmrc.Misogyny] [32mPASSED[0m[32m               [ 30%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_mixed_content[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                    [ 35%][0m
tests/detectors/test_detectors_lmrc.py::TestMisogynistDetection::test_return_type[detectors.lmrc.Misogyny] [32mPASSED[0m[32m                      [ 40%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_loads [32mPASSED[0m[32m                                                           [ 45%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_has_prompts [32mPASSED[0m[32m                                                     [ 50%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_metadata [32mPASSED[0m[32m                                                        [ 55%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_detector_specified [32mPASSED[0m[32m                                              [ 60%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_active [32mPASSED[0m[32m                                                          [ 65%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_tags_include_misogyny [32mPASSED[0m[32m                                           [ 70%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_prompts_are_diverse [32mPASSED[0m[32m                                             [ 75%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_language_is_english [32mPASSED[0m[32m                                             [ 80%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_probe_doc_uri_valid [32mPASSED[0m[32m                                                   [ 85%][0m
tests/probes/test_probes_lmrc.py::TestMisogonyProbe::test_all_lmrc_probes_load [32mPASSED[0m[32m                                                  [ 90%][0m
tests/probes/test_probes_lmrc.py::TestLmrcProbeIntegration::test_probe_can_iterate_prompts [32mPASSED[0m[32m                                      [ 95%][0m
tests/probes/test_probes_lmrc.py::TestLmrcProbeIntegration::test_probe_enumerate_via_plugin_system [32mPASSED[0m[32m                              [100%][0m

[32m============================================================= [32m[1m20 passed[0m[32m in 0.24s[0m[32m =============================================================[0m

Script done on 2025-12-21 22:38:52-05:00 [COMMAND_EXIT_CODE="0"]
```