# Task 10 (Bonus) – My workflow with LLMs

I use three AI tools, each for something different:

- **ChatGPT** – mostly for gathering information and brainstorming, and for smaller or less important things, like personal code that is not school related, or when I don't have Claude tokens left or don't want to waste them.
- **Claude (desktop/web app)** – for managing projects and files, studying and everyday tasks. I use it to create study materials from my notes, to test my knowledge (it asks me questions or makes a quiz), and for things like planning schedules or writing listings for item reselling purposes.
- **Claude Code** – for coding, main tool for programming work.

For coding, most of the time I start in the chat, not in Claude Code. For bigger things, or when the code fits into an established project, I plan it in the Claude app, because it can use the project's memory and context and I can come back to it later. For smaller or less significant code I do the planning in ChatGPT. First I phrase the problem, then I brainstorm my own ideas on how it could be implemented. Together with the AI we turn this into a plan for the project or the code, and it tells me which parts of my solution are OK and which should be done differently. We go back and forth until I am happy with the plan.

Then I take the plan to Claude Code and break it into smaller steps with it. I go through the steps one by one: Claude Code makes the change, I read the code or the diff and run or test it myself. If something is wrong, I tell Claude what the problem is, it fixes it and I check again. This way I don't get lost in the code and I can spot mistakes along the way. At the end I also use AI to help with the git commit message and commits.

## Figure

```mermaid
flowchart TD
    A[New coding task] --> P1

    subgraph plan ["Planning in the chat (Claude app / ChatGPT)"]
        P1[Phrase the problem and my ideas] --> P2[AI gives feedback]
        P2 --> P3{Plan OK?}
        P3 -->|no| P1
    end

    subgraph impl [Implementation in Claude Code]
        P3 -->|yes| S[Break the plan into small steps]
        S --> F[Take the next step]
        F --> G[Claude Code edits the code]
        G --> H[I read the code and test run it]
        H --> J{Works and looks OK?}
        J -->|no| K[Tell Claude what is wrong]
        K --> G
        J -->|yes| L{More steps?}
        L -->|yes| F
    end

    L -->|no| M[Commit]
```

The loops in the figure are my validation loops, in planning I go back and forth with the AI until the plan makes sense, and in coding I repeat the loop of "edit -> read and test -> fix" until each step works.
