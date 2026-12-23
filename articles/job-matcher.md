# Why my job matcher gave an IT helpdesk role 100 out of 100

I built a small tool that reads new job postings every night and scores each one from 0 to 100 against my skills. I only read the ones that score 78 or more.

One day it gave a perfect 100 to an IT helpdesk job. I'm a data scientist.

Nothing had crashed, and the arithmetic was right. The score just didn't mean what I thought it meant.

*I built this tool with Claude, Anthropic's AI assistant. The nightly scoring itself uses plain rules, not AI.*

## The story in one picture

[![Map of the four scoring versions and the problem each one ran into](job-matcher-map.svg)](job-matcher-map.svg)

**Outline**

1. [Counting keywords](#1-counting-keywords)
2. [Checking each requirement](#2-checking-each-requirement)
3. [Asking for evidence](#3-asking-for-evidence)
4. [Requiring a data skill](#4-requiring-a-data-skill)
5. [What it still gets wrong](#5-what-it-still-gets-wrong)
6. [What I learned](#6-what-i-learned)

## 1. Counting keywords

**Idea:** add points for words I like, such as "SQL", and take points away for words I don't.

**Problem:** one job scored about 70 because it was full of dashboard vocabulary. Two of its seven essential requirements were finance knowledge I don't have.

Keywords show what a job *talks* about, not what it *asks* for.

## 2. Checking each requirement

**Idea:** mark each requirement as met, partly met or missing. The score is mostly the share I meet.

**Problem:** the helpdesk job. These are the requirements it said I met:

> communication · stakeholders · attention to detail · quality · teamwork

All true, and all useless for deciding whether to apply. Two made-up jobs show why:

| Job | Asks for | I meet | Score |
|---|---|---|---|
| Office support | communication, teamwork, attention to detail, organisation, reliability | 5 of 5 | **100** |
| Data analyst | SQL, R, dashboards, communication, Spark | 4 of 5 | **80** |

The wrong job wins because everything it asks for is easy to meet.

## 3. Asking for evidence

**Idea:** cap the score unless I match a real skill *or* a field I've worked in.

**Problem:** the helpdesk job disappeared, but then a sheet metal job scored 100. I've worked in semiconductor manufacturing, so the word "manufacturing" counted as evidence.

It even got my bonus for London jobs. It was in Londonderry, which contains "london".

## 4. Requiring a data skill

**Idea:** only a named data skill, such as SQL, statistics or forecasting, can unlock a high score.

```python
def capped_coverage(coverage, matched, data_skills, cap=45):
    """A high score needs at least one real data skill behind it."""
    if any(skill in data_skills for skill in matched):
        return coverage
    return min(coverage, cap)
```

*(Simplified from the real code.)*

**Result:** I tested the rule on 604 saved jobs before using it. 233 of them dropped off my list, mostly manufacturing and engineering roles.

## 5. What it still gets wrong

- **It matches words, not meaning.** It once decided I had shipping experience because it saw the word "energy".
- **It can miss good jobs.** A posting that says "analytical" without naming a tool gets capped. I haven't measured how many I lose.

## 6. What I learned

1. **Check the top scores first.** Both problems were sitting there with a perfect 100.
2. **Make every score explain itself.** The list of matched requirements showed me the cause.
3. **Test a new rule on old data** before relying on it.

The same goes for any number people act on, such as a quality alarm or a model's accuracy. Before trusting a high score, find out what it's made of.

[← All articles](../README.md)
