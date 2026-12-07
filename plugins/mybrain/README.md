# myBrain plugin for Claude

myBrain turns what you save (files, notes, articles, videos, interviews and personal
memories) into a knowledge graph. This plugin connects Claude to your myBrain, so Claude
can search it, cite your own sources, follow how topics connect and keep new notes in it
when you ask.

## What you need

A myBrain account. myBrain is in controlled beta: sign in at [mybrain.ai](https://mybrain.ai)
or join the waiting list there. The plugin signs you in with OAuth the first time Claude
uses it; there is no key to copy.

## What it adds

- **The myBrain connector** (`https://mcp.mybrain.ai/mcp/`): tools to search passages and
  sources, explore the knowledge graph, recall the memories you saved in myBrain, read
  your myBrain chat history, ask myBrain for a synthesized answer, and add sources. If you
  already added myBrain as a connector, the plugin uses the same server, so you see one
  set of tools.
- **The `mybrain` skill**: when to reach for your brain, which tool to use first, how to
  cite what comes back, and how to save only what you asked to keep.

## Who writes `ask_mybrain` answers

`ask_mybrain` is the one tool where an AI model writes the answer. It sends your question,
with excerpts from your sources, to a language model, and returns what the model writes,
with citations. Which model, and who runs it, follows the processing mode you choose in
myBrain:

- **Private mode** (the default for new accounts): models that myBrain runs on its own
  infrastructure. Your question and your excerpts are not sent to an outside AI provider.
- **Public mode**: the model you choose in myBrain among those it offers from OpenAI,
  Anthropic and Google, run by that provider under a contract that forbids training on
  your data.

You can also name a model when you ask, within what your plan allows. Every answer says
which mode produced it (`processing_mode`). The other tools return your saved content as
it is; no model writes their answers.

## Install

- **Claude (web, desktop, mobile)**: find myBrain in the directory, under Customize,
  Plugins, and add it.
- **Claude Code**:

```bash
claude plugin marketplace add mybrain-ai/mcp
claude plugin install mybrain@mybrain
```

Then run `/mcp` and choose Authenticate for `mybrain`.

## Your data

Everything stays in your myBrain account. Claude receives only what a tool returns for
your request, and that answer then lives in your Claude conversation. New sources wait
for your approval by default; Claude adds one at once, or approves a pending one, only
when you ask it to. Memory imports and skills always wait for your approval in the
myBrain app. To disconnect, revoke the access in myBrain, under Settings, Connected Apps,
MCP Integrations.

- Privacy policy: https://mybrain.ai/privacy
- Terms of use: https://mybrain.ai/terms

## Support

Write to support@mybrain.ai, or open an issue at https://github.com/mybrain-ai/mcp/issues.
For privacy requests, write to privacy@mybrain.ai.
