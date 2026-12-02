# Tyler Greaves

I study computer science at UNC–Chapel Hill. I build APIs that sync data across devices and tools that run AI models locally. I’m looking for a backend, applied AI, or software engineering internship.

[Visit my portfolio](https://opal.ils.unc.edu/~tgreaves/home/)

## [ManaScribe](https://tylergreaves.com/manascribe/)

I built ManaScribe to answer questions like “Can I build a Teysa Karlov Commander deck for $75?” The live app runs on Hostinger with free-tier Gemini, without my laptop. My Node.js server searches a 36,405-card Scryfall snapshot and ranks cards by synergy and tracked prices. It validates 100-card Commander lists against format, color identity, copy limits, and budget rules. Firebase handles email/password and Google sign-in, with account-owned decks and searches and explicitly confirmed browser imports. The current suite passes 160 tests.

[See the $20 deck-building test](https://github.com/tgreaves72/ManaScribe/blob/eb08aa8d58b1a3e7168cf11d7b702b23b59943b0/test/workspace.test.js#L66-L72) · [Read the local-model benchmarks](https://github.com/tgreaves72/ManaScribe/blob/main/docs/model-benchmark.md) · [Review the cloud deployment](https://github.com/tgreaves72/ManaScribe/blob/main/docs/hostinger-migration.md)

## [TgTop](https://github.com/tgreaves72/TgTop)

I built a FastAPI workspace so I can edit the same tasks at home and at school. If my home PC saves a change and my laptop sends an older edit, the API flags the conflict and returns the saved task. Once I resolve the edit, both devices see the same version.

[Follow the two-device sync test](https://github.com/tgreaves72/TgTop/blob/c8a6512c05a1e1a0f90ac5ba12080a7bd4b28660/tests/test_cloud_devices.py#L4-L22)

## [HypeMan](https://github.com/tgreaves72/HypeMan)

Kieran Schmitt built this Chrome companion. On the release branch, I added an offline study library. I can turn a saved passage into a flashcard, follow it back to its source, and rate my recall to schedule the next review.

[See my study-library commit](https://github.com/tgreaves72/HypeMan/commit/377c92cbc6593220917741d077668b68f1b57569) · [Walk through a flashcard review](https://github.com/tgreaves72/HypeMan/blob/377c92cbc6593220917741d077668b68f1b57569/README.md#keep-useful-work-and-practice-recalling-it)
