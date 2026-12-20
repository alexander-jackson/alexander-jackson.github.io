---
title: "Consistent vs inconsistent feature flags"
date: 2026-12-20T12:12:40Z
draft: true
showtoc: true
---

As software engineers, we often reduce the risk of a new feature by rolling it
out incrementally.

Imagine you're working on a new payment flow that routes to a different backend
provider. Payments and transactions are a very critical feature for any
business, and you probably don't want to roll this out to all customers at the
same time unless you have very few of them.

As such, you might end up doing something like this:

```rust
let percentage: u32 = configuration.new_payment_provider_percentage;
let roll: u32 = rand::random_range(0..100);

if roll < percentage {
    // use the new provider
} else {
    // use the old provider
}
```

This allows you to route 1% of payments to the new provider and handle 99% of
them through the old flow which you know already works. If there are issues in
the new flow, they're only affecting a small portion of the customer base. If
there aren't, you can incrementally increase the percentage to roll it out to
more of them.

The code above represents an inconsistent feature flag. One customer might make
2 payments successively, and one may go through the new flow and one through the
old flow.

For payments, this probably makes sense. If the customer has an issue with the
new provider for some reason, it's likely that they can retry and it will go
through the old provider. They're not stuck because they happen to be in the 1%
of the customer base that the feature has rolled out to.

For other features, like new products, you might want to use consistent feature
flagging here instead. If the company is releasing a savings account, it would
be a poor experience to have it offered to you on one screen but then be told it
doesn't exist on another screen.

Instead, we could seed the random number generator with information about the
customer:

```rust
let percentage: u32 = configuration.new_savings_account_percentage;
let customer_uid = Uuid::from_str("09919668-68ee-4444-867a-7e7663c2dbaa")?;

// seed with the hash of the identifier
let hash = seahash::hash(customer_uid.as_bytes());
let mut rng = SmallRng::seed_from_u64(hash);
let roll: u32 = rng.random_range(0..100);

// as before
```

This ensures that a customer always sees consistent behaviour whenever the flag
is evaluated. Instead of it being a dice roll for whether the feature is enabled
or not, we essentially roll a die at the start and then always provide the same
answer for the same customer.

However, this does introduce another problem. If we use the same code in another
place, we'll compute the same value for the same customer when evaluating access
to another feature. This means that a customer who gets access to a new savings
account first might also get access to credit cards.

While this sounds great for the customer, it leaves them as a constant guinea
pig and means we always expose features to the same customers at the same
intervals. It doesn't allow us to test on a randomised population each time.

To resolve this, we can include the name of the feature flag in the hash:

```rust
let hash = {
    let mut hasher = SeaHasher::new();

    hasher.write(b"savings account");
    hasher.write(customer_uid.as_bytes());

    hasher.finish()
};

// as before
```

This means that for a different feature, we'll target different subsets of the
customer base for the same percentages.
