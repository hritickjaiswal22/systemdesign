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