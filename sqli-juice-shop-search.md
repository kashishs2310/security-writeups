# SQL Injection in Product Search

**Date:** 1 January 2027
**Target:** OWASP Juice Shop 20.5.0, running on my own laptop
**Tool:** ZAP (built from source)
**Severity:** High (my estimate)

> Juice Shop is a practice app with intentional vulnerabilities. This is a learning exercise, not a new discovery.

## Summary
The search parameter `q` is inserted directly into a SQL query,
so user input can change the query.

## Steps to reproduce
1. Start Juice Shop and ZAP.
2. Send: GET http://localhost:3000/rest/products/search?q=';
3. Check the response.

## Expected
The input is treated as ordinary search text.

## Actual
500 Internal Server Error, showing SQLITE_ERROR and the full query.

## Impact
An attacker may be able to read data they shouldn't.
I confirmed the injection error only; I did not extract any data.

## Fix
Use a parameterised query and show users a general error message.

## Evidence
![500 response](evidence.png)
