
# Idempotency SDK

A simple SDK that prevents duplicate API transactions caused by retries or network failures.

## Problem

Most APIs accidentally charge users twice when requests are retried.

## Solution

This SDK ensures every request is executed only once safely.

## Install

```bash
npm install idempotency-sdk
