# Test Infrastructure

- Do not put production fixtures, runtime state, or project data here.
- Exercise routing through the production dispatcher. Use a real loopback
  listener only in the explicit network cadence, and fake outbound network
  access at its typed port. Do not build a global protocol emulator here.
