# ✅ The Corrected Architecture Flow

Here is the correct, secure flow for a multipart upload using pre-signed URLs:

1.  **Initiate (Client → Server)**: The client requests to upload a large file by sending its metadata (name, size, MIME type) to your **app server**.

2.  **Start Multipart Session (Server → S3)**: The server calls S3's **`CreateMultipartUpload`** API with the file's key and content type. S3 returns a unique **`UploadId`** .
    - **Database**: The server creates a record for the file in the database, storing the `UploadId` and setting the status to "uploading".

3.  **Request Chunk Upload (Client → Server → Client)**: For each chunk (e.g., 5–10 MB), the client asks the server for a pre-signed URL. It sends the **`UploadId`** and the **`PartNumber`** (1-indexed).
    - **Server → S3**: The server generates a pre-signed URL for that specific part using its AWS credentials, binding the `UploadId` and `PartNumber` into the URL.
    - **Server → Client**: The server returns the pre-signed URL to the client.

4.  **Upload Chunk (Client → S3 Directly)**: The client uploads the chunk data directly to S3 using the pre-signed URL.
    - **Client Action**: Upon a successful upload, the client **must read the `ETag` header** from S3's response and store it alongside the `PartNumber`.

5.  **Repeat**: Steps 3 and 4 are repeated for every chunk of the file. This can be done with controlled concurrency (e.g., 2–3 parallel uploads) for better performance.

6.  **Finalize (Client → Server → S3)**: Once all chunks are uploaded, the client sends the **complete list of `{PartNumber, ETag}` pairs** to the server.
    - **Server → S3**: The server calls S3's **`CompleteMultipartUpload`** API, passing the `UploadId` and the list of parts with their ETags.
    - **Database**: Upon S3's success response, the server updates the file's status in the database to "complete".

### 💡 Key Implementation Details for Pause/Resume and Large Files

- **Pause/Resume**: Your flow can be made resumable by having the client persist the `UploadId` and the set of successfully uploaded part numbers (and their ETags) locally (e.g., in `localStorage` or a local database). On resume, the client can skip the already-uploaded parts and only request pre-signed URLs for the missing ones.
- **Part Size**: For files of 4-6 GB, a part size of **5–10 MB** is a good balance. This keeps the number of parts manageable (e.g., a 5 GB file at 10 MB parts would have 500 parts) while ensuring each part is above S3's 5 MB minimum (except the last part).
- **ETag Handling**: The `ETag` is not the same as a file hash. For multipart uploads, it's a value S3 uses to identify the part. You **must** capture it from the HTTP response header (`ETag`) of each PUT request.
- **Abort on Failure**: If the upload is permanently abandoned, the server should call **`AbortMultipartUpload`** to clean up the temporary parts stored in S3, avoiding unnecessary storage costs.
- **Pre-signed URL Expiration**: Set a sufficiently long expiration time for the pre-signed URLs (e.g., 1 hour) to accommodate the expected upload time for a large chunk, but not so long that it poses a security risk.

In summary, the core correction is to **move the orchestration logic (calling `CreateMultipartUpload`, generating pre-signed URLs, and calling `CompleteMultipartUpload`) to your app server**, while the client remains responsible only for the actual data transfer to S3 and capturing the necessary ETags. This separation is what makes the system secure and reliable.

Your understanding is moving in the right direction, but there are a couple of important nuances to clarify. The short answer is: **ETags are mandatory for finalization, not optional integrity checks; duplicate prevention requires deliberate design at both the application and S3 levels; and for downloads, pre-signed URLs are not "nonsense"—they are often the *secure* way to enable the direct, range-based downloads you want.**

# 🧩 Why ETags for Each Chunk Are Non-Negotiable

Think of an ETag as S3's **receipt** for each part you upload. When you upload a chunk, S3 responds with an `ETag` header. This value is not just a checksum you can ignore; it is a **required input** for the final `CompleteMultipartUpload` API call.

The `CompleteMultipartUpload` request must contain a list of every part, and for each part, you must provide both the **`PartNumber`** and the **`ETag`** that S3 returned when that part was uploaded. S3 uses this list to verify that it is assembling the correct pieces in the correct order. If you omit the ETags, S3 cannot finalize the object.

A useful mental model is that each part gets its own ETag, but once the multipart upload is completed and all parts are consolidated, the final object gets a new, single ETag that is a "checksum of checksums" for the entire file. The individual ETags are the building blocks you need to reach that final state.

# 🚫 How to Prevent Duplicate Uploads

Simply generating a new pre-signed URL for the same key **will overwrite the existing object**; S3 does not prevent this by default. Preventing duplicates requires a layered approach:

**Layer 1: Application-Level Deduplication (for identical *content*)**
The most robust method is to compute a **cryptographic hash (e.g., SHA-256)** of the file content *before* initiating any upload. The client can send this hash to your server.
- Your server checks its database (or a dedicated index) for an existing file with the same hash.
- If a match is found, you can instantly "deduplicate" by **incrementing a reference count** on the existing file record and returning success, without ever touching S3. This saves storage and bandwidth entirely.

**Layer 2: S3 Conditional Writes (for the *same object key*)**
If you want to prevent overwriting a specific S3 key with a *different* file, you can use **S3 conditional writes**. Your server, when generating the pre-signed URL for the *first* part (or when finalizing), can include the header **`If-None-Match: *`**.
- This tells S3: "Only allow this write if no object with this key currently exists."
- If the key already exists, S3 will reject the request with a **`412 Precondition Failed`** error. This is an atomic, server-side guarantee against overwrites.

**Layer 3: Object Lock (for immutability)**
For stricter compliance needs, **S3 Object Lock** can prevent an object from being overwritten or deleted for a fixed period or indefinitely, using a WORM (Write-Once-Read-Many) model. This is a bucket-level policy that goes beyond simple duplicate prevention.

# ⬇️ Downloads: Direct URLs, Range Headers, and the Real Role of Pre-signed URLs

Your instinct about the **mechanics** of downloads is correct: S3 natively supports **HTTP `Range` headers**, which is exactly what enables pause/resume and parallel chunked downloads for large files. A client can request `bytes=0-104857599` for the first 100 MB, and later request the next range.

However, the conclusion that you can do this with a **plain, permanent URL** and that pre-signed URLs are "nonsense" is where the security trade-off lies.

- **Public URLs**: If your S3 bucket (or CDN) is configured for public read access, you can indeed use a plain, permanent URL. The downside is that **anyone with the URL can download the file forever**. This is only suitable for truly public assets.
- **Pre-signed URLs**: For private files, a pre-signed URL is the standard way to grant **temporary, auditable access**. The key insight is that **S3 fully supports `Range` requests on pre-signed URLs**. The client receives a time-limited URL from your server and then makes `Range` requests directly against that URL to S3 or a CDN. This gives you the best of both worlds: **direct, resumable downloads without proxying bytes through your server, combined with access control and expiration.**

There is one important technical caveat for pre-signed downloads with ranges: if the pre-signed URL itself is generated with a signature that includes a specific `Range` header, then the client's subsequent `Range` request must carry a matching **`If-Range`** header as well, or S3 may reject it with a `403 AccessDenied` error. This is a detail to handle in your URL generation logic if you choose to sign the range.

In summary, your **upload flow needs the ETag list for finalization**, your **duplicate prevention needs an intentional strategy (content hash or conditional writes)**, and your **download strategy can use direct range requests, but a pre-signed URL is the secure mechanism that makes private, resumable downloads possible without sacrificing performance**.


# References

https://chat.deepseek.com/a/chat/s/5bfaf02e-87bf-467f-ae31-9021cb971afa