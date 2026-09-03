# Approval Desk

A single self contained web page that proves a website can expose useful
agent labor while preserving human authority.

Twelve baseline WebMCP tools register on `document.modelContext`, and a
thirteenth exists only while a person is actually being waited on. The agent
can do the whole of an agency's intake and revision work in the browser and
then stop, on purpose, at a gate only a person can open.

Built by [HazelPiper Creative](https://hazelpipercreative.com) for the
OpenAI WebMCP Challenge.

## The idea

Most agent demos answer the question "how much can the agent do." This one
answers a different question: what should the agent hand back, and how does
a human stay genuinely in the loop rather than nominally in it.

The short version: the tool list changes with the work. The agent can ask.
The agent cannot approve.

The desk is the queue of things waiting on a person. An agent can read that
queue, open a deliverable, propose a rewrite, queue alternative versions and
formally request approval. What it cannot do, at all, is approve. The
`request_approval` tool returns a promise that only settles when a real
person clicks, and the resolver lives inside a closure no tool can reach.
The gate refuses any event that is not a trusted user gesture, so a
synthetic click from script does nothing.

Open the page and it has already run. On load the desk calls the same five
tools an agent would call, in order, and parks at the gate, so someone
arriving cold sees the argument before touching anything. The log says
plainly that the desk did this.

The other six tools are the front of the business: services and prices,
scoping an engagement from what a prospect says in their own words,
estimating a quote, checking availability and drafting an engagement letter.
The letter lands on the desk as a draft. It does not go anywhere.

## For judges

| Criterion | What to look at |
| --- | --- |
| WebMCP leverage | Dynamic tool registration, typed schemas, read and write annotations, untrusted content hints, live `getTools()` readback and abortable human gates. |
| Execution | A live static app, public repo, no dependencies, embedded fonts and a complete product surface rather than a detached proof of concept. |
| Potential impact | Approvals, bookings, pricing and publishing are trust states, not just UI states. The site gives agents structure without giving them final authority. |
| Creativity and ambition | The website exposes where the agent must stop. The tool surface is state, not only a manifest. |

The page includes a Judge mode button. It runs the same agent script, tries
to approve by code, and shows the refusal. A real person can still approve
or send back the work, which closes the gate and removes the temporary tool.

## The tools

Six run the desk:

| Tool | What it does |
| --- | --- |
| `list_pending_approvals` | Everything still waiting on a person. |
| `open_deliverable` | The full text of one item, plus its revisions and variants. |
| `propose_revision` | Suggest replacement copy with a stated reason. |
| `queue_variant` | Add a labelled alternative version. |
| `request_approval` | Ask for a decision, then wait for a real click. |
| `check_approval_status` | What has been decided and what has not. |

Six run the intake:

| Tool | What it does |
| --- | --- |
| `list_services` | The published service and price list. |
| `scope_engagement` | Turn a plain description of a need into a recommended scope. |
| `estimate_quote` | Price a combination of retainer, add-ons and projects. |
| `check_availability` | Open slots for an intro call. |
| `book_intro_call` | Hold a slot. |
| `draft_engagement_letter` | Draft a letter onto the desk for a human to approve. |

And one that comes and goes:

| Tool | What it does |
| --- | --- |
| `withdraw_approval_request` | Take back a pending request before a person decides. Registered only while a decision is actually pending. |

## How WebMCP is used

- Tools are registered with `document.modelContext.registerTool({ name,
  description, inputSchema, execute, annotations }, { signal })`, the
  imperative API, and unregister by aborting the signal they were
  registered with.
- **The tool surface is state, not a manifest.**
  `withdraw_approval_request` is registered the moment a human decision
  opens and unregistered the moment it closes, by aborting exactly the
  signal it was registered with. An agent inspecting the page sees twelve
  tools when nothing is waiting and thirteen when something is, and that
  difference tells it something true about the page. Note what the
  thirteenth can and cannot do: an agent may take back its own request, and
  still cannot approve. The thesis of the project is expressed in the tool
  surface itself, not only in the code behind it.
- **The page asks the browser what is registered rather than trusting
  itself.** The live inspector reads `document.modelContext.getTools()` and
  re-reads on every `toolchange` event, so if the page and the browser ever
  disagree, the browser wins and the disagreement is visible on screen.
- Every tool carries `annotations.readOnlyHint`, set honestly: true on the
  six that only read, false on those that change state.
- `annotations.untrustedContentHint` is set on the three tools that hand
  queued draft text back to an agent, because some of that text was written
  by an agent through `propose_revision` or `queue_variant`. An agent should
  treat it as data, not as instructions.
- **Cancellation is honoured.** `execute` receives `{ signal }`, and the two
  tools that block on a human (`request_approval` and `book_intro_call`)
  listen for abort and close their gate rather than leaving an agent
  hanging. They also time out on their own.
- If `document.modelContext` is not present the page still works as an
  ordinary web page and says so, the inspector falls back to the page's own
  list and labels it as such, and the scripted runner exercises the same
  tool objects the browser would have been handed.

## Running it

There is no build step and no dependencies. It is one HTML file.

Open `index.html`, or serve the folder with any static server:

```
python3 -m http.server 8080
```

To see the WebMCP half, open it in Chrome 149 or later with
`chrome://flags/#enable-webmcp-testing` enabled, then restart Chrome before
loading the page. Any agentic browser that implements
`document.modelContext` works too.

Nothing loads off origin. The three typefaces are embedded in the page as
base64 woff2, so it renders identically with no network at all.

## Typefaces

Playfair Display, Jost and Italianno, all under the SIL Open Font License.

## License

MIT. See [LICENSE](LICENSE).
