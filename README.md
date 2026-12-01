# Tyler Greaves

I study computer science at UNC–Chapel Hill. I build APIs that sync data across devices and tools that run AI models locally. I’m looking for a backend, applied AI, or software engineering internship.

[Visit my portfolio](https://opal.ils.unc.edu/~tgreaves/home/)

## [ManaScribe](https://github.com/tgreaves72/JankBot)

I built ManaScribe to answer questions like “Can I build a Teysa Karlov Commander deck for $75?” A local model interprets the request. My Node.js server ranks Magic cards from Scryfall. It checks that the list has 100 eligible cards within the commander’s color identity, respects copy limits, and stays within budget at tracked prices.

[See the $20 deck-building test](https://github.com/tgreaves72/JankBot/blob/eb08aa8d58b1a3e7168cf11d7b702b23b59943b0/test/workspace.test.js#L66-L72) · [Read the benchmarks behind my model choice](https://github.com/tgreaves72/JankBot/blob/main/docs/model-benchmark.md)

## [TgTop](https://github.com/tgreaves72/TgTop)

I built a FastAPI workspace so I can edit the same tasks at home and at school. If my home PC saves a change and my laptop sends an older edit, the API flags the conflict and returns the saved task. Once I resolve the edit, both devices see the same version.

[Follow the two-device sync test](https://github.com/tgreaves72/TgTop/blob/c8a6512c05a1e1a0f90ac5ba12080a7bd4b28660/tests/test_cloud_devices.py#L4-L22)

## [HypeMan](https://github.com/tgreaves72/HypeMan)

Kieran Schmitt built this Chrome companion. On the release branch, I added an offline study library. I can turn a saved passage into a flashcard, follow it back to its source, and rate my recall to schedule the next review.

[See my study-library commit](https://github.com/tgreaves72/HypeMan/commit/377c92cbc6593220917741d077668b68f1b57569) · [Walk through a flashcard review](https://github.com/tgreaves72/HypeMan/blob/377c92cbc6593220917741d077668b68f1b57569/README.md#keep-useful-work-and-practice-recalling-it)
