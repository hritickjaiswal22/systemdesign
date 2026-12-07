# Functional Requirements

1. Users should be able to upload a file from any device
2. Users should be able to download a file from any device
3. Users should be able to share a file with other users and view the files shared with them
4. Users can automatically sync files across devices

# Non - Functional Requirements

1. The system should be highly available (prioritizing availability over consistency).
2. The system should support files as large as 50GB.
3. The system should be secure and reliable. We should be able to recover files if they are lost or corrupted.
4. The system should make upload, download, and sync times as fast as possible (low latency).

# Data Entities

1. **File**: This is the raw data that users will be uploading, downloading, and sharing.
2. **FileMetadata**: This is the metadata associated with the file. It will include information like the file's name, size, mime type, and the user who uploaded it.
3. **User**: The user of our system.

# API Interface

```
POST /files
Request:
{
  File, 
  FileMetadata
}
```

```
GET /files/{fileId} -> File & FileMetadata
```

```
POST /files/{fileId}/share
Request:
{
  User[] // The users to share the file with
}
```


# Architecture

![[Pasted image 20261207111754.png]]