<p align="center"><img src=".github/header.svg" alt="blood-elevate: Administrator rights on Windows, over a private channel" width="100%"></p>

# blood-elevate

[![CI](https://github.com/msalexms/blood-elevate/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-elevate/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-elevate?color=d3202f)](https://github.com/msalexms/blood-elevate/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platform: Windows](https://img.shields.io/badge/platform-Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-elevate.svg)](https://bloodpkg.org/pkg/msalexms/blood-elevate/)

**A second process with administrator rights, and a private channel to tell it what to do.**

Windows can't raise the rights of a program that already runs. So a program that needs them for one thing starts another process, Windows asks the person (UAC), and both talk through a pipe. This library is that start and that pipe. Your program stays without rights, and only the small part that needs them has them.

## Features

- `start` runs a program as administrator and gives back the channel to it. If the person says no, the error says so.
- Frames in both directions: a kind, that you choose, and up to 1 MiB of bytes. Longer data goes in several.
- Nothing in a `Link` waits, so it fits in the loop of a GUI or a terminal, without threads.
- Each side sees when the other one closes or ends, after reading what came before.
- Only the process that was started can join the channel.

## Install

Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.1.0`](https://github.com/msalexms/blood-elevate/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "elevate", source: .Git { url: "https://github.com/msalexms/blood-elevate", tag: "v0.1.1" }, allow_ffi: true }
]
```

Then run `blood pkg lock`. The dependency needs `allow_ffi: true` for the system functions listed in its `package.blood`.

## Quick start

A program that starts itself again as administrator, and asks that second process whether it has the rights:

```blood
namespace app

const ASK: u8 = 1
const ANSWER: u8 = 2

fn main() -> u8 needs { std.sys.Clock, std.sys.Env, std.sys.Process, std.sys.Random, std.sys.Stdio } fails { elevate.ElevateError, std.sys.IoError } {
    provide { elevate.ElevateSys } {
        if std.sys.Env.arg(0) is .Some(word) && word == "--helper" {
            helper(std.sys.Env.arg(1) ?? "")?
            return 0
        }
        let link = elevate.start(std.sys.Process.self_path()?, ["--helper"])?
        link.send(ASK, [])
        while !link.is_gone() { // the loop of your program
            if !link.turn() { std.sys.Clock.sleep(std.time.millis(5)) }
            if link.next() is .Some(frame) {
                std.sys.Stdio.write_out(frame.data.view_of())?
                break
            }
        }
        link.close()
    }
    0
}

/// Runs as administrator.
fn helper(name: str) needs { elevate.ElevateSys, std.sys.Clock } fails { elevate.ElevateError } {
    let link = elevate.join(name)?
    while !link.is_gone() {
        if !link.turn() { std.sys.Clock.sleep(std.time.millis(5)) }
        if link.next() is .Some(frame) && frame.kind == ASK {
            link.send(ANSWER, std.bytes.of_str("administrator: ${elevate.is_elevated()}\n"))
        }
    }
    link.close()
}
```

## Guide

### The loop

`send` only queues a frame. `turn` sends what fits, takes what has come and says whether something moved: when nothing did, rest a few milliseconds. Then take the frames with `next` until it gives `.None`. If you send much, look at `waiting` first: over `ENOUGH` the other side isn't keeping up.

### The helper

The name of the channel is the last argument of the program that `start` runs. Give it to `join`. When `is_gone` says yes the other side has closed or ended, so end too: nothing should go on as administrator without its owner.

### Security

- The helper does what comes through the channel with full rights. Make its frames as narrow as you can: "write this setting" and not "run this".
- The pipe has a random name of 128 bits, exists once, takes one client and no other computers. `start` compares the number of the process that joins with that of the one it started, and refuses any other.
- The helper joins with `SECURITY_IDENTIFICATION`: the other side can ask who it is, but not act as it.
- `join` refuses any name that isn't of one of these channels. It can't know who made it: any program of the person can start your helper, and Windows then asks the person first.

### Testing without the prompt

`start` is `offer`, the prompt and `accept`. For a test, call `offer`, start your helper in the usual way with the `name`, and `accept` it by the number of its process.

## API

| API | What it does |
| --- | --- |
| `start(program, args)` | Runs `program`, by its full path, as administrator, with the name of the channel after `args`. Waits for the person, and then up to 20 seconds for the program to join |
| `join(name)` | The other end, in the program that was started |
| `is_elevated()` | Whether this process has the rights already |
| `Link.send(kind, data)` | Queues a frame |
| `Link.waiting()`, `ENOUGH` | How many bytes are queued, and when that is a lot |
| `Link.turn()` | Sends and takes what it can. Whether something moved |
| `Link.next()` | The next whole `Frame { kind, data }` |
| `Link.is_gone()` | The other side closed or ended |
| `Link.finish(ms)` | Sends what is queued, for that long at most, and closes |
| `Link.close()` | Closes now |
| `offer()`, `Offer.accept(id, process)`, `Offer.close()` | The parts of `start`, for a process started in another way |
| `ElevateError { message, refused }` | What went wrong, in words, and whether the person said no |
| `ElevateSys` | The system calls: `provide` it once, and name it in `needs` |

## Platforms

Windows 10 or later. It compiles on Linux, so that a program for both can use it, but there `is_elevated` says no and the rest fails with an error. The channel is tested on Windows 11; the prompt itself can't be tested without a person. CI checks that it compiles on Linux.

## Limits

- The program that `start` runs begins with its window hidden.
- Both ends are for one thread each.

## Development

```sh
blood test
```

## Related

- [blood-childproc](https://github.com/msalexms/blood-childproc): child processes with the same rights, with pipes that never make the caller wait.

## Licence

MIT, see [LICENSE](LICENSE).
