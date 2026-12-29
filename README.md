# Sina Saei

I’m a self-taught software developer working on remote automation and computer networking. I run Linux servers and often need to connect two machines, test the link and diagnose failures.

I build tools that let me delegate that work to different AI assistants without setting up each machine again. The question I want to study in graduate school comes from troubleshooting interrupted sessions.

**When a server loses its connection before replying, how can the next operator or assistant tell whether the job ran?**

## Selected projects

### [Seamless Modular Hub](https://github.com/Belboy47/seamless-modular-hub)

I designed SMH as a self-hosted bridge between AI assistants and paired computers. It uses the Model Context Protocol (MCP) so different assistants can work with the same devices, each with its own permissions. The human or external assistant chooses the task. The hub checks access and routes the request.

I use AI coding tools to develop and test this Rust prototype. Two tests illustrate the recovery problem. One [drops a connection during a request](https://github.com/Belboy47/seamless-modular-hub/blob/main/server/tests/session_recovery.rs) and checks that the hub reports uncertainty without replaying it. The other [retries a background job](https://github.com/Belboy47/seamless-modular-hub/blob/main/plugins/terminal/tests/jobs_e2e.rs) and checks that the same request key returns the existing job ID.

### [Adaptive bitrate streaming](https://github.com/Belboy47/video-streaming-project)

I built a [React video player](https://github.com/Belboy47/video-streaming-project/blob/39e72e60c9c942c0b9b02f486b65c04064f0d4cc/frontend/src/App.jsx) and a C++ HTTP server, then used Linux traffic control to study how competing applications affect playback.

In five 120-second runs with a second video player and two browser workloads sharing a 16 Mbps link, **none of the runs stalled**. Yet time at 1080p ranged from 0 to 67.93 seconds. Counting stalls alone would have missed that variation. I published [configurations and measurements from 35 runs](https://github.com/Belboy47/video-streaming-project/tree/main/research/experiments).

### [Better Remote Commander](https://github.com/Belboy47/better-remote-commander)

I maintain a derivative of [shahidx0x’s remote administration tool](https://github.com/shahidx0x/better-remote-commander). I use it to inspect services and troubleshoot Windows and Linux machines. When two agents kept reconnecting under the same device identity, I worked on [per-device locking, stale lock recovery and retry timing in v3.1.4](https://github.com/Belboy47/better-remote-commander/releases/tag/v3.1.4).

### [HAProxy L4 Manager](https://github.com/Belboy47/haproxy-l4-manager)

I built a Bash tool for configuring TCP forwarding and failover on Linux and checking live connection statistics from the terminal.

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
