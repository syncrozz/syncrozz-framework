# Syncrozz Engineering Standard (SES)

The Syncrozz Engineering Standard (SES) defines the engineering practices, workflows, and operational rules used to develop and maintain software within the SYNCROZZ ecosystem.

---

## 1. Purpose

Define consistent engineering practices that improve software quality, maintainability, and development efficiency.

---

## 2. Scope

This standard applies to all software development activities within the SYNCROZZ ecosystem, including planning, coding, testing, reviewing, deployment, and maintenance.

---

## 3. Engineering Standards

### SES-001 — Architecture Discovery

Understand the existing architecture before making any modification.

### SES-002 — Evidence Before Change

Investigate the current implementation and verify facts before proposing or applying changes.

### SES-003 — Complete Section Boundary Replacement

When modifying large files, replace an entire logical section instead of isolated lines to preserve context and reduce integration errors.

### SES-004 — Protect Stable Code

Avoid changing stable, working code unless there is a clear requirement or defect.

### SES-005 — Refactor, Don't Rewrite

Prefer targeted refactoring over complete rewrites whenever practical.

### SES-006 — One Task, One Commit

Each Git commit should represent a single logical change.

### SES-007 — Test Every Change

Validate every modification before considering the task complete.

### SES-008 — Documentation First

Record significant engineering decisions and standards to preserve knowledge.

---

## 4. References

- SSP — Syncrozz System Principles

---

## 5. Revision History

| Version | Date | Description |
|----------|------|-------------|
| 5.0 | YYYY-MM-DD | Initial framework release |