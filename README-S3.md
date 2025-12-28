# AWS S3 Static Website Package

This bundle contains `index.html` and `error.html` ready to upload to an Amazon S3 bucket and enable static website hosting.

## Upload Steps
1. Open **AWS Console → S3** and select your bucket.
2. Click **Upload** and add `index.html` and `error.html`.
3. After upload, set **bucket website hosting**:
   - Go to **Properties → Static website hosting → Enable**.
   - **Index document:** `index.html`
   - **Error document:** `error.html`
4. Ensure the files have correct metadata:
   - Select each file → **Properties → Metadata → Add** `Content-Type: text/html`.
5. Make objects publicly readable (if using S3 website endpoint):
   - **Permissions → Bucket policy** add public-read for `GetObject`.

## Sample Bucket Policy (public website)
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```
Replace `YOUR_BUCKET_NAME` with your bucket name.

## Optional: CloudFront + HTTPS
- Create a CloudFront distribution with the S3 bucket website endpoint as origin.
- Attach an ACM certificate for your domain and point Route53 to CloudFront.
