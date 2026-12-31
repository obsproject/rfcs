# Native TribuCast Integration in OBS Studio

## Summary

This proposal introduces TribuCast as a supported streaming service
within OBS Studio, accompanied by a dedicated set of streaming
controls designed to simplify the broadcasting experience for
funeral directors.

The objective is to provide a more accessible, reliable, and
straightforward livestreaming workflow for users who may not have
extensive technical or broadcasting experience, while preserving
the standard OBS Studio experience for all other users.

![TribuCast Stream Settings Overview](images/tribucast-overview.png)

## Background and Motivation

TribuCast provides livestreaming services that allow families and
friends to remotely attend funeral and memorial services when
they cannot be physically present.

Funeral directors often have responsibilities beyond managing
the livestream itself. Configuring broadcasting software,
monitoring stream performance, and manually starting and stopping
broadcasts can introduce unnecessary complications during a service.

OBS Studio already provides an excellent foundation for professional
livestreaming. Integrating TribuCast directly into the Stream Settings
interface would help reduce configuration errors, simplify training,
and make broadcasting more accessible to funeral professionals.

## Proposed Features

### 1. Native Streaming Service Integration

Add TribuCast as a selectable streaming service under
**Settings > Stream > Service**.

TribuCast would be available through the existing Show All services
list without modifying the default list of common streaming services.

The integration includes two streaming server options:

| Server | RTMP Endpoint |
| --- | --- |
| TribuCast (A) | `rtmp://bintu-stream.nanocosmos.de:1935/rec` |
| TribuCast (B) | `rtmp://bintu-stream.nanocosmos.de:80/rec` |

Supported codecs:

- Video: H.264
- Audio: AAC

### 2. Simplified Stream Authentication

When TribuCast is selected, the standard Stream Key field is
renamed **Stream Security Code** to maintain consistency with
TribuCast's terminology.

Two buttons are provided alongside the input field:

- **Sign Into TribuCast**
- **Get My Stream Security Code**

These buttons allow users to sign into their existing TribuCast
account and navigate to the Manage Streams page to retrieve their
Stream Security Code.

Authentication remains within the user's web browser. OBS does
not need to collect or manage TribuCast account credentials.

### 3. Process Priority Control

A dedicated control within the TribuCast Stream Settings allows
Windows users to set the OBS process priority to High.

This provides a convenient way for users to prioritize broadcasting
performance without navigating through additional settings.

Process priority is not automatically changed when OBS launches.
The user must explicitly activate this setting.

![TribuCast Destination Settings](images/tribucast-destination.png)

### 4. Optimized Streaming Configuration

The integration provides streaming configuration recommendations
intended to support reliable and consistent TribuCast broadcasts.

The objective is to reduce the number of technical settings that
funeral directors must configure manually and minimize the
likelihood of incorrect streaming configurations.

### 5. Automatic Broadcast Scheduler

An optional, collapsible broadcast scheduler is available directly
within the TribuCast Stream Settings.

The scheduler allows users to:

- Select a broadcast start date and time.
- Select a broadcast stop date and time.
- Activate a broadcast schedule.
- Cancel an existing schedule.
- Extend an active scheduled broadcast without interrupting it.
- Monitor the scheduling and broadcasting status.

This functionality is particularly useful during funeral services,
when the funeral director may be occupied with other responsibilities.

If a service runs longer than anticipated, the director can extend
the scheduled broadcast without restarting or interrupting it.

Users retain the ability to manually start and stop streaming
through the standard OBS controls.

Canceling a schedule does not stop an active broadcast.

Scheduling is entirely optional and requires OBS to remain open
and the computer to remain awake.

![TribuCast Automatic Broadcast Scheduler](images/tribucast-scheduler.png)

### 6. Integrated Quick Guide and System Requirements

A collapsible section titled
**TribuCast Quick Guide & System Requirements** provides concise
instructions directly within the Stream Settings interface.

The guide includes:

- Recommended system requirements.
- Preparations before each broadcast.
- Starting and stopping a broadcast.
- Using the automatic broadcast scheduler.
- Extending a scheduled broadcast.
- Ending a scheduled broadcast early.
- Canceling a schedule.
- Confirming that broadcasting has stopped after a service.

The recommended system requirements include:

- 16 GB of system memory or more.
- Wired internet connection with at least 10 Mbps upload speed.
- Closing unnecessary applications to maximize computer performance.

Providing these instructions directly within OBS reduces the need
for external documentation during a broadcast.

![TribuCast Quick Guide and System Requirements](images/tribucast-quick-guide.png)

## User Interface and Design Considerations

The integration is designed to remain consistent with the existing
OBS Studio interface.

The following design principles have been prioritized:

- No changes to the default OBS main window.
- No additional Tools menu entries.
- No additional docks or permanent interface elements.
- No changes to the settings interfaces of other streaming services.
- Collapsible sections to minimize unnecessary screen usage.
- Clear, consistent terminology and capitalization.
- All TribuCast-specific functionality contained within its
  Stream Settings interface.

## Security and Privacy

Given the sensitive nature of funeral and memorial services,
privacy is an important consideration.

The proposed integration does not introduce:

- Automatic local recordings.
- Backup or recording retention functionality.
- Automatic deletion of recorded files.
- Additional storage or cloud backup services.
- Collection of TribuCast account credentials.

The integration is focused exclusively on facilitating livestreaming
through the existing OBS streaming infrastructure.

## Development and Testing

A working Windows prototype of the proposed integration has been
developed and tested.

The prototype demonstrates the TribuCast service selection,
customized Stream Settings interface, broadcast scheduling
functionality, and the ability to extend scheduled broadcasts
during an active stream.

Additional testing and code review would be necessary to establish
compatibility across supported operating systems and ensure
compliance with OBS Studio's development standards.

AI-assisted development tools were used during the prototyping
process. Guidance from OBS maintainers regarding acceptable
contribution methods and authorship requirements would be
appreciated before proceeding with the official implementation.

## Maintenance and Compatibility

The intention is to minimize changes to the existing OBS
architecture and isolate TribuCast-specific functionality
wherever practical.

Further discussion with OBS maintainers would help determine:

- The preferred implementation architecture.
- Cross-platform compatibility requirements.
- Long-term maintenance responsibilities.
- Whether any functionality would be better implemented as a
  reusable feature for other streaming services.

## Alternatives and Potential Drawbacks

An alternative approach would be to provide this functionality
through a standalone OBS plugin or introduce certain features,
such as broadcast scheduling, as general-purpose OBS functionality.

Potential drawbacks of a native integration include additional
maintenance requirements, service-specific interface logic,
and cross-platform compatibility considerations.

Feedback from OBS maintainers would help determine the most
appropriate long-term implementation.

## Conclusion

The proposed integration would provide funeral directors with a
more accessible and dependable broadcasting workflow while
preserving the flexibility and functionality that OBS Studio
offers its existing users.

By combining native streaming service support, simplified
configuration, optional scheduling, and integrated guidance,
this proposal aims to reduce the technical burden of broadcasting
funeral and memorial services.

We welcome feedback from the OBS development community and are
interested in working collaboratively to ensure that the integration
meets OBS Studio's technical, security, usability, and
maintenance standards.

## Additional Resources

- [TribuCast Website](https://tribucast.com/)