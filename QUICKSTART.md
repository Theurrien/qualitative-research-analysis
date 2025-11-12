# Quick Start Guide

Get your qualitative analysis running in 5 minutes!

## Prerequisites

Before starting, ensure you have:
- [Claude Code](https://docs.claude.com/claude-code) installed
- This repository forked/cloned to your machine
- At least 3-5 interview transcripts ready

## Step 1: Add Your Research Question (1 min)

1. Go to `context/` folder
2. Create a file named `research_question.txt`
3. Add your research question:

```
Research Question: [Your main research question here]

Examples:
- How do professionals navigate career transitions?
- What are patients' experiences with telehealth services?
- How do teachers adapt to new educational technologies?
- What factors influence community engagement in urban planning?
```

That's it! Interview guidelines and frameworks are optional (but helpful).

## Step 2: Add Your Interviews (2 min)

1. Go to `interviews/` folder
2. Copy your interview transcripts there
3. Supported formats: `.txt`, `.json`, `.docx`, `.pdf`

**Simple text format works fine:**
```
Interviewer: Tell me about your experience with [topic].

Participant: It was really challenging at first. I remember feeling...

Interviewer: Can you tell me more about that?

Participant: Well, the main difficulty was...
```

**Tip**: Use clear speaker labels (Interviewer/Participant, Q/A, etc.) for best results.

## Step 3: Run Analysis (30 seconds)

In Claude Code, type:
```
/analyze
```

## Step 4: Review at Checkpoints (varies)

After each interview, you'll see a checkpoint like this:

```
═══════════════════════════════════════════
   CHECKPOINT: Interview 1 Coding Review
═══════════════════════════════════════════

✅ HIGH CONFIDENCE CODES
[Codes all 3 coders agreed on - auto-approved]

⚠️  CODES NEEDING YOUR REVIEW
[Make decisions on unique codes, conflicts]
```

**Your job**: Review the codes needing attention and make decisions. The system will guide you with clear options.

## Step 5: Get Results (automatic)

After all interviews are coded, find your results in:
```
outputs/run_[timestamp]/
├── report.md           ← Read your findings here
├── codebook.md         ← Code definitions & examples
└── data/
    └── *.csv           ← Data for further analysis
```

---

## That's It!

The whole process:
1. Add research question → `context/research_question.txt`
2. Add interviews → `interviews/` folder
3. Run `/analyze`
4. Review checkpoints
5. Get results

## Need More Help?

- See `README.md` for full documentation with detailed examples
- Check the [Example Use Cases](#📚-example-use-cases) section in README
- Review formatting examples in the Getting Started guide

## First Time Using?

**Pro Tips**:
1. Start with 2-3 interviews to familiarize yourself with the process
2. Review the checkpoint outputs carefully - they guide code system development
3. Read through the generated report to ensure codes capture your research focus
4. Use the CSV exports for quantitative analysis or visualization

---

## What Happens During Analysis?

The system will:
1. ✅ Load your research context
2. ✅ Process each interview with 3 independent coders
3. ✅ Show you checkpoints for review and approval
4. ✅ Generate comprehensive reports and data exports

The entire process is transparent, with human oversight at every critical decision point.

---

**Questions?** Open an issue on GitHub or check the full README for troubleshooting!
