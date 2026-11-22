---
title: "The Rust Programming Language"
date: '2026-11-16T06:00:00-05:00'
draft: false
tags: [rust, programming, book-review]
---

![The Rust Programming Language cover](images/cover.jpg)

I just wrapped up *The Rust Programming Language*, specifically the
[Brown University interactive version](https://rust-book.cs.brown.edu), and the
sheer volume of notes I ended up taking says a lot about how much substance is
packed into it. It isn't often that an introductory language book doubles as a
long-term reference you know you'll keep returning to, but this one definitely
earns that spot, and I think it's easily the best starting point for anyone
serious about learning Rust.

The biggest strength of the book is how directly and thoroughly it tackles the
genuinely hard parts of the language. It doesn't hand-wave ownership, borrowing,
lifetimes, trait objects, or smart pointers. Instead of giving you a quick
overview and leaving you to battle the compiler on your own, it takes the time
to build a clear mental model of how the language manages memory.

The early chapters introduce ownership and borrowing from first principles,
contrasting brittle manual index tracking with safe string slices:

```rust
// Chapter 4 introduces ownership and borrowing by contrasting index tracking
// with safe string slices:
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

If there's any real annoyance, it's that the authors explain almost everything
from first principles, which means if you already have experience in other
languages, you'll spend some time skimming through exhaustive explanations of
elementary concepts that feel pretty self-explanatory. They definitely go into
too much detail on some of the easy stuff in the early chapters, but that's
easy enough to forgive once you get to the meat of what makes Rust unique.

By the middle of the book, you dive into smart pointers and interior
mutability, using `RefCell<T>` to mutate data behind an immutable borrow:

```rust
// Chapter 15 introduces interior mutability with RefCell<T> for mock objects
// where values must be mutated through an immutable reference:
pub trait Messenger {
    fn send(&self, msg: &str);
}

struct MockMessenger {
    sent_messages: RefCell<Vec<String>>,
}

impl MockMessenger {
    fn new() -> MockMessenger {
        MockMessenger {
            sent_messages: RefCell::new(vec![]),
        }
    }
}

impl Messenger for MockMessenger {
    fn send(&self, message: &str) {
        self.sent_messages.borrow_mut().push(String::from(message));
    }
}
```

Reading the Brown University edition felt like the right call, even if I'm only
comparing it against what I imagine the standard text would be like without the
interactive elements. The memory permission diagrams, which visually track
read, write, and own permissions as variables move through their lifetimes,
helped turn abstract borrow-checker rules into concrete states you can actually
picture.

The ownership quizzes and design inventories were tough, too. They aren't
multiple-choice softballs, and they demand precise reasoning about the exact
lines where borrows begin and end. Knowing they were constructed from real
stumbling blocks on Stack Overflow makes the difficulty understandable, even
when you get tripped up by a subtle edge case, and they really force you to
confront your misconceptions before you carry them into a real project.

By the time I finished the final project, building a multi-threaded web server
with a worker thread pool, I felt completely comfortable moving on to more
hands-on, project-driven material:

```rust
// The capstone project builds a multi-threaded web server with a worker
// thread pool and a channel-based job queue:
type Job = Box<dyn FnOnce() + Send + 'static>;

pub struct ThreadPool {
    workers: Vec<Worker>,
    sender: Option<mpsc::Sender<Job>>,
}

struct Worker {
    id: usize,
    thread: Option<thread::JoinHandle<()>>,
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        let thread = thread::spawn(move || loop {
            let message = receiver.lock().unwrap().recv();

            match message {
                Ok(job) => {
                    job();
                }
                Err(_) => {
                    break;
                }
            }
        });

        Worker {
            id,
            thread: Some(thread),
        }
    }
}
```

Overall, it's a demanding book, but it's a remarkably effective foundation. If
you can sit through the elementary explanations with a little patience, it gives
you the conceptual grounding you need to stop fighting the compiler and
actually start building things in Rust.

Full [book notes](https://github.com/llcawthorne/book-notes/blob/main/rust/trpl/book-notes.md).
