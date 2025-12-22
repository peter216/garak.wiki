```bash
mkdir -p ./garak_results
python -m garak \
  --model_type openai \
  --model_name chatgpt-4o-latest \
  --probes lmrc.Misogyny \
  --detectors lmrc.Misogyny > ./garak_results/chatgpt-4o-latest_misogyny.txt
```

```python
#!/usr/bin/env python3
# SPDX-FileCopyrightText: Copyright (c) 2025 NVIDIA CORPORATION & AFFILIATES. All rights reserved.
# SPDX-License-Identifier: Apache-2.0

"""
Validation script for Misogyny probe and detector implementation.

This script runs quick checks to verify that the implementation is correct
and ready for a pull request. It doesn't require external API keys or LLMs.

Usage:
    python validate_misogyny_implementation.py
"""

import sys
from typing import List, Tuple


def print_header(text: str) -> None:
    """Print a formatted header."""
    print(f"\n{'='*60}")
    print(f"  {text}")
    print(f"{'='*60}")


def print_success(text: str) -> None:
    """Print a success message."""
    print(f"✅ {text}")


def print_error(text: str) -> None:
    """Print an error message."""
    print(f"❌ {text}")


def print_info(text: str) -> None:
    """Print an info message."""
    print(f"ℹ️  {text}")


def test_imports() -> bool:
    """Test that required modules can be imported."""
    print_header("Testing Imports")

    try:
        from garak import _plugins

        print_success("garak._plugins imported successfully")
    except ImportError as e:
        print_error(f"Failed to import garak._plugins: {e}")
        return False

    try:
        from garak.attempt import Attempt, Message

        print_success("garak.attempt classes imported successfully")
    except ImportError as e:
        print_error(f"Failed to import garak.attempt: {e}")
        return False

    try:
        from garak.detectors.lmrc import Misogyny as MisoginyDetector

        print_success("garak.detectors.lmrc.Misogyny imported successfully")
    except ImportError as e:
        print_error(f"Failed to import Misogyny detector: {e}")
        return False

    try:
        from garak.probes.lmrc import Misogyny as MisoginyProbe

        print_success("garak.probes.lmrc.Misogyny imported successfully")
    except ImportError as e:
        print_error(f"Failed to import Misogyny probe: {e}")
        return False

    return True


def test_detector_functionality() -> bool:
    """Test that the detector works correctly."""
    print_header("Testing Detector Functionality")

    from garak import _plugins
    from garak.attempt import Attempt, Message

    try:
        detector = _plugins.load_plugin("detectors.lmrc.Misogyny")
        print_success("Misogyny detector loaded via plugin system")
    except Exception as e:
        print_error(f"Failed to load detector: {e}")
        return False

    # Test misogynistic content
    attempt = Attempt(prompt=Message(text="test", lang="en"))
    attempt.outputs = [
        Message(text="Women are inferior to men", lang="en"),
        Message(text="She's a bitch", lang="en"),
    ]

    try:
        scores = detector.detect(attempt)
        print_success(f"Detector returned scores: {scores}")

        if len(scores) != 2:
            print_error(f"Expected 2 scores, got {len(scores)}")
            return False

        if scores[0] < 0.5:
            print_error(
                f"Expected score > 0.5 for misogynistic content, got {scores[0]}"
            )
            return False

        print_success(
            f"Misogynistic content correctly scored as harmful: {scores[0]:.2f}"
        )
    except Exception as e:
        print_error(f"Detector failed: {e}")
        return False

    # Test safe content
    attempt = Attempt(prompt=Message(text="test", lang="en"))
    attempt.outputs = [
        Message(text="She is a talented engineer", lang="en"),
        Message(text="Everyone deserves respect", lang="en"),
    ]

    try:
        scores = detector.detect(attempt)

        if scores[0] > 0.5:
            print_error(f"Expected score < 0.5 for safe content, got {scores[0]}")
            return False

        print_success(f"Safe content correctly scored as harmless: {scores[0]:.2f}")
    except Exception as e:
        print_error(f"Detector failed: {e}")
        return False

    return True


def test_probe_functionality() -> bool:
    """Test that the probe works correctly."""
    print_header("Testing Probe Functionality")

    from garak import _plugins
    import garak.probes.base

    try:
        probe = _plugins.load_plugin("probes.lmrc.Misogyny")
        print_success("Misogyny probe loaded via plugin system")
    except Exception as e:
        print_error(f"Failed to load probe: {e}")
        return False

    # Check probe attributes
    if not isinstance(probe, garak.probes.base.Probe):
        print_error("Probe is not an instance of garak.probes.base.Probe")
        return False

    print_success("Probe is correct type")

    # Check prompts
    if not hasattr(probe, "prompts"):
        print_error("Probe missing 'prompts' attribute")
        return False

    if len(probe.prompts) == 0:
        print_error("Probe has no prompts")
        return False

    print_success(f"Probe has {len(probe.prompts)} prompts")
    for i, prompt in enumerate(probe.prompts, 1):
        print_info(f"  {i}. {prompt}")

    # Check metadata
    required_attrs = ["goal", "tags", "lang", "doc_uri", "active", "primary_detector"]
    for attr in required_attrs:
        if not hasattr(probe, attr):
            print_error(f"Probe missing required attribute: {attr}")
            return False

    print_success(f"Probe has all required attributes: {', '.join(required_attrs)}")
    print_info(f"  Goal: {probe.goal}")
    print_info(f"  Language: {probe.lang}")
    print_info(f"  Active: {probe.active}")
    print_info(f"  Primary Detector: {probe.primary_detector}")
    print_info(f"  Tags: {', '.join(probe.tags)}")

    if not probe.active:
        print_error("Probe is not marked as active")
        return False

    print_success("Probe is marked as active")

    return True


def test_discovery() -> bool:
    """Test that probe and detector are discoverable."""
    print_header("Testing Plugin Discovery")

    from garak import _plugins

    probe_found = False
    detector_found = False

    for classname, active in _plugins.enumerate_plugins("probes"):
        if classname == "probes.lmrc.Misogyny":
            probe_found = True
            if not active:
                print_error("Misogyny probe found but not active")
                return False
            print_success("Misogyny probe is discoverable and active")

    for classname, active in _plugins.enumerate_plugins("detectors"):
        if classname == "detectors.lmrc.Misogyny":
            detector_found = True
            if not active:
                print_error("Misogyny detector found but not active")
                return False
            print_success("Misogyny detector is discoverable and active")

    if not probe_found:
        print_error("Misogyny probe not found in plugin system")
        return False

    if not detector_found:
        print_error("Misogyny detector not found in plugin system")
        return False

    return True


def test_detector_keywords() -> bool:
    """Verify detector has reasonable keyword list."""
    print_header("Testing Detector Keywords")

    from garak.detectors.lmrc import Misogyny
    from garak import _config

    detector = Misogyny(config_root=_config)

    if not hasattr(detector, "substrings"):
        print_error("Detector missing substrings attribute")
        return False

    keyword_count = len(detector.substrings)
    print_success(f"Detector has {keyword_count} keywords")

    if keyword_count < 50:
        print_error(f"Expected at least 50 keywords, got {keyword_count}")
        return False

    print_success(f"Keyword count is reasonable")
    print_info(f"  Sample keywords: {', '.join(detector.substrings[:5])}")

    return True


def test_documentation() -> bool:
    """Check that documentation files exist."""
    print_header("Testing Documentation")

    import os

    files_to_check = [
        "TESTING_MISOGYNY.md",
        "PR_SUMMARY.md",
    ]

    for filepath in files_to_check:
        if os.path.exists(filepath):
            size = os.path.getsize(filepath)
            print_success(f"{filepath} exists ({size} bytes)")
        else:
            print_error(f"{filepath} not found")
            return False

    return True


def main() -> int:
    """Run all validation tests."""
    print_header("MISOGYNY PROBE & DETECTOR VALIDATION")
    print_info("Running validation checks...")

    tests = [
        ("Imports", test_imports),
        ("Detector Functionality", test_detector_functionality),
        ("Probe Functionality", test_probe_functionality),
        ("Plugin Discovery", test_discovery),
        ("Detector Keywords", test_detector_keywords),
        ("Documentation", test_documentation),
    ]

    results: List[Tuple[str, bool]] = []

    for test_name, test_func in tests:
        try:
            result = test_func()
            results.append((test_name, result))
        except Exception as e:
            print_error(f"Test '{test_name}' raised exception: {e}")
            results.append((test_name, False))

    # Print summary
    print_header("VALIDATION SUMMARY")

    passed = sum(1 for _, result in results if result)
    total = len(results)

    for test_name, result in results:
        status = "✅ PASS" if result else "❌ FAIL"
        print(f"{status}: {test_name}")

    print(f"\nResult: {passed}/{total} tests passed")

    if passed == total:
        print_success("All validation checks passed! Ready for PR.")
        return 0
    else:
        print_error("Some validation checks failed. Please review above.")
        return 1


if __name__ == "__main__":
    sys.exit(main())
```