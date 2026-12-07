# Functional Requirements

1. Users should be able to upload files
2. Users should be able to download files
3. File synchronization across devices
4. Users should be able to share files for download to other users

# Non - Functional Requirements

1. File upload/download can be paused and resumed
2. Large files uploads 4-6 Gbs is supported
3. Low latency file upload/download
4. System is more read heavy

# Data Entities

1. users
2. files
3. shares

# API Interface

1. POST /upload {
   files : Array<{
   filename
   sizeInBytes
   mimeType
   }>
   } -> Returns an array of ids for upload to S3
2. GET /download?fileId1={val}&fileId2={val}&...fileIdn={val} -> Get an array of direct download endpoints
3. POST /share {
   fileIds
   expiredAt
   } -> Gets a download endpoint which can be shared with users for download

# Architecture
![[Dropbox architecture.jpg]]
[[S3 Multipart Data Upload Flow using pre-signed urls]] this flow for upload and download

1. For low latency, large file size and optimized uploads direct upload to S3 is supported
2. Chunking is supported for resume/pause uploads
3. Use of pre-signed urls with optimized expiration durations for security
4. Use of CDNs for low latency downloads
5. Use of cache to store CDN or DB location and file metadata
6. Once a file is successfully uploaded the SSE service sends events sends real time events for each file uploaded to each connected client and then the download component is used for downloading and hence syncing the files across devices and devices are also synced during app restarts 
7. For large scalability each service especially the upload service is horizontally scaled.

# Mistakes

1. **Incorrect understand of S3 Multipart Data Upload Flow using pre-signed urls**.
2. Forgot about content based **fingerprint** - This hash value, often created using cryptographic hash functions like SHA-256, serves as a robust and unique identifier for the file's content regardless of its name or the source of the upload.
3. **Compression** - Since we're uploading directly to S3, compression happens entirely on the client side: the client compresses the file before uploading, and the compressed data is stored in S3 as-is. When downloading, the client decompresses the file after retrieving it. This keeps our backend out of the data path while still benefiting from reduced transfer sizes.
4. Encryption of files at rest in S3 and CDNs.
5. Non - Functional requirements did not account for durability and high scalability.
6. The API interface have endpoints like /upload, /download it should be POST /files, etc.
7. The API gateway would also be the Load Balancer (LB).
8. You forgot about **Progress Indicator**.
9. Tracking of progress in the DB as well by making use of  **chunks** progress array 

# Core patterns for this problems

1. Handling Large Blobs
2. Scaling via Horizontal scaling