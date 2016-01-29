

### Goals
- Forward payloads to the API
- Resilient to network partitions:
    - In memory buffering with a customizable limit
    - Persisting to disk
    - Should be able to flush when restored
    - Should play well with DST

### Payload format

4 different kind of data
- Metrics
- Events
- Service checks
- Metadata

Not clear yet if we should combine that in a single payload or split them. To be discussed with Jerky

### Technical implementation
- Use flatbuffers serialization. Faster, better memory management.
