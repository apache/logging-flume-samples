<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# Apache Flume Samples

Sample applications showing how to send events to [Apache Flume](https://flume.apache.org/)
and how to assemble Flume agents, either natively or with Spring Boot:

| Sample                                                     | Description                                                   |
|------------------------------------------------------------|---------------------------------------------------------------|
| [`client`](client/README.md)                               | An application that sends a single event to Flume using Avro. |
| [`native/forwarder`](native/forwarder/README.md)           | A Flume agent forwarding events to a second agent.            |
| [`native/mongodb`](native/mongodb/README.md)               | A Flume agent writing JSON events to MongoDB.                 |
| [`spring-boot/forwarder`](spring-boot/forwarder/README.md) | The forwarder agent, built with Spring Boot.                  |
| [`spring-boot/mongodb`](spring-boot/mongodb/README.md)     | The MongoDB agent, built with Spring Boot.                    |

All agents use File Channels to provide guaranteed delivery.

## Running the samples

1. Build the samples with `./mvnw install`.
2. Start a MongoDB server with a database named `Events` and a collection named `events`.
   To test duplicate detection, add a unique text index on `requestDto.id`.
3. Start one of the MongoDB agents and one of the forwarder agents, as described in their READMEs.
4. Run the client. It creates a document in the `events` collection;
   running it again does not create a second document, but logs a message in the MongoDB agent.

> [!NOTE]
> These samples are a starting point, **not** production-ready code.
> They will never be formally released: copy and adapt them to your needs.

## License

Apache Flume Samples is licensed under the [Apache License, Version 2.0](LICENSE.txt).
