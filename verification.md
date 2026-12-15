# FreeRADIUS recovery on Ubuntu — verification

| Service state | Router | Switch |
|---|---|---|
| Unavailable | Local sign-in succeeded | Local sign-in succeeded |
| Restored | Centralized sign-in succeeded | Centralized sign-in succeeded |
| New session privilege | 15 | 15 |

Use fresh sessions for each test. An already open connection could stay alive throughout the outage. An unavailable service and a rejected password are different cases. This exercise tested unavailability.
