Software maker, speaker, performance connoisseur. I like building products that customers love. I care about solving the problems that matter to them.

Currently I work on Datadog Test Optimization product that makes your tests go brr 🏎️

## What I created

### Ruby library for Datadog Test Optimization
[datadog-ci-rb](https://github.com/DataDog/datadog-ci-rb)

It helped our customer to cut CI time from 40 minutes to 9, improve build success from <50% to 95.4%, bring flaky tests down from hundreds to almost none, and halve compute costs. For this library I created extremely low overhead [test impact analysis tool](https://github.com/DataDog/datadog-ci-rb/blob/main/ext/datadog_ci_native/datadog_cov.c) that enables selective test runner that deterministically skips irrelevant tests.

### Datadog Test Parallelization
[Docs](https://docs.datadoghq.com/cicd/features/test_parallelization/)  | [ddtest CLI](https://github.com/DataDog/ddtest)

Working with customers using Test Impact Analysis, I noticed that skipping tests didn’t always make their parallel CI pipelines faster or cheaper. I took it from “we should fix this” to a product running in customers’ CI pipelines - talking to customers, figuring out what to build, building it, and helping them get started. Along the way, I built [ddtest](https://github.com/DataDog/ddtest), the test planner and runner that makes it work.

Seeing customers [share their results and say thanks](https://www.linkedin.com/feed/update/urn:li:activity:7475845857163112449/) tells me this was worth building.

### AI harness and verification loop for Datadog SDKs
Using AI to write code, I found myself becoming its manual QA. So I built a robust verification loop across our SDKs, giving agents the context, specs, and tools to check their own work.

That opened up more uses for AI across the team and beyond engineering. The harness now handles SDK development tasks, answers product questions, and helps customer support investigate issues through Slack. With my guidance, a colleague used it to build a new [Rust SDK](https://github.com/DataDog/dd-test-rs) from scratch in a few weeks.

## Talks
- [When can you skip a test? Tracking test impact @ RubyKaigi 2026](https://rubykaigi.org/2026/presentations/anmarchenko.html)

## Writing
- [How we built a Ruby library that saves 50% in testing time @ Datadog](https://www.datadoghq.com/blog/engineering/ruby-test-impact-analysis/)

## About my work
- [Test Better, Build Better: The Betterment Approach](https://www.youtube.com/watch?v=8uuZH-V6rbo) - how Betterment tamed their CI using Datadog Test Optimization and the client library I built
- 🇯🇵 [mov: Faster CI and lower costs with Test Impact Analysis](https://note.com/lawrie_6strings/n/n25805ff7ebfc) - mov reports 44% lower CI costs per run and about $890/month saved on GitHub Actions, or $441/month after Datadog bill
- [mov's feedback on ddtest](https://github.com/DataDog/ddtest/issues/67#issuecomment-4560517662) - how ddtest and TIA halved backend-test time on pull requests
- 🇯🇵 [Timee: Why we stopped running every test on every PR](https://tech.timee.co.jp/entry/2026/08/07/164910) - how Timee sped up feedback for its Rails API using TIA
- 🇯🇵 [Nulab: Test Impact Analysis in the age of AI](https://cloudnativedays.jp/sessions/3297) - a customer talk at CloudNative Days Winter 2026, with [slides](https://speakerdeck.com/k6s4i53rx/getting-started-datadog-test-impact-analysis) that also point to my RubyKaigi talk
- [Adventures in garbage collection](https://shopify.engineering/adventures-in-garbage-collection) - how we chased down the issue that destroyed our p99 latency at Shopify

## Where I worked
- 🐶 [Datadog](https://github.com/DataDog) 
- 🛍️ [Shopify](https://github.com/Shopify): led a team of 3 backend developers to build order management functionality for the [Shopify Bundles](https://shopify.dev/docs/apps/build/product-merchandising/bundles) app. I also performed a deep dive on performance issues and discovered a [garbage collection](https://shopify.engineering/adventures-in-garbage-collection) problem in Shopify's monolith.
