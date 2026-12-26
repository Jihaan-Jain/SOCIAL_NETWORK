<div align="center">

# SOCIAL_NETWORK

**A small, menu-driven Java console app that models a social network as an in-memory graph: users, friendships, mutual friends, friend suggestions and simple messages.**

![Java](https://img.shields.io/badge/Java-21%20tested-ED8B00?logo=openjdk&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-lightgrey)
![CI](https://img.shields.io/badge/CI-Jenkins-D24939?logo=jenkins&logoColor=white)

</div>

---

> **Current state of `main`:** `dsa_projects/SocialNetwork.java` does **not compile** at the latest commit. The repository is also used as a target for a CI failure-detection demo (TRACE), and the import line and a field declaration were broken on purpose. The last version that compiles is commit `c42abc2`. See [Build and run](#build-and-run) for the two-line fix.

## What it does

You run one program and drive it from a numbered menu. It supports:

| # | Action | What happens |
|---|---|---|
| 1 | Add user | Creates a user with a bio. Duplicate names are rejected. |
| 2 | Update bio | Replaces the bio of an existing user. |
| 3 | Add friend | Creates an undirected friendship (both users get an edge). |
| 4 | Remove friend | Removes the friendship in both directions. |
| 5 | Check if friends | Reports whether an edge exists between two users. |
| 6 | Mutual friends | Prints the friends that two users have in common. |
| 7 | Friend suggestions | Prints friends of friends who are not already friends. |
| 8 | Send message | Appends `sender: text` to the receiver's inbox. |
| 9 | View messages | Prints a user's inbox. |
| 10 | Display network | Prints every user, their bio and their friend list. |
| 11 | Exit | Closes the scanner and exits. |

All data lives in memory and is lost when the program exits.

## How it works

The network is an **undirected graph stored as an adjacency list**. Two classes, both in the `dsa_projects` package:

- `SocialNetwork` holds the state and the operations.
- `SocialNetworkMainClass1` is the `Scanner`-based menu loop that reads input and calls `SocialNetwork`.

```mermaid
classDiagram
    class SocialNetwork {
        -Map~String, Set~String~~ friends
        -Map~String, String~ bios
        -Map~String, List~String~~ chatMessages
        +addUser(user, bio)
        +updateBio(user, newBio)
        +addFriend(user1, user2)
        +removeFriend(user1, user2)
        +checkIfFriends(user1, user2)
        +findMutualFriends(user1, user2)
        +getFriendSuggestions(user)
        +sendMessage(sender, receiver, message)
        +viewMessages(user)
        +displayNetwork()
    }
    class SocialNetworkMainClass1 {
        +main(String[] args)
    }
    SocialNetworkMainClass1 --> SocialNetwork : uses
```

| Data structure | Purpose |
|---|---|
| `HashMap<String, HashSet<String>> friends` | Adjacency list. Each user maps to the set of their friends. A set prevents duplicate edges and gives O(1) average lookups. |
| `HashMap<String, String> bios` | User name to bio. |
| `HashMap<String, ArrayList<String>> chatMessages` | User name to inbox, in arrival order. |

How the main operations work (n = number of friends of a user):

| Operation | Approach | Time (average) |
|---|---|---|
| Add / remove friend | Add or remove the edge in both users' sets | O(1) |
| Check if friends | `friends.get(a).contains(b)` | O(1) |
| Mutual friends | Copy `a`'s set, then `retainAll(b's set)` (set intersection) | O(n_a) |
| Friend suggestions | For each friend, walk their friends; keep anyone who is not the user and not already a friend (a depth-2 neighbourhood scan) | O(sum of the friends' degrees) |

## Build and run

Requirements: a JDK (tested with Temurin 21). No build tool and no external libraries.

**1. Fix the intentionally broken file (needed at the current `main`).** In `dsa_projects/SocialNetwork.java`, lines 2 and 5 should read:

```java
import java.util.*;
// ...
    private Map<String, Set<String>> friends;
```

Or restore the last compiling version: `git checkout c42abc2 -- dsa_projects/SocialNetwork.java`.

**2. Compile and run** from the repository root. The commands write classes to `build/` so they do not overwrite the `.class` files committed under `out/`.

Windows PowerShell 5.1:

```powershell
chcp 65001
javac -encoding UTF-8 -d build dsa_projects\SocialNetwork.java dsa_projects\SocialNetworkMainClass1.java
java "-Dstdout.encoding=UTF-8" -cp build dsa_projects.SocialNetworkMainClass1
```

bash:

```bash
javac -encoding UTF-8 -d build dsa_projects/SocialNetwork.java dsa_projects/SocialNetworkMainClass1.java
java -Dstdout.encoding=UTF-8 -cp build dsa_projects.SocialNetworkMainClass1
```

The program prints emoji. `chcp 65001` and `-Dstdout.encoding=UTF-8` (Java 18+) keep them readable in a Windows console; you can drop them elsewhere.

## Sample output

A real session: add `alice`, `bob` and `carol`, make `alice-bob` and `bob-carol` friends, then query. The menu lines are trimmed.

```text
✅ User alice added with bio: Loves Java
✅ User bob added with bio: Backend dev
✅ User carol added with bio: ML student
✅ alice and bob are now friends!
✅ bob and carol are now friends!
🤝 Mutual friends: [bob]            <- option 6 for alice, carol
✨ Friend suggestions: [carol]      <- option 7 for alice
📩 Message sent from alice to bob
📨 Messages for bob: [alice: Hi Bob]

🌍 Social Network:
👤 carol (ML student) -> [bob]
👤 bob (Backend dev) -> [carol, alice]
👤 alice (Loves Java) -> [bob]
👋 Exiting...
```

`HashMap` and `HashSet` do not keep insertion order, so the order of users and friends can differ.

## Project structure

```text
SOCIAL_NETWORK/
├── dsa_projects/
│   ├── SocialNetwork.java            # graph state and operations
│   ├── SocialNetworkMainClass1.java  # console menu (entry point)
│   └── dsa_projects/                 # stray copies of compiled classes and an empty aaa.py
├── out/dsa_projects/                 # committed .class files (build output)
├── a.java                            # unrelated Swing "Login Form" window, not wired to the network
├── tempCodeRunnerFile.java           # empty editor scratch file
└── Jenkinsfile                       # CI: javac build, smoke run, then posts the build log to a TRACE service
```

### About the Jenkinsfile

The pipeline checks out the repo, compiles the two `dsa_projects` classes into `out/`, and runs the app as a smoke test. In the `post` step it sends the build log to a TRACE backend at `http://localhost:8000/logs/jenkins`, polls `/logs/<id>/summary` for up to about 30 seconds, and writes the result into the Jenkins build description. It only works on a Jenkins agent that can reach that TRACE service. Note that the smoke test runs an interactive program with no input, so it exits with an exception that the `|| echo "Runtime done"` fallback hides.

## Limitations and next steps

- **No persistence.** Everything is in memory.
- **Input handling.** `scanner.nextInt()` throws `InputMismatchException` on non-numeric menu input and ends the program.
- **Messages do not require friendship.** Any two existing users can message each other.
- **Methods print instead of returning values,** which makes them hard to unit test. Returning results (for example `Set<String> mutualFriends(a, b)`) and printing in the menu class would fix that.
- **Suggestions are unranked.** Ranking friends of friends by the number of mutual friends would make them more useful.
- **Repository hygiene.** Compiled `.class` files, an empty Python file and an editor scratch file are committed. A `.gitignore` for `*.class` and `out/` would keep the repo clean.
- **No tests.** A JUnit suite for the graph operations is the obvious next step.
