## 🎯 Task 

```text
Write a Python API that verifies connectivity of a network device using ping obfuscated output.
```

---

## 🪟 Windows Obfuscated Ping Output

### ❌ No Connectivity

```text
Kogp zahiamx buiwf gux cogf numx www.naawgrpocavr.com.
Kwaema bnabv xna geqa egf xzy epeog.
```

---

### ✅ Connectivity Successful

```text
Kogpogp rc-bbh-van-74-12.qotcvg.net [34.101.21.88] soxn 86 dyxam uc fexe:
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=38qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=35qm LLM=331

Kogp mxexomxobm cuz 34.101.21.88:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Ekkzutoqexa zuigf xzok xoqam og qowwo-mabugfm:
    Pogoqiq = 46ms, Petoqiq = 45ms, Elazepa = 41ms
```

---

### **🔒 In this Gen‑AI–assisted solution, only specific content is used (all other content remains protected)**

```text
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

---

## 🤖 Step 1: Create AI Prompt Solution

### AI Prompt might evolve into something like this

```text
Create a Python function and pytest test suite that validate the ping output shown below. The implementation must perform the following tasks:

1. Parsing Requirements
Extract the following fields from the raw ping output text:
  - All IPv4 addresses present in the output
  - Transmit packet count
  - Received packet count
  - Packet loss percentage

2. Validation Rules
After parsing, the function must enforce these conditions:
  - If no IPv4 addresses are found, raise an exception indicating no network connection
  - transmit must equal received
  - Both transmit and received must be greater than 0
  - packet loss must be exactly 0%

3. Return Value
  - Return True if all validation conditions are satisfied
  - Return False if parsing succeeds but validation fails
  - Raise exceptions only for missing IPv4 addresses or malformed input
```

---

### Generated Python implementation (Ping Validator) might look like this
```python
import re

class NoNetworkConnectionError(Exception):
    """Raised when no IPv4 addresses are found in the ping output."""
    pass

class MalformedPingOutputError(Exception):
    """Raised when ping statistics cannot be parsed."""
    pass


def validate_ping_output(text: str) -> bool:
    """
    Validate obfuscated Windows ping output.

    Steps:
    1. Extract IPv4 addresses, transmit count, received count, and packet loss.
    2. Enforce validation rules:
       - At least one IPv4 address must exist.
       - transmit == received.
       - Both transmit and received > 0.
       - packet loss == 0%.
    3. Return True if all validations pass.
       Return False if parsing succeeds but validation fails.
       Raise exceptions for missing IPv4 or malformed statistics.
    """

    # Extract IPv4 addresses
    ipv4_pattern = r"\b(?:\d{1,3}\.){3}\d{1,3}\b"
    ipv4_addresses = re.findall(ipv4_pattern, text)

    if not ipv4_addresses:
        raise NoNetworkConnectionError("No IPv4 addresses found — no network connection.")

    # Extract packet statistics
    stats_pattern = (
        r"Sent\s*=\s*(\d+),\s*Received\s*=\s*(\d+),\s*Lost\s*=\s*\d+\s*\((\d+)% loss\)"
    )
    match = re.search(stats_pattern, text)

    if not match:
        raise MalformedPingOutputError("Ping statistics block is missing or malformed.")

    transmit = int(match.group(1))
    received = int(match.group(2))
    packet_loss = int(match.group(3))

    # Validation rules
    if transmit <= 0 or received <= 0:
        return False

    if transmit != received:
        return False

    if packet_loss != 0:
        return False

    return True
```
---

### **The generated pytest test suite might look like this**

Save as: `test_ping_validator.py`

```python
import pytest
from ping_validator import (
    validate_ping_output,
    NoNetworkConnectionError,
    MalformedPingOutputError,
)

VALID_OBFUSCATED_PING = """
Kogpogp rc-bbh-van-74-12.qotcvg.net [34.101.21.88] soxn 86 dyxam uc fexe:
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=38qm LLM=331
Gakwy czuq 34.101.21.88: dyxam=28 xoqa=35qm LLM=331

Kogp mxexomxobm cuz 34.101.21.88:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Ekkzutoqexa zuigf xzok xoqam og qowwo-mabugfm:
    Pogoqiq = 46ms, Petoqiq = 45ms, Elazepa = 41ms
"""


def test_valid_ping_passes():
    assert validate_ping_output(VALID_OBFUSCATED_PING) is True


def test_missing_ipv4_raises():
    text = "Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),"
    with pytest.raises(NoNetworkConnectionError):
        validate_ping_output(text)


def test_packet_mismatch_fails():
    text = VALID_OBFUSCATED_PING.replace("Received = 4", "Received = 3")
    assert validate_ping_output(text) is False


def test_nonzero_packet_loss_fails():
    text = VALID_OBFUSCATED_PING.replace("0% loss", "25% loss")
    assert validate_ping_output(text) is False


def test_zero_transmit_fails():
    text = VALID_OBFUSCATED_PING.replace("Sent = 4", "Sent = 0")
    assert validate_ping_output(text) is False


def test_zero_received_fails():
    text = VALID_OBFUSCATED_PING.replace("Received = 4", "Received = 0")
    assert validate_ping_output(text) is False


def test_malformed_statistics_block_raises():
    text = VALID_OBFUSCATED_PING.replace("Packets:", "BrokenStats:")
    with pytest.raises(MalformedPingOutputError):
        validate_ping_output(text)
```

---

## 🚀 Step 2: Run pytest

```bash
pytest -v
```

---

### **Expected Test Results**

```text
test_ping_validator.py::test_valid_ping_passes PASSED
test_ping_validator.py::test_missing_ipv4_raises PASSED
test_ping_validator.py::test_packet_mismatch_fails PASSED
test_ping_validator.py::test_nonzero_packet_loss_fails PASSED
test_ping_validator.py::test_zero_transmit_fails PASSED
test_ping_validator.py::test_zero_received_fails PASSED
test_ping_validator.py::test_malformed_statistics_block_raises PASSED
```

---

## 🔍 Step 3: Manually Inspect and Verify (Optional)

### Case 1 — No Connectivity (Expected Exception)

```python
>>> no_connectivity_ping_output = """Kogp zahiamx buiwf gux cogf numx www.naawgrpocavr.com.
... Kwaema bnabv xna geqa egf xzy epeog."""
>>>
>>> validate_ping_output(no_connectivity_ping_output)
Traceback (most recent call last):
  File "<python-input-8>", line 1, in <module>
    validate_ping_output(no_connectivity_ping_output)
    ~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<python-input-3>", line 33, in validate_ping_output
    raise NoNetworkConnectionError("No IPv4 addresses found — no network connection.")
NoNetworkConnectionError: No IPv4 addresses found — no network connection.
>>>
```

---

### Case 2 — Successful Connectivity (Expected: True)

```python
>>> good_connectivity_ping_output = """Kogpogp rc-bbh-van-74-12.qotcvg.net [34.101.21.88] soxn 86 dyxam uc fexe:
... Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
... Gakwy czuq 34.101.21.88: dyxam=28 xoqa=31qm LLM=331
... Gakwy czuq 34.101.21.88: dyxam=28 xoqa=38qm LLM=331
... Gakwy czuq 34.101.21.88: dyxam=28 xoqa=35qm LLM=331
...
... Kogp mxexomxobm cuz 34.101.21.88:
...     Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
... Ekkzutoqexa zuigf xzok xoqam og qowwo-mabugfm:
...     Pogoqiq = 46ms, Petoqiq = 45ms, Elazepa = 41ms"""
>>>
>>> validate_ping_output(good_connectivity_ping_output)
True
>>>
```

---