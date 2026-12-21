# Sina Saei

I'm a self-taught software developer working on AI-assisted automation, computer networking and systems software. I'm preparing for graduate study in software engineering, with a particular interest in how people work with AI.

I use AI assistants to manage Linux servers and run experiments from my Windows workstation. As I delegate more of the implementation, I spend more time designing systems and checking the results. That shift has shaped the question I want to study: **How can people delegate complex computer tasks while still understanding what changed and knowing when to intervene?**

## Selected projects

### [Better Remote Commander (BRC)](https://github.com/Belboy47/better-remote-commander)

BRC connects AI assistants to Windows and Linux machines through a self-hosted Model Context Protocol (MCP) relay. I use it to inspect running services, coordinate coding tasks and troubleshoot network problems across machines.

One issue I worked on was a reconnect loop caused by two agents competing for the same device identity. My work on [v3.1.4](https://github.com/Belboy47/better-remote-commander/releases/tag/v3.1.4) included per-device locking, recovery from stale locks and a retry delay that resets only after the connection stays stable.

### [Adaptive Bitrate Streaming](https://github.com/Belboy47/video-streaming-project)

I built a React video player, a C++ server and a Linux test environment to study how competing traffic affects playback. I tested the player alongside a second streaming client and replayed browser traffic, measuring time at each quality level, startup delay and stalls. The repository includes preliminary metrics from 35 runs.

### [HAProxy L4 Manager](https://github.com/Belboy47/haproxy-l4-manager)

An interactive command-line tool I built to manage TCP forwarding on Linux, configure failover backends and inspect live socket statistics.

## What I want to explore next

**Seamless Modular Hub (SMH)** is my proposed next step from BRC. I want developers to be able to add capabilities such as screen interaction through plugins that share the same connection and permission management.

I'd like to measure how much work it takes to add a new capability and how easily users can review, interrupt and recover an automated task.

<details>
<summary>Earlier projects and learning experiments</summary>

These include prototypes and course-guided exercises. The individual READMEs describe their scope, attribution and limitations.

### Networking and concurrency

| Project | Focus |
| --- | --- |
| [C++ TCP Chat](https://github.com/Belboy47/cpp-tcp-chat) | Concurrent TCP clients, message framing and thread synchronization |
| [C++ Thread Pool](https://github.com/Belboy47/cpp-thread-pool) | Bounded queues, worker threads and condition variables |
| [C++ TCP Server Library](https://github.com/Belboy47/cpp-tcp-server-library) | Course-guided Winsock server source excerpt exploring connection management and framing |
| [C++ HTTP Server Experiments](https://github.com/Belboy47/cpp-http-server-experiments) | Raw Winsock and cpp-httplib learning prototypes |

### Application development

| Project | Focus |
| --- | --- |
| [ASP.NET Dependency Injection Demo](https://github.com/Belboy47/aspnet-dependency-injection-demo) | Service contracts, dependency injection and lifetimes |
| [ReactFacts](https://github.com/Belboy47/ReactFacts) | React components, JSX and CSS |
| [File Organizer](https://github.com/Belboy47/File-orgnizer) | C++17 filesystem operations and filename collision handling |
| [To-Do List CLI](https://github.com/Belboy47/ToDoList-CLI) | C++ classes, console interaction and persistent storage |

### Graphics and game programming

| Project | Focus |
| --- | --- |
| [SFML Breakout](https://github.com/Belboy47/cpp-sfml-breakout) | Game loops, paddle control and collision response |
| [SFML Rectangle Collision Demo](https://github.com/Belboy47/SFML-Rectangle-Collision-Demo) | Randomized movement and pairwise collision detection |
| [SFML Pong](https://github.com/Belboy47/cpp-sfml-pong) | Predictive opponent, paddle movement and scoring |
| [C++ Console Grid Game](https://github.com/Belboy47/cpp-console-grid-game) | Randomized grids, keyboard input and game state |
| [Unreal BattleBlaster](https://github.com/Belboy47/unreal-battleblaster) | Tutorial-guided C++ gameplay: damage, enemy fire and round progression |
| [Unreal Dungeon Escape](https://github.com/Belboy47/unreal-dungeon-escape) | Tutorial-guided C++ gameplay: locks, triggers and reusable movers |

</details>
