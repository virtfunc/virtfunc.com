---
title: "BPF KVM Trace"
date: 2025-01-03
categories: 
  - "projects"
tags: 
  - "bpf"
  - "kvm"
  - "trace"
  - "vmexit"
---

# A tool to trace vmexits

## Motivation

I needed a tool to quickly help me figure out what was going wrong in my KVM VMs, without writing a new tracing script (or asking a clanker to do so) every time.

# Features

As of the time of this writing, traces MSR, CPUID, IO, and ECAM (when given base) exits.

For greater detail and a more up to date look at features, check the repo below.

## Link

[https://github.com/virtfunc/bpf_kvm_trace](https://github.com/virtfunc/bpf_kvm_trace)
