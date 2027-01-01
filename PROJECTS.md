# Project notes

Each project follows the same outline: the problem, how it is built, how I evaluated it, what failed and what comes next.

## Linden Table Event Desk

**Problem.** A restaurant coordinator changes a request from 32 guests to 40 while the menu stays the same. The assistant must remember the menu, update the headcount and recalculate the quote and the deposit. The restaurant and its policies are fictional.

**Architecture.** A Next.js interface with a Python engine. A router picks typed LangChain tools. Handbook search combines TF-IDF and SVD with a LangChain in-memory vector store, and a calculator handles the numbers. Questions work in English and German. [Code](https://github.com/techmazewebdesign/linden-table-assistant)

**Evaluation.** I ran 100 written questions, half English and half German, through two ways of searching the same handbook.

| Measure | Basic hybrid search | Event desk search |
| --- | ---: | ---: |
| Required policies found | 58 of 112 | 101 of 112 |
| Returned policies that were relevant | 58 of 126 | 101 of 160 |

With a local Qwen 2.5 7B model writing the answers from the event desk search, 83 of 85 factual answers were fully supported by the evidence and 87 of 100 addressed the whole question. An AI reviewed those answer labels. They still need independent human checks, and the questions were written for this test rather than collected from customers.

**What failed.** A menu policy can explain how to handle dietary requests without listing a single ingredient. A high similarity score cannot establish what is in the food, so the assistant asks the kitchen to confirm the dish.

**Next.** Reduce the irrelevant policies that search returns, add human review, and complete authentication and a security review before a public demo.

## Interview Coach

**Problem.** People preparing for restaurant manager interviews rarely get specific feedback on their own answers. The coach gives structured feedback, asks one follow-up question, and lets the candidate revise and compare. [Live site](https://huumalaya.com) · [Code](https://github.com/techmazewebdesign/restaurant-interview-coach)

**Architecture.** A static Next.js and React site on Firebase Hosting, with Firebase Auth and Firestore. A Cloudflare Worker calls Claude through OpenRouter. A Python and Streamlit lab compares prompt designs.

**Evaluation.** I compared five prompt designs with the same model and settings. With a limit of 1,200 output tokens, all five failed on a longer, practical answer because the reply was empty or incomplete. At 4,000 tokens the two shortlisted prompts passed all three test answers and tied. I chose one for the demo without claiming it is the best in general.

**What failed.** A request with nothing to do with the interview could still receive a low score. I added a check that runs before the model and redirects unrelated text without scoring it. One gap remains in simulated tests: if a model obeys an injected instruction but keeps the expected format, its scores are accepted.

**Next.** Close that gap and compare the scores with independent ratings from restaurant managers.

## RAG Evaluation Lab

**Problem.** A search can rank the right document first and still miss half the question.

**Architecture.** A small Python project using only the standard library. It runs offline. [Code](https://github.com/techmazewebdesign/rag-evaluation-lab)

**Evaluation.** Five fictional questions, two sets of rankings and four automated tests. Complete@3 checks whether every required source is among the first three results.

**Limits.** The rankings were written by hand to demonstrate the scoring, so they do not measure a deployed system.

**Next.** Score the Linden Table search results with the same measures.
