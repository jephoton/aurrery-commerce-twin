# Voiceover script

Narration for the submission video, matched to the scenes in [demo.md](demo.md) and to the automated capture. About 2:40 at a relaxed pace, under the 3:00 limit. `scripts/demo-narrate.py` reads this file directly: each `> ` line is spoken, `/` is a short breath, and `**` marks stress for a human reader. Keep the numbers in step with what the footage shows.

## 1. Problem and promise

**On screen:** Ridgeline overview, the planisphere of segments.

> When subscribers start leaving, the reflex is a discount. / But send it to everyone at risk, and you also pay the people who would have stayed. / Aurrery tests that decision on a **digital twin** of your business first, then carries out the winner in PayPal. / Here's Ridgeline Roasters, a synthetic coffee subscription with about twenty-three hundred subscribers.

## 2. The agent

**On screen:** Run agent; the live activity log streams.

> An AI agent gets one goal: keep at-risk subscribers without giving away margin. / It reads cancel surveys and support messages, and finds a group leaving **because of price**. / Then it runs each idea through hundreds of simulated futures.

## 3. The mistake avoided

**On screen:** the grid's at-risk row and its discount cost, then the proposal headline, the value and risk tiles, and the stress line.

> Here's the reflex, tested. / A broad discount gives away about four thousand dollars and **still loses over a thousand**. / In about three of every four futures, it does worse than doing nothing. / That's a mistake you never had to make. / So the agent proposes something narrower: twenty-five percent off for three months, only for subscribers leaving over price, at a fraction of the cost. / The gain is small, and the agent says so: under stress, it shrinks or disappears.

## 4. Bigger prize, shown openly

**On screen:** the grid's annual row, the fan chart, "What this rests on".

> The twin also shows a bigger prize: annual prepay, worth over ten thousand dollars in simulation, if customers opt in. / And it shows its working: what's estimated, what's **observed in PayPal**, and what's just an assumption.

## 5. Execute, verify, learn

**On screen:** the approval card, Approve & execute, the execution report, Annual offers, the evidence record.

> Nothing touches PayPal until the **merchant approves**, and exactly what you approve is what runs. / Two subscribers go from twenty-four dollars to eighteen in the PayPal Sandbox, and Aurrery **reads the prices back** to prove it. / The annual offer needs each customer's own yes in PayPal. / Pilot E accepted, and the twin moved its estimate from twelve to about fifteen percent. / One customer is a tiny sample, but that's the loop: every decision feeds the next.

## 6. Generality and close

**On screen:** Use your own data → Hollowbrook → Simulate strategies, holding on its +$2,000 result → Back to Ridgeline.

> And this isn't just for coffee. Upload your own subscriber history, and you get your own twin. / Here's a dog-treat box. The same twenty-percent offer that lost money for the coffee brand **makes over two thousand dollars here**, in simulation. / Imported merchants stay simulate-only for now. / Aurrery tests a decision, runs it in PayPal, and learns from the result. / **Simulate before you transact.**

## Recording tips

- A quiet, soft room (a wardrobe of clothes works); a phone or headset mic 15–20 cm away, slightly off to the side.
- Record each scene two or three times and keep the best take. Leave a second of silence at each end for trimming.
- Speak a touch slower than feels natural; the screen needs time to change.
- If you'd rather not use your own voice, the same text works with a text-to-speech service. Check the hackathon rules on AI-generated media first.

## Making the video

Record with `npm run demo:capture` ([options](demo.md#automated-capture)), then generate the voice and fit the footage to it:

```bash
uv run scripts/demo-narrate.py demo-capture/<timestamp>
```

This writes `narrated.mp4` to the take's folder, plus `voice-<scene>.wav` clips for use in an editor. It uses Kokoro, a free model that runs locally; pass `--voice` to change the voice (for example `am_michael` or `bf_emma`) and `--speed` to change the pace.
