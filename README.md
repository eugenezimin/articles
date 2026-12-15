# Tech Articles Repository 
This repository contains a collection of articles on various technical topics. Each article is organized in a separate directory, with its own README file and any necessary supporting files or resources. 

## Articles

### SSH & Remote Access

#### Google Cloud: Provisioning a Virtual Machine and Accessing it via SSH
This article guides users through provisioning a virtual machine on Google Cloud Compute Engine and accessing it via SSH. It covers prerequisites, creating a Compute Engine instance, configuring settings like machine type and networking, establishing an SSH connection using various methods, and verifying the connection and instance details. By following the steps, readers gain practical experience deploying on Google's Cloud infrastructure.

Published on [Medium](https://medium.com/p/dde4307a8e9b) on March 4, 2024.

#### Access to Google Cloud Virtual Machine through SSH
A practical walkthrough for establishing a secure SSH connection to a Google Compute Engine virtual machine. It covers local SSH setup on Linux, macOS, and Windows, key pair generation with `ssh-keygen`, GCP-specific public key metadata requirements, and server-side hardening by disabling password authentication. A companion piece to the VM provisioning article above.

Published on [Medium](https://medium.com/@eugene-zimin/configuring-ssh-to-access-remote-server-f12f94a8bec7) and [DEV.to](https://dev.to/eugene-zimin/access-to-google-cloud-virtual-machine-through-ssh-8k9) on November 25, 2024.

#### Configuring SSH to Access Remote Server
The article guides configuring SSH to securely access remote servers like Google Cloud VMs. It covers generating SSH key pairs, adding the public key to the server, disabling password authentication, and customizing the SSH client configuration file for simplified connections and proxying through bastion hosts. Following these steps enables secure encrypted remote access.

Published on [DEV.to](https://dev.to/eugene-zimin/configuring-ssh-to-access-remote-server-2ljk), [Medium](https://medium.com/p/f12f94a8bec7), and [Substack](https://eugenezimin.substack.com/p/configuring-ssh-to-access-remote) on April 7, 2024.

#### Understanding SSH Key Pairs — A Developer's Guide
A developer-focused deep dive into SSH key pairs that goes beyond key generation commands and explains the underlying cryptography. It walks through RSA's prime-number factoring problem, ECDSA's elliptic curve approach, and Ed25519's modern Edwards-curve design, with concrete algorithm comparisons and `ssh-keygen` invocations for each. Covers passphrases, key fingerprints, and the `authorized_keys` format on the server side.

Published on [DEV.to](https://dev.to/eugene-zimin/understanding-ssh-key-pairs-a-developers-guide-2eoo) on November 25, 2024.

#### SSH Config File — Forgotten Gem
An article dedicated to the `~/.ssh/config` file — a built-in OpenSSH tool that turns verbose SSH commands into short, memorable aliases. It demonstrates how to define named host profiles, apply wildcard patterns to groups of servers, and use advanced features such as `ProxyJump` for bastion-host chaining, `ForwardAgent`, and keep-alive settings. All without installing any additional software.

Published on [DEV.to](https://dev.to/eugene-zimin/ssh-config-file-forgotten-gem-1339) on November 25, 2024.

#### Debugging SSH Connections — A Comprehensive Guide
A systematic troubleshooting reference for SSH connection failures, structured around the five stages of an SSH handshake. It covers the most common error classes — connection refused, host key verification failures, and permission denied — with concrete diagnostic commands and annotated output for each. Cloud-specific scenarios (AWS security groups, GCP firewall rules) and server-side log reading are also addressed.

Published on [DEV.to](https://dev.to/eugene-zimin/debugging-ssh-connections-a-comprehensive-guide-1hoc) on November 26, 2024.

---

### API Authentication

#### API Authentication — Part I. Basic Authentication
The opening article in the API authentication series, establishing the conceptual foundation by separating authentication (proving identity) from authorization (granting access). It explains how Basic Auth credentials are base64-encoded and transmitted via the `Authorization` header, demonstrates both client and server implementations in Python, and honestly addresses the mechanism's limitations — credentials on every request, no built-in expiry, base64 is not encryption.

Published on [DEV.to](https://dev.to/eugene-zimin/practical-guide-to-api-authentication-part-i-basic-authentication-4ndn) on December 1, 2024.

#### API Authentication — Part II. API Keys
The second article in the series, introducing API Keys as a more scalable alternative to Basic Auth for machine-to-machine communication. It traces the mechanism's history through the mid-2000s public API boom and walks through a Python implementation that generates structured, cryptographically secure keys with embedded metadata. Covers rate limiting, usage analytics, and per-key permission scoping.

Published on [DEV.to](https://dev.to/eugene-zimin/api-authentication-part-ii-api-keys-2l51) on December 2, 2024.

#### API Authentication — Part III. JWT — The Self-Contained Token
The third article in the series, explaining how JSON Web Tokens eliminate the database roundtrip required by API Keys by embedding all identity metadata directly inside the token and cryptographically signing it. It traces JWT's origins from the server-side session era through RFC 7519 (May 2015), introduces the JOSE family of standards, and is honest about the core trade-off: a JWT cannot be revoked before it expires. Sets up the need for OAuth 2.0 in Part IV.

Published on [DEV.to](https://dev.to/eugene-zimin/api-authentication-part-iii-jwt-tokens-3c6a), [Medium](https://medium.com/@eugene-zimin/api-authentication-part-iii-jwt-tokens-f511d5dfb43a), and [Habr](https://habr.com/en/articles/1036016/) on May 16, 2026.

#### API Authentication — Part IV. OAuth 2.0: Letting Someone Act for You
The fourth article in the series answers the question the first three parts left open, which is not who is calling but how to let an app act on your behalf without handing it your password. It starts with the password anti-pattern, the tempting habit of simply giving a third-party app your credentials, and shows why it fails four times over, since it grants the whole account, has to be stored by someone else, cannot be revoked for one app alone and doesn't survive two-factor authentication. OAuth 2.0 replaces the password with a scoped, time-limited access token issued after explicit consent, and the article names its four roles (Resource Owner, Client, Resource Server and Authorization Server), explains scopes and the consent screen as the part of the protocol a user actually sees, and ends where the Authorization Code flow begins. OpenID Connect, the identity layer behind every "Sign in with…" button, is left for the next article.

Not yet published.

#### JWT at a Glance
This article provides a comprehensive overview of JSON Web Tokens (JWT) and their role in modern authentication and authorization systems. It compares JWT-based authentication to traditional session-based methods, explains JWT structure (header, payload, signature), and discusses token expiration, refresh strategies, and integration with OAuth 2.0 and OpenID Connect (OIDC). The author uses relatable analogies and clear diagrams to make complex concepts accessible to readers with varying levels of technical expertise.

Published on [DEV.to](https://dev.to/eugene-zimin/jwt-at-a-glance-4f1d) and [Medium](https://medium.com/@eugene-zimin/jwt-at-a-glance-0357387417d4) on August 18, 2024.

---

### Architecture & System Design

#### Functional, Action, Sequence: 3 Diagram Types for Multi-Dimensional Software Modelling
This article discusses using functional diagrams for high-level system architecture, action diagrams for illustrating process flows and logic, and sequence diagrams for detailing object interactions. Together, these three diagram types enable comprehensive modeling of software systems from multiple perspectives — architectural structure, process workflows, and granular execution logic — supporting documentation, communication, and traceability.

Published on [Medium](https://medium.com/@eugene-zimin/functional-action-sequence-3-diagram-types-for-multi-dimensional-software-modeling-d5e5b1a1d870) and [DEV.to](https://dev.to/eugene-zimin/functional-action-sequence-3-diagram-types-for-multi-dimensional-software-modeling-3a50) on March 2, 2024.

#### From Idea to Blueprint — Turning a Vague App Concept into Something You Can Actually Build (Lessons 1–3)
A three-part series ("Build a Twitter Clone") that begins before any code is written and works up to a complete, traceable blueprint for a scoped messaging app called `Bird`.

**Lesson 1** makes the case that a one-sentence app idea is a wish rather than a plan, and that diagrams are the cheapest place to discover a wrong decision. It introduces the three-lens modelling framework — behaviour (flowchart), structure (functional diagram), and interaction (sequence diagram) — each lens derived from the previous.

Published on [DEV.to](https://dev.to/eugene-zimin/from-idea-to-blueprint-turning-a-vague-app-concept-into-something-you-can-actually-build-1a60) and [Medium](https://medium.com/@eugene-zimin/from-idea-to-blueprint-turning-a-vague-app-concept-into-something-you-can-actually-build-23a45754afba) on May 17, 2026.

**Lesson 2** defers the diagrams by one lesson to build the data model first. It reads the three use cases for data clues, names two entities (`User` and `Message`), and derives a MySQL schema split across two databases — `ums` for identity and access, `twitter` for content and social graph — grounded in the Database per Service pattern and DDD bounded contexts.

Published on [DEV.to](https://dev.to/eugene-zimin/the-blueprint-beneath-the-blueprint-designing-data-model-and-choosing-its-database-3bhl) and [Medium](https://medium.com/@eugene-zimin/the-blueprint-beneath-the-blueprint-designing-data-model-and-choosing-its-database-f6b20d741f66) on May 23, 2026.

**Lesson 3** draws all three diagrams using "Post a message" as the single worked example, constructing each in strict order: flowchart → functional diagram → sequence diagram. It closes by tracing the same permission check across all three diagrams to demonstrate end-to-end traceability.

Published on [DEV.to](https://dev.to/eugene-zimin/drawing-the-blueprint-flowchart-functional-diagram-and-sequence-diagram-537c) and [Medium](https://medium.com/@eugene-zimin/drawing-the-blueprint-flowchart-functional-diagram-and-sequence-diagram-a3758d6846d3) on May 23, 2026.

#### Database per Service as a Design Pattern
This article explores the Database per Service pattern, a design approach where each microservice owns and manages its dedicated database. It begins by contrasting this model with traditional monolithic architectures, highlighting how shared databases can become bottlenecks for change and scalability. The article examines the benefits — enhanced development autonomy, flexible technology choices, and simplified maintenance — while acknowledging challenges such as cross-service data consistency.

Published on [Medium](https://medium.com/p/1d48cccd0b19) and [DEV.to](https://dev.to/eugene-zimin/database-per-service-as-a-design-pattern-44gi) on June 13, 2024.

#### Using Domain-Driven Design to Create Microservice App
This article explores the practical application of Domain-Driven Design (DDD) principles in developing a Twitter-like application using a microservices architecture. It details the design of `UserManagementService` and `MessagingService`, covering aggregates, repositories, domain services, inter-service communication strategies, event-driven consistency, and caching. It offers valuable insights into building complex, real-world distributed systems using modern software development practices.

Published on [DEV.to](https://dev.to/eugene-zimin/leveraging-domain-driven-design-for-application-design-58e2) and [Medium](https://medium.com/@eugene-zimin/using-domain-driven-design-to-to-create-microservice-app-e234154a3fd1) on June 23, 2024.

---

### Tools & Performance

#### A native macOS load tester app — and backpressure made it honest
An article about building Requester, a real-time HTTP load testing app for macOS written in Swift and SwiftUI. The piece explores three key design decisions: using a simple RPS-per-channel concurrency model, implementing honest backpressure (shedding requests instead of buffering them indefinitely), and leveraging Swift structured concurrency (`async`/`await`, actors, `TaskGroup`) to safely coordinate concurrent state. Includes practical insights on pitfalls like URLSession silently dropping custom headers, and demonstrates how a load tester's UI can make the truth about server bottlenecks immediately visible — when the "Received" line dips below "Sent," the endpoint is struggling.

Published on [Medium](https://medium.com/@eugene-zimin/a-native-macos-load-tester-app-and-backpressure-made-it-honest-6b72d946f4d0) and [DEV.to](https://dev.to/eugene-zimin/a-native-macos-load-tester-app-and-backpressure-made-it-honest-38o9) on June 6, 2026.

#### Building Pace Maker or how I did load testing
An article about building Pace Maker, a small native macOS load tester in Swift and SwiftUI, designed as a fast, trustworthy feedback loop for backend developers rather than a heavyweight capacity-planning suite. Its central idea is separating pacing from concurrency: requests are released on a schedule derived from the target rate alone, pass through a bounded backlog to a fixed worker pool, and are admitted by an adaptive connection gate based on Little's law, with excess load shed and counted so the backpressure stays honest. The piece also covers measuring honestly (per-second normalization, error rate over finished requests, no partial-window spikes), composing real requests with a JSON-safe body editor, and a layered architecture whose transport adapters leave room for gRPC, WebSocket, and raw TCP.

Published on [DEV.to](https://dev.to/eugene-zimin/building-pace-maker-or-how-i-did-load-testing-21p9) on October 19, 2026.

#### The Cost of Concurrency and Parallelism
The opening article of a benchmarking series that measures the pure dispatch overhead of concurrency (raw threads, thread pools with work-stealing and lock-based queues, and `async`) on a tiny, side-effect-free CPU workload, the ten-thousand-term Leibniz series for π, where spawning and waking workers can cost more than the work itself. It lays out the methodology (a hundred-task fan-out per sample, a warm-up run, and a thousand timed samples), reports p50/p99/p999 instead of a mean, guards against the optimizer deleting the work, and documents the Apple M5 Pro test machine and the pinned Rust, Go, Node.js, Python, and Java runtimes, with Rust chosen as the cleanest baseline.

Published on [DEV.to](https://dev.to/eugene-zimin/five-languages-one-loop-a-cross-language-concurrency-benchmark-the-beginning-403a) on June 21, 2026.

#### A Clean and Fast macOS Terminal with Ghostty, Starship, and Antidote
A walkthrough of a macOS terminal rebuilt around three small, swappable tools: Ghostty as the GPU-accelerated terminal with a global drop-down quick terminal, antidote as a framework-free plugin manager that cherry-picks Oh My Zsh pieces, and starship as a two-line, Powerlevel10k-style prompt with compact git status and a custom path shortener. It also shows how a single `ZDOTDIR` variable moves every zsh file into `~/.config/zsh`, leaving a clean home folder, and points to the [development-utilities](https://github.com/eugenezimin/development-utilities/tree/main/initial-install) repository for all config files and an installer.

Published on [DEV.to](https://dev.to/eugene-zimin/a-clean-and-fast-macos-terminal-with-ghostty-starship-and-antidote-5ai) on October 24, 2026.

#### Removing Microsoft's Bloatware
An illustrated walkthrough of why dragging Microsoft apps to the Trash is not an uninstall: AutoUpdate leaves a launch agent that fires every two hours and a helper that runs as root, Teams keeps 2.3 GB in its container beyond the 1.1 GB app, and OneDrive turns out to be seven bundle IDs. It follows the `ms-uninstall.sh` script through finding apps by bundle identifier rather than name, mapping every place one app writes to, letting kept apps veto removal of the shared components they depend on (AutoUpdate, the `UBF8T346G9` group containers that hold Outlook's mail store, Office fonts), and the order in which a removal has to run. It closes with what the script leaves behind, including package receipts and a Teams audio driver, and points to the [development-utilities](https://github.com/eugenezimin/development-utilities/tree/main/ms-uninstall) repository.

Published on [DEV.to](https://dev.to/eugene-zimin/removing-microsofts-bloatware-12g7) on October 25, 2026.

#### No libs - no pain! (Parts 1–3)
A three-part story about Z-Exporter, an Obsidian plugin that exports a note to an editable Word document and a PDF from one shared set of styles and previews every page before anything is saved, without Pandoc, LaTeX, LibreOffice or Word itself.

Part 1 explains why a dozen single-purpose export plugins turned every export into a loop of exporting, checking and fixing, and why a Rustacean ended up writing the replacement in TypeScript while keeping Node's dependency habit out of it.

Published on [DEV.to](https://dev.to/eugene-zimin/no-libs-no-pain-hjg) on December 14, 2026.

Part 2, "Opening the hood," follows a note from Obsidian's own renderer through a document model and a preset to the Word writer, which uses Word's built-in styles to stay editable and steps around Word's traps with line spacing and list numbering.

Published on [DEV.to](https://dev.to/eugene-zimin/opening-the-hood-3c36) on December 14, 2026.

Part 3, "The PDF. Standalone.," tells how printing through a hidden Chromium window gave way to a PDF engine written by hand in about 2,800 lines of TypeScript with no PDF library, and how owning the layout made a true page preview possible. The plugin is available at [github.com/eugenezimin/z-exporter](https://github.com/eugenezimin/z-exporter).

Published on [DEV.to](https://dev.to/eugene-zimin/the-pdf-standalone-11g) on December 14, 2026.

---

### Infrastructure & Kubernetes

#### VM, Linux, K8s and First Pod (Parts 1–3)
A three-part series written for CST8277 Enterprise Application Programming that builds a complete, reproducible development environment, from an empty virtual machine to a Spring Boot service running on Kubernetes.

**Part 1 — A Computer Inside Your Computer** argues for isolating course tooling in a VM rather than on the host, explains hypervisors and how to size the guest, and walks through creating a VirtualBox VM and installing Ubuntu 26.04 LTS (ARM64 or AMD64), followed by NAT port forwarding for SSH access and a troubleshooting guide.

Published on [DEV.to](https://dev.to/eugene-zimin/a-computer-inside-your-computer-7dk) on October 25, 2026.

**Part 2 — A Kubernetes Cluster of Your Own** frames Kubernetes as a desired-state control loop, installs MicroK8s 1.36, introduces pods, Deployments, ReplicaSets, DaemonSets, and Services through a self-healing `nginx` experiment, and adds a local image registry at `localhost:32000` and the Headlamp web UI.

Published on [DEV.to](https://dev.to/eugene-zimin/a-kubernetes-cluster-of-your-own-479i) on October 25, 2026.

**Part 3 — From Source Code to a Running Pod** walks the chain from source code to JAR, image, registry, pods, and Service. It writes a Spring Boot REST service with Actuator health probes, packages it with a multi-stage, non-root Dockerfile, and deploys it declaratively with two replicas, so that the per-pod counters reveal horizontal scaling. It closes with a Headlamp tour, a pod-status troubleshooting guide, and hands-on activities on rolling updates and fault injection.

Published on [DEV.to](https://dev.to/eugene-zimin/from-source-code-to-a-running-pod-4p6d) on October 25, 2026.

---

## Contributing 
Contributions to this repository are welcome! If you would like to add a new article or improve an existing one, please follow these steps: 
1. Fork the repository. 
2. Create a new branch for your changes: `git checkout -b my-new-article` 
3. Add your article or make changes to an existing one. 
4. Commit your changes: `git commit -m "Add new article on [topic]"` 
5. Push your changes to your forked repository: `git push origin my-new-article` 
6. Open a pull request in this repository, describing your changes. 

Please ensure that your article is well-written, accurate, and includes relevant examples or code snippets. Follow the existing structure and formatting conventions used in the other articles. 

## License 
This repository is licensed under the [BSD 2-Clause License](LICENSE).
