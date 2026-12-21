## Hi, I'm Walter.

I work on event-driven services, workflow orchestration, and developer infrastructure.

Lately I've been exploring how to coordinate coding agents, where to run them, and how to verify their work automatically.

### Contribution highlights

**[Grafana Loki #27221](https://github.com/grafana/loki/pull/27221)** · Merged  
*Reliability.* Fixed a compactor bug that returned HTTP 404 instead of 500 when database lookups for delete requests failed. Added regression tests for canceled queries.

**[Go gRPC Middleware #850](https://github.com/grpc-ecosystem/go-grpc-middleware/pull/850)** · Merged  
*Fault tolerance.* Fixed a floating-point rounding error that could cause retries to skip their exponential backoff delay. Added tests for duration limits and overflow.

**[Temporal Proxy #362](https://github.com/temporalio/temporal-proxy/pull/362)** · Proposed  
*Observability.* Designed and tested a metric that shows whether the proxy failed while calling an upstream gRPC service or relaying its response.

[Explore my pull requests](https://github.com/search?q=author%3Awjlevan+is%3Apr&type=pullrequests)

### Contact

[hello@walterlevan.com](mailto:hello@walterlevan.com)
