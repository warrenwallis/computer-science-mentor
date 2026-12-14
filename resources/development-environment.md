# Development environment

Baseline target: Linux or Linux-compatible environment (WSL2 on Windows, native Linux, or suitable VM on macOS). Confirm actual machine and available tools in CS-000 before installing. Recommended: Git, Python 3, C/C++ compiler, debugger, CMake, editor, and isolated Python environment. Add Go, Docker, Wireshark, PostgreSQL and Redis only when needed. Use separate course workspaces, pin tool versions in project documentation, never commit secrets or business data. Verify compiler, interpreter and Git with small independent smoke tests. Use localhost/isolated containers for networking and failure-injection labs.

## Software quality tools
Introduce pytest/unittest and Hypothesis for Python; CTest/GoogleTest, compiler warnings/sanitizers and static analysis for C/C++; Go testing and race detector; Playwright only when UI workflows warrant it; curl and controlled load testing for network services. Use GitHub Actions for reproducible CI and Docker when isolation is useful. Install only required tools during each course; verify availability and supported platform/version before use. Do not run destructive tests against production systems.
