---
title: Daisy De Lara | Engineering Portfolio
---

I’m an engineering student  at Sacramento State interested in
embedded systems and computer networks. I like being able to follow a system
from start to finish: on a hardware project, that means tracing a signal from a
microcontroller pin to the device it controls. In software, it means following a
request through my code and explaining exactly why it was accepted or rejected.
Outside the lab, I help organize SHPEtinas workshops and socials that bring
Women in STEM together.

## Featured project: Edge Security Policy Engine

**Java · Computer Networks · API Security**

Why would a gateway reject a valid request? In one of my CSC 138 test
traces, a client spends its two rate-limit tokens on requests that later
fail security checks. Its third request is valid, but it arrives before
a full token has refilled. The third request gets 429 RATE_LIMIT. A
request from a different IP still succeeds because each IP has its own
token bucket.

I implemented the four Java policy methods responsible for per-IP rate
limiting, identity and ownership checks, request validation, and the final
allow-or-deny decision. The course provided the trace runner and test
inputs. My writeup walks through the decisions and shows how to reproduce
them.

[Read the project writeup](https://github.com/daisy13delara-crypto/edge-policy-engine/blob/main/README.md)
· [Explore the repository](https://github.com/daisy13delara-crypto/edge-policy-engine)
· [Read the policy code](https://github.com/daisy13delara-crypto/edge-policy-engine/blob/main/EdgePolicy.java)

## Contact

[GitHub](https://github.com/daisy13delara-crypto) · [Email](mailto:daisy.linette20delara@outlook.com) · [LinkedIn](https://www.linkedin.com/in/daisy-de-lara/)
