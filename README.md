# Tyler Greaves

I build APIs that sync data across devices and tools that run AI models locally. I am computer science student at UNC-Chapel Hill, and I have a background in data science.  

[Visit my portfolio](https://tylergreaves.com)

## Public Work

[ManaScribe](https://tylergreaves.com/manascribe/)

I built ManaScribe to answer questions like “Can I build a Teysa Karlov Commander deck for $75?” The live app runs on Hostinger with free-tier Gemini, without my laptop. My Node.js server searches a 36,405-card Scryfall snapshot and ranks cards by synergy and tracked prices. It validates 100-card Commander lists against format, color identity, copy limits, and budget rules. Firebase handles email/password and Google sign-in, with account-owned decks and searches and explicitly confirmed browser imports. The current suite passes 160 tests.

[See the $20 deck-building test](https://github.com/tgreaves72/ManaScribe/blob/eb08aa8d58b1a3e7168cf11d7b702b23b59943b0/test/workspace.test.js#L66-L72) · [Read the local-model benchmarks](https://github.com/tgreaves72/ManaScribe/blob/main/docs/model-benchmark.md)
