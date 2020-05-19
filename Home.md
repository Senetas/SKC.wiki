The Senetas Key Orchestrator (SKC) is a stand alone, stateless key orchestration solution designed to support SureDrop in multiple Key Management Solutions (KMS).

SKC is designed as a stand alone solution for encryption/decryption of arbitrarily large data using a standardized and modern REST API by abstracting and standardizing multiple back end Key Management Solutions.

Senetas Key Orchestrator (SKC) should be used in the following situations:

1. When Suredrop needs to connect to multiple KMS's with failover and redundancy
2. When Suredrop needs to connect to a KMS in a geographically different region
3. Where there is high network latency between SureDrop and the KMS.
4. Where KMS availability may not be 100%
5. Where KMS performance is an issue
6. Where SureDrop needs to connect to KMS's from different vendors at the same time.
7. When a high performance, stateless encryption/decryption solution is required.

# OS Support

SKC is written in dotnetcore version 3.1 and supports the following platforms:
1. Windows
2. MacOS
3. Unix
