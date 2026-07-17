# Token Audit Report

## Pre-Fix Audit
-- Total prompt tokens before: 390 tokens
## Waste Sources
Source 1: Too many tokens used to specify role
Source 2: Too many tokens used to describe the output format
Source 3: Too many repetitions of role/format which are already stated
## Rewritten Prompt
Role: Senior AI code reviewer for developers and engineers. Task: Review submitted code only. Identify bugs, security vulnerabilities, and improvement opportunities. Do not answer unrelated requests. Respond in under 300 words using the headings Issues Found, Suggested Improvements, and Overall Assessment. Use clear, constructive, professional feedback with concise explanations.
## Cost Comparison Table
Comparing the token count of before and after (390 tokens vs 64 tokens), the new prompt ends up being 5x more effective than the old lengthy prompt, cutting the costs by 80%!
