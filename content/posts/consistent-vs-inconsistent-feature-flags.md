---
title: "Consistent vs inconsistent feature flags"
date: 2026-12-20T12:12:40Z
draft: false
showtoc: true
---

As software engineers, we often reduce the risk of a new feature by rolling it
out incrementally.

## Inconsistent flags

Imagine you're working on a new payment flow that routes to a different backend
provider. Payments and transactions are a very critical feature for any
business, and you probably don't want to roll this out to all customers at the
same time unless you have very few of them.

As such, you might end up doing something like this:

```rust
let percentage: u32 = configuration.new_payment_provider_percentage;
let roll: u32 = rand::random_range(0..100);
let enabled: bool = roll < percentage;

if enabled {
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
two payments successively, and the first may go through the new flow and the
second through the old flow.

For payments, this probably makes sense. If the customer has an issue with the
new provider for some reason, it's likely that they can retry and it will go
through the old provider. They're not stuck because they happen to be in the 1%
of the customer base that the feature has rolled out to.

## Consistent flags

For other features, like new products, you might want to use consistent feature
flagging instead. If the company is releasing a savings account, it would be a
poor experience to have it offered to you on one screen but then be told it
doesn't exist on another screen.

Instead, we can use a hash to get a consistent, random value for the customer:

```rust
let percentage: u32 = configuration.new_savings_account_percentage;
let customer_uid = Uuid::from_str("09919668-68ee-4444-867a-7e7663c2dbaa")?;

// use the hash of the `customer_uid` to determine feature state
let hash = seahash::hash(customer_uid.as_bytes());
let roll: u32 = (hash % 100) as u32;

// as before
```

This ensures that a customer always sees consistent behaviour whenever the flag
is evaluated. Instead of it being a dice roll for whether the feature is enabled
or not, we essentially roll a die at the start and then always provide the same
answer for the same customer.

As well as this, increasing the percentage keeps the already-enabled customers
seeing the new behaviour. With an inconsistent approach, they could still see
the old behaviour occasionally.

However, this does introduce another problem. If we use the same code in another
place, we'll compute the same value for the same customer when evaluating access
to another feature. This means that a customer who gets access to a new savings
account first might also get access to credit cards.

That might sound like a perk, but it means they're always the first to hit any
bugs. It leaves them as a constant guinea pig and means the same customers are
always in the first 1%. It doesn't allow us to test on a randomised population
each time.

## Different customers for each feature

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

## Conclusion

Which approach you choose comes down to one question: if something goes wrong,
can the customer simply try again and get a different outcome?

For something like a payment process, an inconsistent flag is often what you
want. Failures on the new provider can be followed by a retry on the old one, so
the customers in the rollout aren't stuck. The cost is that behaviour is harder
to reason about due to the randomness, so record the path each payment takes for
debugging.

For anything the customer experiences as a coherent whole, like a new product or
a redesigned screen, consistent flags are a better approach. Debugging can still
be difficult though, so you'll want a way of checking whether the feature flag
is enabled or not for a given customer.

The trade-off is that consistency also applies to bugs. Customers who are in the
rollout and hit a problem stay in the rollout, so you need a way to turn the
flag off quickly or exclude specific customers.

Pick based on whether a retry can save the customer, and when in doubt make it
easy to turn off.
