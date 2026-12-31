# realtime-grpc-feed

This repo contains resources for developers interested in creating clients to gRPC feeds in ArcGIS Velocity. Click here for more information on [ArcGIS Velocity]( https://www.esri.com/en-us/arcgis/products/arcgis-velocity/resources). In order to leverage gRPC feeds in Velocity you must first create the feed which will provide values required when developing the client.


## Features

* precompiled client libraries - The `libs` folder contains precompiled libraries generated from the velocity_grpc.proto file compiled into each language using the protocol buffer compiler. Download the libraries for the language of your client and reference them in your code. They will provide the necessary classes to enable the client to send messages to a Velocity gRPC feed service. We created these libraries as a convenience so that most developers will not need to install and use the protocol buffer compiler in their own environments.
* Reference implementations - The `samples` folder contains example reference implementations in various languages that illustrate how to prepare and send messages to Velocity gRPC feed services.
* velocity_grpc.proto - This file is used by developers who do not wish to use the precompiled libraries available in this repo. Use this file with the protocol buffer compiler to generate the necessary client libraries. Click here for more information on [protocol buffers and the use of the protocol buffer compiler]( https://developers.google.com/protocol-buffers).

## Instructions

1. Download the precompiled libraries for the language of your gRPC client. 
2. Reference them appropriately in your client codebase.
3. Make use of the reference imlementations available in this repo for guidance when creating your own clients.
4. Alternatively, instead of using the provided precompiled libraries, create your own by downloading the `velocity_grpc.proto` file and compiling it it using the protocol buffer compiler. Use the resulting client libraries in your client codebase.

## Connecting to ArcGIS Velocity in ArcGIS Enterprise 12.3 and later

Ask your administrator for the host, port, and, if applicable, the ArcGIS Web Adaptor context. The endpoint on the feed details page may not include the public Web Adaptor address. These examples use `/velocity` as the context. For ArcGIS Velocity in ArcGIS Online, continue using the endpoint from the feed details page.

| Connection | Example TLS target | What the client sends for `Send` |
| --- | --- | --- |
| Direct to Velocity Server, if permitted by your network | `velocity.example.com:7145` | `/esri.realtime.core.grpc.GrpcFeed/Send` |
| Through Web Adaptor | `gis.example.com:443` | `/velocity/esri.realtime.core.grpc.GrpcFeed/Send` |
| Through Web Adaptor with server-side URL rewriting | `gis.example.com:443` | `/esri.realtime.core.grpc.GrpcFeed/Send` |

For client streaming, replace `Send` with `Stream`. Use HTTP/2 over TLS and trust the certificate for the host you connect to. Keep the feed's `grpc-path` metadata value and any required authorization token unchanged. `grpc-path` identifies the feed; it is **not** the URL path.

Generated clients normally send the standard method path. Adding `/velocity` to the channel address alone may not change it. Either prefix the methods in your client or ask your administrator to configure and verify an internal rewrite for both methods, not an HTTP redirect. **Apply the prefix only once.** With a rewrite, keep the generated client and change only the connection target.

Use the [Python](samples/python/README.md#arcgis-enterprise-123-and-later), [Java](samples/java/README.md#arcgis-enterprise-123-and-later), or [C#](samples/csharp/grpc-sender/README.md#arcgis-enterprise-123-and-later) sample bindings, or generate a client from the current [velocity_grpc.proto](proto/velocity_grpc.proto). The older bindings in `libs/` use `/GrpcFeed/send` and `/GrpcFeed/stream`, which do not match the Enterprise methods. Do not edit generated files.

## Requirements

* Access to ArcGIS Velocity
* IDE appropriate for your development scenario

## Resources

* [ArcGIS Velocity](https://www.esri.com/en-us/arcgis/products/arcgis-velocity/resources)
* [ArcGIS Velocity gRPC feeds](https://doc.arcgis.com/en/iot/ingest/grpc.htm)
* [gRPC](https://grpc.io/)
* [Protocol Buffers](https://developers.google.com/protocol-buffers)

## Issues

Find a bug or want to request a new feature?  Please let us know by submitting an issue.

## Contributing

Esri welcomes contributions from anyone and everyone. Please see our [guidelines for contributing](https://github.com/esri/contributing).

## Licensing
Copyright 2021 Esri

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

A copy of the license is available in the repository's [license.txt]( https://github.com/kengorton/realtime-grpc-feed/blob/main/License.txt) file.

