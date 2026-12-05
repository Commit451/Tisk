# Tisk

Convert from GCM Tasks to RxJava types

[![Build](https://github.com/Commit451/Tisk/actions/workflows/ci.yml/badge.svg)](https://github.com/Commit451/Tisk/actions/workflows/ci.yml)
[![Maven Central](https://img.shields.io/maven-central/v/com.commit451/tisk.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/com.commit451/tisk)

## Dependency

Add `mavenCentral()` to your dependency repositories, then use the latest published version:

```kotlin
dependencies {
    implementation("com.commit451:tisk:1.0.3")
}
```

## Usage
Tasks can be converted to a `Single`, `Observable`, or `Completable`
```kotlin
//example using the Google Drive API. Works with any API that returns a task
val driveClient = Drive.getDriveClient(applicationContext, signInAccount)
val task = driveClient.rootFolder
val folder = task.toSingle()
    .blockingGet()
```

License
--------

    Copyright 2018 Commit 451

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.
