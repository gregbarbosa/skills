# Worked examples

Five reports in the output format. They show every verdict, including the rare one.

---

## 1. National vehicle registry — Clean

**What it keeps.** One row per vehicle: plate, make, current owner name and address. It joins a
plate to a home address. It gives the operator the ability to resolve a sighting into a person.

**In other hands.** A hostile police force uses it to trace a car seen at a protest. An insider
looks up the address of one named person. A buyer of the data set builds a marketing list by
vehicle value.

**Cost gap.** The harmful use needs a sighting first. Somebody must place a camera, read a
plate, and then query. Normal use needs only the plate that is already on the vehicle. The
harmful path costs a separate surveillance system.

**Gains.** Theft recovery, insurance, road safety, and tax enforcement. A design that keeps no
owner link loses almost all of that.

**Verdict.** Clean.

**Changes.** Log every lookup with the name of the officer. Show each owner their own lookup
history once a year.

---

## 2. Team productivity dashboard — Reduce

**What it keeps.** Per-person, per-day commit counts, review latency, and active hours from IDE
telemetry. It keeps 3 years of history. It joins working hours to identity.

**In other hands.** A new manager ranks the team and cuts the bottom 10 percent on a metric
that nobody agreed to. A lawyer subpoenas the active-hours table in an unfair-dismissal case
and reads it as evidence of illness or of a second job.

**Cost gap.** The harmful result is one `GROUP BY user_id ORDER BY commits` query. It costs
nothing. The gap is zero.

**Gains.** The stated gain is to find blocked work. That needs the team-level trend, not the
per-person history.

**Verdict.** Reduce.

**Changes.** Drop `user_id` after aggregation; keep team-level counts only. Cut retention from
3 years to 60 days. Delete the `active_hours` field. Publish the schema to the team.

---

## 3. Agent that reads your email and keeps a summary index — Reduce

**What it keeps.** A searchable index of every message: sender, topic, extracted entities, and
a summary. It joins your contacts, your finances, your health, and your travel into one place
that answers questions in plain language. The original mailbox never did this.

**In other hands.** The index is a better target than the mailbox, because it is small and
already summarised. One stolen copy answers "what is this person worried about" in seconds. A
court order for "the index" costs far less than a court order for 200,000 messages.

**Cost gap.** The whole value of the index is fast answers about a person. That is also the
whole value to an attacker. The gap is near zero.

**Gains.** Real, and large, for the single user. The gain does not need a server copy.

**Verdict.** Reduce.

**Changes.** Keep the index on the device and encrypt it at rest with a user-held key. Never
sync it. Expire summaries after 90 days. Give a one-command delete. Do not send message text to
a third-party model without a per-query prompt.

---

## 4. Sexuality field in a public health database — Reduce

**What it keeps.** One row per citizen with a sexuality field, held for the life of the record.

**In other hands.** A government with opposite values selects the field and gets a complete
list. No further work is needed. Terence Eden's post is exactly this case.

**Cost gap.** None. The harmful query and the planning query are the same query.

**Gains.** Real: sexual health service planning and school capacity. The planners need counts,
not names. A voluntary, anonymous survey gives them the same counts.

**Verdict.** Reduce. The goal survives without the per-citizen record, so the label is Reduce
even though the answer to "add this field?" is no.

**Changes.** Do not add the field to the citizen record. Run an anonymous sample survey instead.
Publish counts by region. Never store the individual answer next to an identity.

---

## 5. Individual offence-risk ranking for police — Do not build

**What it keeps.** A daily score per named person, from postcode, family arrest history, and
school exclusion records. It produces a top-100 list of people for officers to attend to.

**In other hands.** The next commissioner changes the threshold and the list grows. The list is
already a list of people to treat differently, so a hostile owner needs no new capability at
all. One officer uses it to justify a stop that had no other basis.

**Cost gap.** None, and no design change creates one. The output of the system is the harm.

**Gains.** Stated: better use of officer time. The inputs are proxies for poverty and for
ethnicity, so the ranking mostly reproduces existing arrest patterns.

**Verdict.** Do not build. This is the rare case. The deliverable is a list of individuals to
target, and no aggregate version delivers that goal, because the goal *is* the list.

**Changes.** None that save it. Replace the goal: use area-level demand forecasting to place
patrols and services, with no person-level score and no named list.
