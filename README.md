# Web navigation agent for unseen online shops

A Python agent that receives a task in plain language, such as "find a wireless mouse and add it to the cart", and carries it out on an online shop it has never seen. I built it for my BSc dissertation, *Design and Evaluation of an AI Agent for Autonomous Interaction with Unseen E-Commerce Websites* (University for the Creative Arts / Berlin School of Business and Innovation, 2026).

**[Read the dissertation](dissertation.pdf)** (PDF, 65 pages)

> This page summarises the project. The full source code is not included; one excerpt is shown below.

## The question

Can a language model navigate a shop from the page structure alone, or does it need to see the page? I built two agents on the same foundation and compared them:

- the **baseline** reads only the DOM
- the **hybrid** reads the DOM and takes a screenshot only when it is unsure

## One step of the loop

```mermaid
flowchart TD
    A[Load page in Playwright] --> B[Number the visible interactive elements]
    B --> C[Filter them and keep at most 60 as JSON]
    C --> D[Gemini chooses an action and a confidence]
    D -->|confidence 0.6 or higher| F{Guardrail}
    D -->|below 0.6, hybrid only| E[Ask again with a screenshot]
    E --> F
    F -->|allowed| G[Run the action and log it]
    F -->|payment step| H[Stop]
    G --> A
```

## Design decisions

- **The model never writes a CSS selector.** Before each step a small script gives every visible, enabled element a number (`data-agent-ref`). The model answers with a number, so it cannot point at an element that does not exist.
- **Less page, better decisions.** Shops easily have more than 100 candidate elements, most of them without a label. Elements without text, placeholder, value, name or link are dropped.
- **Fixed action vocabulary.** Click, type, navigate, scroll, go back, wait and done, enforced with a JSON schema on the API side. Before that, the model often wrapped its JSON in conversation.
- **Paying is impossible by design.** Labels such as "Buy now" and "Place order" are never clicked. "Add to cart" is clicked, and then the run ends.
- **A failed step does not end the run.** The error is logged and the agent continues from a fresh reading of the page. API errors are retried with exponential backoff.
- **Everything is logged** in PostgreSQL: page snapshot, answer, action, time and error for every step.

## Excerpt: numbering the elements

This script runs in the page before every step (dissertation, section 4.2.2). The answer of the model refers to these numbers.

```js
const INTERACTIVE_SELECTOR =
  "a[href], button, input, select, textarea, " +
  "[role='button'], [role='link'], [role='textbox'], [onclick], [tabindex]";

() => {
  const els = Array.from(document.querySelectorAll(INTERACTIVE_SELECTOR));
  let ref = 0;
  for (const el of els) {
    const style = window.getComputedStyle(el);
    const rect = el.getBoundingClientRect();
    const visible = style.display !== 'none'
      && style.visibility !== 'hidden'
      && rect.width > 0 && rect.height > 0;
    if (!visible) continue;
    if (el.hasAttribute('disabled')) continue;
    el.setAttribute('data-agent-ref', String(ref));
    ref += 1;
  }
  return ref;
}
```

## Results

I tested on ten live websites.

- The text-only path was enough for about 93% of the tasks. The screenshot step helped with the rest, at a higher cost and with longer waits.
- An early version needed up to 90 seconds for a task. After filtering and numbering the elements, the average was about 40 seconds.
- The guardrail classified all six test labels correctly:

| Label | Guardrail |
|---|---|
| Add to Cart, Add to Bag | click, then end the run |
| Buy Now, Proceed to Checkout, Place Order | never click |
| View Details | no restriction |

**What these results do not show:** the API budget limited the number of runs, so there is no statistical significance test, and ten websites are too few to generalise. The agent does not handle several tabs, pop-ups or CAPTCHAs.

**Known inconsistency:** in the filtering test on a synthetic page (section 4.3.1), Table 4.2 says 4 elements were kept, while the text says all 6 meaningful elements were.

## Stack

Python, Playwright, BeautifulSoup, Gemini API (plain HTTP), PostgreSQL
