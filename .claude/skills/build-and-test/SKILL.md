---
name: build-and-test
description: Use when building PLC4X Build-Tools or checking a change to the plugin or the code-generation API against apache/plc4x, whose generators and checked-in generated code are the real test.
---
<!-- GENERATED from .agents/skills/build-and-test/SKILL.md by .agents/sync-adapters.sh. Edit the source, then run it. -->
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

# Build and test

```bash
./mvnw install                               # every module (Maven 4 discovers code-generation/ from the root)
./mvnw -pl :plc4x-maven-plugin -am install   # one module and what it needs
```

Java 21, Maven 4 via the wrapper. The modules have few tests of their own: what they do is checked by building
`apache/plc4x` against them.

## Check a change against apache/plc4x

1. `./mvnw install` here; it installs the snapshot version from `code-generation/pom.xml` into the local Maven
   repository.
2. In an `apache/plc4x` checkout, build with that version instead of the released one, without editing its
   `pom.xml`:

   ```bash
   ./mvnw -Dplc4x-code-generation.version=<snapshot version> install
   ```

   This builds the mspec parser, the language modules and the protocols. For a change that can alter generated
   output, also regenerate the languages there (its `regenerate-code` skill, with the same `-D` option).
3. `git status` in the `apache/plc4x` checkout must show no change in its generated directories unless the
   change intends one; an intended one becomes the matching `apache/plc4x` PR.
4. Report what ran: the commands, their result, and which languages were not regenerated.
