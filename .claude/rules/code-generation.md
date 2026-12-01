---
paths: "code-generation/**"
applyTo: "code-generation/**"
---
<!-- GENERATED from .agents/rules/code-generation.md by .agents/sync-adapters.sh. Edit the source, then run it. -->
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

# Code generation modules

- **Who uses what:** `apache/plc4x/code-generation/protocol-base-mspec` (the mspec parser) builds the
  `types-base` model; `language-base-freemarker` and `language/{java,c,cs,go,python}` implement
  `language-base`; each `apache/plc4x/protocols/<name>` implements `protocol-base`. A change here is checked
  against those modules (`build-and-test` skill), not only compiled here.
- **Generated output must not change by accident.** A plugin or type-model change that alters what the
  generators produce shows up as a diff in the checked-in generated code of `apache/plc4x` (all five languages)
  at its next version bump. Regenerate there and look at the diff before calling the change done.
- **The plugin runs in every PLC4X build**, on developer machines and CI on Linux, macOS and Windows: paths via
  `File`/`Path`, no shell calls, no network access, deterministic output (no timestamps, stable ordering) so
  builds stay reproducible.
- Module versions move together (`autoVersionSubmodules` in the release configuration); never bump one module
  alone.
