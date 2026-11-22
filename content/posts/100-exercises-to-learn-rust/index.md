---
title: "100 Exercises to Learn Rust"
date: '2026-11-23T06:00:00-05:00'
draft: false
tags: [rust, programming, book-review]
---

![100 Exercises to Learn Rust cover](images/cover.jpg)

[*100 Exercises to Learn Rust*](https://rust-exercises.com/100-exercises/) by
Luca Palmieri was easily the most effective, hands-on resource I encountered
while learning Rust. While *Rustlings* has its place for drilling isolated
compiler errors, its exercises often feel too trivial and fragmented to build
genuine architectural intuition. Luca's course, by contrast, anchors the
language mechanics to a continuous, realistic project that forces you to
grapple with how Rust features fit together in practice. (Working through it in
RustRover with inline AI completion turned off also kept me honest, since I
had to actually reason through every borrow-checker error myself.)

The running project, building a ticket management system, was great motivation.
Virtually every software developer has professional experience living inside
ticket trackers, making the problem domain immediately intuitive without
requiring any domain onboarding. We certainly didn't build Jira; the domain
model stayed intentionally lean with titles, descriptions, IDs, and statuses.
That lightweight scope was an asset rather than a drawback: it gave just enough
structural meat to naturally motivate constructor validation, state transitions,
collection trade-offs (`Vec` to `HashMap` to `BTreeMap`), `Index` and `IndexMut`
mechanics, and eventually multi-threaded client-server channels without getting
bogged down in domain trivia:

```rust
// Chapter 3 starts with basic struct encapsulation and invariant validation:
pub struct Ticket {
    title: String,
    description: String,
    status: String,
}

impl Ticket {
    pub fn new(title: String, description: String, status: String) -> Self {
        if title.is_empty() || title.len() > 50 {
            panic!("Title must not be empty and cannot exceed 50 bytes");
        }
        if description.is_empty() || description.len() > 500 {
            panic!("Description must not be empty and cannot exceed 500 bytes");
        }
        if status != "To-Do" && status != "In Progress" && status != "Done" {
            panic!("Only `To-Do`, `In Progress`, and `Done` statuses are allowed");
        }
        Ticket { title, description, status }
    }

    pub fn title(&self) -> &str {
        &self.title
    }
}
```

I know Luca also has a dedicated *Build Your Own Jira with Rust* workshop, and I
wonder if that repository builds out a more fully functional system. Given how
clean and approachable his explanations and architectural style are, it's
definitely something I want to skim on GitHub.

Where this resource really shines is as a companion to
[*The Rust Programming Language* (TRPL)](https://rust-book.cs.brown.edu).
TRPL is indispensable for theory and foundational language semantics, but it
is theory-heavy and its hands-on projects are sparse. *100 Exercises* fills
that exact void. It bridges the gap between reading about ownership and
actually fighting the borrow checker across thread boundaries, interior
mutability (`RefCell`, `Mutex`, `RwLock`), and scoped threads.

Chapter 7 (Threads) was the highlight of the second half, even if its ending
felt a little anti-climactic: after spending nearly the entire chapter building
out a channel-based client/server architecture, the final exercise swaps it out
entirely for `Arc<RwLock<TicketStore>>`:

```rust
// Chapter 7 builds out a multi-threaded client-server architecture using channels:
enum Command {
    Insert {
        draft: TicketDraft,
        response_channel: SyncSender<TicketId>,
    },
    Get {
        id: TicketId,
        response_channel: SyncSender<Option<Ticket>>,
    },
}

pub struct TicketStoreClient {
    sender: SyncSender<Command>,
}

impl TicketStoreClient {
    pub fn insert(&self, draft: TicketDraft) -> Result<TicketId, OverloadedError> {
        let (response_sender, response_receiver) = std::sync::mpsc::sync_channel(1);
        self.sender
            .try_send(Command::Insert {
                draft,
                response_channel: response_sender,
            })
            .map_err(|_| OverloadedError)?;
        Ok(response_receiver.recv().unwrap())
    }
}
```

In Go or Elixir, the channel implementation would have been the final word, so
pivoting to locks at the last minute felt abrupt, and we barely got to spend any
time with that final concurrent design before moving on. Still, it drove home an
important Rust distinction: because `Send` and `Sync` guarantee
data-race freedom at compile time, `Arc<RwLock<T>>` is often the cleaner,
lower-overhead choice for shared in-memory state, leaving channels for work
queues and decoupled tasks:

```rust
// The final concurrent iteration swaps out channels for an in-memory lock:
#[derive(Clone)]
pub struct TicketStore {
    tickets: Arc<RwLock<BTreeMap<TicketId, Ticket>>>,
}

impl TicketStore {
    pub fn new() -> Self {
        Self {
            tickets: Arc::new(RwLock::new(BTreeMap::new())),
        }
    }

    pub fn get(&self, id: TicketId) -> Option<Ticket> {
        let store = self.tickets.read().unwrap();
        store.get(&id).cloned()
    }
}
```

Chapter 8 (Futures), by comparison, felt much thinner. Instead of continuing to
evolve `TicketStore`, it drops down to small, contrived `TcpListener` echo
examples (even looping back to threads via `spawn_blocking`), and leaves async
primitives like `Semaphore` and `tokio::sync` channels as concepts rather than
real exercises. You come away with the core mental model (`Future` state
machines, `Send` across `.await` yield points, async-aware locks, and
cancellation), but not much muscle memory.

The book wraps up with a Final Challenge to put an HTTP API in front of the
ticket store. I really liked that Luca provided the spec as a `requests.http`
file rather than rigid unit tests, because it gives you a clear contract while
leaving the implementation completely open. Rather than guessing my way through
`axum`, `serde`, and `tokio` all at once, though, I'm shelving the Final
Challenge for now and heading straight into Luca's *Zero to Production in Rust*.
Once I have a proper foundation in Tokio and Rust web services, I'll come back
and tackle it from a place of knowledge rather than trial and error.

Full [book notes](https://github.com/llcawthorne/book-notes/blob/main/rust/100-exercises/book-notes.md).
