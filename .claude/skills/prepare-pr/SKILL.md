---
name: prepare-pr
description: Use before opening a pull request against apache/plc4x-build-tools or pushing more commits to one — the self-check list, the local review, the PR title and body.
---
<!-- GENERATED from .agents/skills/prepare-pr/SKILL.md by .agents/sync-adapters.sh. Edit the source, then run it. -->
<!--
  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ASF licenses this file
  to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at

      https://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
  -->

# Prepare a pull request

- First contribution: the contributor introduces themselves on `dev@plc4x.apache.org` (contributing guide,
  linked in AGENTS.md). That is the human's step; an agent asks, it does not post.

## Self-check (the diff against `develop`)

1. One change: no unrelated reformatting or dependency bumps (Dependabot opens those).
2. Built here and checked against `apache/plc4x` (`build-and-test` skill), with the result in the PR body.
3. An incompatible API change names the affected `apache/plc4x` modules and links the matching change there
   (AGENTS.md).
4. License header on every new file.
5. Run the `adversarial-review` skill on the whole diff and fix what it finds before the first push, and again
   before a push that changes behaviour.

## Title and body

- Title: Conventional Commits (AGENTS.md); it becomes the squash commit on `develop`.
- Body: what changes and why; how it was tested, with the exact commands and their result, and what was not
  run; the related `apache/plc4x` issue or PR.
- Generative-AI disclosure (AGENTS.md): when a generative AI tool helped, put `Generated-by: <tool> <version>` as
  a trailer in the commit message and say so in the PR body
  ([ASF guidance](https://www.apache.org/legal/generative-tooling.html)).
- During review: push complete fixes together, answer each comment in its thread, rebase on `develop` only for
  a conflict.
