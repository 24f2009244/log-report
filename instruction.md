# Log Analysis Challenge

Analyze the network traffic data found in `access.log` to extract key metrics about the requests, clients, and popular endpoints.

## Objectives

Write a script that parses `access.log` and outputs the following metrics:
1. Total Requests: The total number of HTTP requests recorded in the log.
2. Unique Clients: The total count of unique client IP addresses involved in the traffic.
3. Popular Pages: A ranked list of the most frequently requested pages/endpoints.

---

## Implementation Details

You must implement your logic inside the `solution/` directory using one of the following files:
* Python Option: Complete the script in `solution/solve.py` (you can reference `solution_hint.py` for guidance).
* Bash Option:Complete the script in `solution/solve.sh`.

> Note: Your script should either print the metrics directly to standard output or format them as expected by the automated tests in `tests/test_outputs.py`.

---

## Verification

To test your implementation and ensure your metrics are correct, execute the test runner script from the root directory:

```bash
bash tests/test.sh