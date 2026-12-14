---
title: 'Zero To Production in Rust'
date: '2026-12-25T06:00:00-05:00'
draft: false
tags: [rust, backend, web-development, programming, book-review]
---

![Zero To Production in Rust cover](images/cover.jpg)

Most of the time when I take book notes, I liberally include code examples and
cut most of the unnecessary chatter. In *Zero To Production in Rust*, the code
examples were plentiful, but most of the time when the author explained
something it was worth keeping. That's why my notes ended up over 13,000 lines
long, almost as long as the book itself. It's very much my kind of technical
book: single sentences of prose followed by big, clear code blocks, only
slowing down when there's a genuine subtlety that needs unpacking.

The book builds an email newsletter backend from scratch in `actix-web`, `sqlx`,
and PostgreSQL. Now, `actix-web` wouldn't be my first choice for a new Rust web
API today (`axum` has pretty much taken the crown), and returning "something
that implements `Responder`" instead of a simple `Request -> Response` function
felt a little over-engineered at first. That said, ~85% of the book is
framework-agnostic backend engineering: integration testing, database
migrations, structured telemetry, domain validation, error handling, auth,
idempotency, and background workers. Even Luca's decision to avoid `actix-web`'s
`#[get("/...")]` macros in favor of explicit `.route(...)` wiring transfers
cleanly to `axum`.

Early on, the testing and database setup alone made the book worth it. Coming
from Oracle and SQL Server, spinning up a brand-new logical Postgres database
and running all migrations for *every single integration test* sounded way too
heavyweight, until I watched `sqlx::migrate!` do it in milliseconds:

```rust
//! tests/api/helpers.rs
pub async fn configure_database(config: &DatabaseSettings) -> PgPool {
    let mut connection = PgConnection::connect_with(&config.without_db())
        .await
        .expect("Failed to connect to Postgres.");
    connection
        .execute(format!(r#"CREATE DATABASE "{}";"#, config.database_name).as_str())
        .await
        .expect("Failed to create database.");

    let connection_pool = PgPool::connect_with(config.with_db())
        .await
        .expect("Failed to connect to Postgres.");
    sqlx::migrate!("./migrations")
        .run(&connection_pool)
        .await
        .expect("Failed to migrate the database.");

    connection_pool
}
```

I also ended up really liking `sqlx`. It gives you all the compile-time
type-checking goodness of QueryDSL to prevent typos, except you just write the
SQL query instead of futzing around with query builders, and `sqlx::query!`
still uses real Postgres prepared-statement bind parameters (`$1`, `$2`, ...),
not string interpolation. Pair that with Rust's newtype pattern in the `domain`
module, where `SubscriberName` and `SubscriberEmail` keep a private `String`
field behind a `parse` constructor and expose `AsRef<str>`, and invalid inputs
become unrepresentable past the API boundary:

```rust
//! src/domain/subscriber_name.rs
#[derive(Debug)]
pub struct SubscriberName(String);

impl SubscriberName {
    pub fn parse(s: String) -> Result<SubscriberName, String> {
        let is_empty_or_whitespace = s.trim().is_empty();
        let is_too_long = s.graphemes(true).count() > 256;
        let forbidden_characters = ['/', '(', ')', '"', '<', '>', '\\', '{', '}'];
        let contains_forbidden_characters =
            s.chars().any(|g| forbidden_characters.contains(&g));

        if is_empty_or_whitespace || is_too_long || contains_forbidden_characters {
            Err(format!("{} is not a valid subscriber name", s))
        } else {
            Ok(Self(s))
        }
    }
}

impl AsRef<str> for SubscriberName {
    fn as_ref(&self) -> &str {
        &self.0
    }
}
```

I do wish the book had assumed familiarity with Luca's free *100 Exercises to
Learn Rust*. Starting with `panic!` on bad input and slowly building up to
`Result` and `TryFrom` felt tedious, though it turns out *Zero To Production*
was actually written first. The chapter pacing is also uneven: Chapters 8 and 9
breeze by in 30 to 40 pages, while Chapters 7 and 10 are 120 to 140-page
marathons (and Chapter 7 in particular feels like a grab bag, bolting
zero-downtime migrations and a long-overdue `tests/api/main.rs` refactor onto
`EmailClient`).

Where the book really shines is in the middle chapters on observability and
error handling. Chapter 4 walks you through why calling `.enter()` on a
`tracing` span inside an `async` function breaks across `.await` points in
production, and then hands you `#[tracing::instrument]`, which is honestly the
best use of a decorator I've seen: extract logging concerns out of the function
body entirely and sprinkle them around the signature. Chapter 8 then makes you
hand-roll 90 lines of `Debug`, `Display`, `Error::source()`, `From`, and
`ResponseError` before introducing `thiserror` and `anyhow`, leaving you with a
crisp mental model for when to use each:

```rust
//! src/routes/subscriptions.rs
#[derive(thiserror::Error)]
pub enum SubscribeError {
    #[error("{0}")]
    ValidationError(String),
    #[error(transparent)]
    UnexpectedError(#[from] anyhow::Error),
}

impl std::fmt::Debug for SubscribeError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        error_chain_fmt(self, f)
    }
}

impl ResponseError for SubscribeError {
    fn status_code(&self) -> StatusCode {
        match self {
            SubscribeError::ValidationError(_) => StatusCode::BAD_REQUEST,
            SubscribeError::UnexpectedError(_) => {
                StatusCode::INTERNAL_SERVER_ERROR
            }
        }
    }
}
```

As Luca frames it, the choice isn't really "applications use `anyhow`, libraries
use `thiserror`". It's about **intent**: use an enum when the caller needs to
react differently to different failures (returning `400` vs. `500`), and use
`anyhow::Error` with `.context(...)` when the caller just needs to give up and
preserve the full `Caused by:` chain in the logs.

The security and testing chapters (Chapters 9 and 10) had plenty of highlights
too, along with a few frustrations. `wiremock`'s `mount_as_scoped` (`MockGuard`)
and `TypedSession` (wrapping `actix_session::Session` so you never rely on
stringly-typed keys across handlers) were great patterns. Moving Argon2id
password verification into `tokio::task::spawn_blocking` also turned up a
classic Rust lifetime lesson: `PasswordHash<'a>` borrows `&'a str` slices
directly from the `Secret<String>` hash, so `PasswordHash::new` had to move
*inside* `verify_password_hash` on the blocking thread to satisfy
`spawn_blocking`'s `'static` bound.

On the flip side, having our first auth draft store cleartext passwords in the
database felt silly even as a stepping stone (even the interns know not to do
that), and by the end of Chapter 10 there were more than enough admin pages
that Luca should have picked a templating engine like `askama` or `maud` instead
of formatting raw HTML strings in handlers and asserting on them with blind
`assert!(html_page.contains(...))` checks. (Postmark also refused my
`@gmail.com` signup, so I swapped in Resend to finish the book.)

Chapter 11 wraps things up with Stripe-style HTTP idempotency and a
Postgres-backed background delivery worker. Defining custom Postgres composite
types (`header_pair[]`) and serializing raw `HttpResponse`s felt pretty hardcore
for a problem other frameworks solve with a decorator or `JSONB`, but watching
`INSERT ... ON CONFLICT DO NOTHING` inside a transaction turn Postgres's row
lock into a built-in mutex for concurrent retries was slick:

```rust
//! src/idempotency/persistence.rs
pub enum NextAction {
    StartProcessing(Transaction<'static, Postgres>),
    ReturnSavedResponse(HttpResponse),
}

pub async fn try_processing(
    pool: &PgPool,
    idempotency_key: &IdempotencyKey,
    user_id: Uuid,
) -> Result<NextAction, anyhow::Error> {
    let mut transaction = pool.begin().await?;
    let query = sqlx::query!(
        r#"
        INSERT INTO idempotency (
            user_id,
            idempotency_key,
            created_at
        )
        VALUES ($1, $2, now())
        ON CONFLICT DO NOTHING
        "#,
        user_id,
        idempotency_key.as_ref(),
    );
    let n_inserted_rows = transaction.execute(query).await?.rows_affected();
    if n_inserted_rows > 0 {
        Ok(NextAction::StartProcessing(transaction))
    } else {
        let saved_response = get_saved_response(pool, idempotency_key, user_id)
            .await?
            .ok_or_else(|| {
                anyhow::anyhow!("We expected a saved response, we didn't find it")
            })?;
        Ok(NextAction::ReturnSavedResponse(saved_response))
    }
}

pub async fn save_response(
    mut transaction: Transaction<'static, Postgres>,
    idempotency_key: &IdempotencyKey,
    user_id: Uuid,
    http_response: HttpResponse,
) -> Result<HttpResponse, anyhow::Error> {
    let (response_head, body) = http_response.into_parts();
    let body = to_bytes(body).await.map_err(|e| anyhow::anyhow!("{}", e))?;
    let status_code = response_head.status().as_u16() as i16;
    let headers = response_head
        .headers()
        .iter()
        .map(|(name, value)| HeaderPairRecord {
            name: name.as_str().to_owned(),
            value: value.as_bytes().to_owned(),
        })
        .collect::<Vec<_>>();

    sqlx::query_unchecked!(
        r#"
        UPDATE idempotency
        SET
            response_status_code = $3,
            response_headers = $4,
            response_body = $5
        WHERE
            user_id = $1 AND
            idempotency_key = $2
        "#,
        user_id,
        idempotency_key.as_ref(),
        status_code,
        headers,
        body.as_ref(),
    )
    .execute(&mut *transaction)
    .await?;
    transaction.commit().await?;

    let http_response = response_head.set_body(body).map_into_boxed_body();
    Ok(http_response)
}
```

When two identical requests race, the second request's `INSERT ... ON CONFLICT
DO NOTHING` automatically blocks on the first request's uncommitted row lock.
Once the first request saves the HTTP response and commits, the second wakes
up, sees `n_inserted_rows == 0`, and replays the exact saved response. Pair
that with `FOR UPDATE SKIP LOCKED` on the background delivery queue, and
everything stays consistent inside a single local ACID transaction without
needing distributed locks.

That race-condition handling is verified end-to-end in the integration test
suite, where `wiremock` delays the outbound email response while `tokio::join!`
fires two identical newsletter submissions at the same time:

```rust
//! tests/api/newsletter.rs
#[tokio::test]
async fn concurrent_form_submission_is_handled_gracefully() {
    // Arrange
    let app = spawn_app().await;
    create_confirmed_subscriber(&app).await;
    app.test_user.login(&app).await;

    Mock::given(path("/email"))
        .and(method("POST"))
        .respond_with(
            ResponseTemplate::new(200).set_delay(Duration::from_secs(2)),
        )
        .expect(1)
        .mount(&app.email_server)
        .await;

    // Act - Submit two newsletter forms concurrently
    let newsletter_request_body = serde_json::json!({
        "title": "Newsletter title",
        "text_content": "Newsletter body as plain text",
        "html_content": "<p>Newsletter body as HTML</p>",
        "idempotency_key": uuid::Uuid::new_v4().to_string(),
    });
    let response1 = app.post_publish_newsletter(&newsletter_request_body);
    let response2 = app.post_publish_newsletter(&newsletter_request_body);
    let (response1, response2) = tokio::join!(response1, response2);

    assert_eq!(response1.status(), response2.status());
    assert_eq!(
        response1.text().await.unwrap(),
        response2.text().await.unwrap()
    );

    app.dispatch_all_pending_emails().await;
    // Mock verifies on Drop that we have sent the newsletter email **once**
}
```

A few rough edges showed up toward the finish line: Luca was never all that
committed to strict red-green-refactor (letting tests sit red for 20 pages at a
time), a couple of imports like `sqlx::Executor` and `pub` modifiers were
omitted in Chapters 10 and 11 snippets, and the ending itself is pretty
anticlimactic. The tests finally pass, he lists a handful of exercises
(`n_retries`, idempotency key expiry, double-subscribe handling), and calls it
quits. Still, for a small self-published book with a full working repository
alongside it, the quality is remarkably high. If you want to learn how
production Rust backends are actually structured, tested, and observed, rather
than just web framework syntax, this one earns its reputation.

