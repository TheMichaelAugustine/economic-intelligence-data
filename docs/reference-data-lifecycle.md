# Reference-data lifecycle

1. A named institution or provider publishes a reading.
2. The source is retrieved through the approved access method.
3. Candidate values are extracted.
4. Values are checked against the source text or structured response.
5. A data-layer owner confirms the reading.
6. The reading enters the reference store with provenance and freshness metadata.
7. Sense joins it to operator activity at read time.
8. The reading pauses when its freshness limit expires.
9. A new confirmed reading resumes dependent outputs.

Reference data never rewrites an operator event. It provides the external context against which that event may later be interpreted.
