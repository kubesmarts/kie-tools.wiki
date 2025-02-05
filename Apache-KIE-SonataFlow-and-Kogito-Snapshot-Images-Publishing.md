This document describes the publishing process of Apache KIE SonataFlow and Kogito images used in the OSL Platform.

# Upstream and Midstream Relationship
This repository is a fork of [Apache KIE Tools](https://github.com/apache/incubator-kie-tools) and serves Kogito Images, SonataFlow Operator, and SonataFlow Images. The core SonataFlow libraries, which implement the workflow runtimes, along with the Kogito platform applications such as Data Index and Jobs Service, are located in [Apache KIE Kogito Runtimes](https://github.com/apache/incubator-kie-kogito-runtimes) and [Kogito Apps](https://github.com/apache/incubator-kie-kogito-apps). Consequently, any changes affecting the core runtimes or platform apps are tied to those repositories, not this one.

The Kogito Runtimes and Apps repositories release snapshots weekly. The upstream KIE Tools repository [manually updates this snapshot version](https://github.com/apache/incubator-kie-tools/blob/main/packages/root-env/env/index.js#L73) as needed, typically on a monthly basis. Our midstream fork of KIE Tools synchronizes with upstream every week via [this workflow](https://github.com/kubesmarts/kie-tools/actions/workflows/osl_sync_main.yml). However, the synchronization does not necessarily include the latest Kogito Runtimes and Apps updates, as it reflects the monthly updates from upstream.

We maintain alignment with upstream's snapshot update schedule and do not deviate from this pacing.

# Pushing SonataFlow Images Based on a Specific Kogito Snapshot Version
Since the automated image publishing process does not account for weekly Kogito Runtimes and Apps snapshots, you can manually trigger the [Images Publishing Pipeline](https://github.com/kubesmarts/kie-tools/actions/workflows/osl_publish_images_snapshots.yml) to publish images for a specific snapshot version.

To initiate the image publishing workflow, wait for the corresponding [Kogito Runtimes tag](https://github.com/apache/incubator-kie-kogito-runtimes/tags) to be published. Once the pipeline is complete, the images will be available on [Kubesmarts Quay](https://quay.io/organization/kubesmarts) under the specified Kogito SNAPSHOT version.

> [!IMPORTANT]
> When triggering the image publishing pipeline, ensure the tag version includes the `-SNAPSHOT` suffix.

There's a special case for the `999-SNAPSHOT` Kogito version. Before building the images, this version tag will trigger a pull and build of Drools, Kogito Runtimes, and Apps. This method guarantees that the images have the latest commits in these repositories.

# Workflow Overview

```                                                                           
                  ┌────                                                                      
                  │           Weekly Snapshots (Maven Libs)                                  
                  │         ┌───────────────────────────────┐                                
                  │         │                               │                                
                  │ ┌───────┴───────────┐         ┌─────────┴────────┐                       
                  │ │                   │         │                  │                       
                  │ │                   │         │                  │                       
                  │ │  KOGITO-RUNTIMES  │         │   KOGITO-APPS    │                       
                  │ │                   │         │                  │                       
                  │ │                   │         │                  │                       
                  │ └───────┬───────────┘         └─────────┬────────┘                       
                  │         │                               │                                
                  │         └───────────────┬───────────────┘                                
         UPSTREAM │                         │                                                
                  │                         │ On-demand upgrade (usually monthly)            
                  │                         │                                                
                  │                         ▼                                                
                  │                ┌─────────────────┐                                       
                  │                │                 │                                       
                  │                │                 │                                       
                  │                │    KIE-TOOLS    │                                       
                  │                │                 │                                       
                  │                │                 │                                       
                  │                └────────┬────────┘                                       
                  └──                       │                                                
                                            │ Weekly Automatic Sync                          
                                            │                                                
                                            ▼                                                
                                   ┌─────────────────┐                                       
                                   │                 │                                       
                                   │                 │                                       
                                   │   KUBESMARTS    │                                       
                                   │                 │                                       
                                   │                 │                                       
                                   └────────┬────────┘                                       
                                            │                                                
                                            │                                                
                                            │ Weekly Image Publishing                        
                                            │                                                
                                            ▼                                                
                On-demand based    ┌─────────────────┐                                       
                on SNAPSHOTs       │                 │                                       
                versions upstream  │                 │                                       
                publishing         │  QUAY REGISTRY  │                                       
                                   │                 │                                       
                ───────────────►   │                 │                                       
                                   └─────────────────┘                                                                                                                            
```

Built with https://asciiflow.com/ *

# Image Tag Matrix Description

| Image Tag | Description | Kogito Version |
| --------- | ----------- | -------------- |
| `:main`   | Corresponds to the `main` branch of this repository | Comes from [root-env package](https://github.com/kubesmarts/kie-tools/blob/main/packages/root-env/env/index.js#L73) `KOGITO_RUNTIME_version` variable. |
| `:999-SNAPSHOT` | Corresponds to the latest commit from Drools, Kogito Runtimes, and Apps and this repo `main` branch | `999-SNAPSHOT` |
| `:<version>`    | Corresponds to the given version when running the [Publish Images Snapshot](https://github.com/kubesmarts/kie-tools/actions/workflows/osl_publish_images_snapshots.yml) pipeline, overriding the default `KOGITO_RUNTIME_version` in the root-env package. | `<version>` |