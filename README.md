# 🌐 Route 53 Domain Setup --- AWS Static Website Deployment

Custom domain configuration using Amazon Route 53 for an Amazon S3
static website, including integration with a domain purchased from
Hostinger.


## 📌 Introduction

This project demonstrates how to:

-   Host a static website using Amazon S3
-   Configure DNS using Amazon Route 53
-   Connect a custom domain purchased from Hostinger to AWS
-   Map the domain to an S3 static website endpoint

This setup helps understand real-world DNS configuration and cloud
hosting integration.



## 📖 About the Project

In this project:

-   A static website is hosted on Amazon S3
-   A domain name is purchased from Hostinger
-   A Hosted Zone is created in Amazon Route 53
-   DNS records are configured to point the domain to the S3 website

After setup, users can access the website using a professional custom
domain instead of the default S3 endpoint URL.



## 🛠️ Technologies Used

-   HTML5 --- Website structure
-   CSS3 --- Styling
-   JavaScript --- Interactivity
-   Amazon S3 --- Static website hosting
-   Amazon Route 53 --- DNS management
-   AWS IAM --- Access control
-   Hostinger --- Domain registrar



# 🚀 Deployment Process

## Step 1: Created S3 Bucket 🪣

-   Logged into AWS Management Console
-   Opened Amazon S3
-   Clicked **Create Bucket**
-   Entered bucket name: `rahullengare.cloud`
-   Selected region
-   Disabled "Block all public access"
-   Acknowledged warning for public access
-   Created the bucket



## Step 2: Enabled Static Website Hosting 🌐

-   Opened the created bucket
-   Went to **Properties** tab
-   Enabled **Static Website Hosting**
-   Selected "Host a static website"
-   Entered `index.html` as the index document
-   Saved changes
-   Copied the S3 Website Endpoint URL



## Step 3: Set Bucket Permissions 🔐

-   Opened **Permissions** tab
-   Confirmed public access settings were disabled
-   Went to **Bucket Policy**
-   Added the following policy to allow public read access:

``` json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::rahullengare.cloud/*"
    }
  ]
}
```

-   Saved the policy

Now the website files are publicly accessible.



## Step 4: Created Hosted Zone in Route 53 🧭

-   Opened Route 53
-   Clicked **Hosted Zones**
-   Clicked **Create Hosted Zone**
-   Entered domain name: `rahullengare.cloud`
-   Selected **Public Hosted Zone**
-   Created Hosted Zone

Route 53 automatically generated NS and SOA records.



## Step 5: Updated Nameservers in Hostinger 🔄

-   Logged into Hostinger
-   Opened **Domain Management**
-   Selected `rahullengare.cloud`
-   Opened **Nameservers** section
-   Replaced default nameservers with Route 53 NS records
-   Saved changes

This connected the domain to AWS Route 53.



## Step 6: Created DNS Records in Route 53

Inside the Hosted Zone, created 2 A records:

### 1️⃣ Root Domain Record

-   Record Type: A (IPv4)
-   Record Name: (Empty)
-   Alias: Enabled
-   Target: S3 bucket endpoint (`rahullengare.cloud`)

This connects:

`rahullengare.cloud` → S3 website



### 2️⃣ WWW Record

-   Record Type: A (IPv4)
-   Record Name: `www`
-   Alias: Enabled
-   Target: S3 bucket endpoint

This connects:

`www.rahullengare.cloud` → S3 website



## Step 7: Verified DNS Propagation ✅

-   Waited for DNS propagation (5min to 24 H)
-   Opened domain in browser
-   Confirmed portfolio website loads successfully



## Step 8: Delete Record & Hosted Zone (that paid service)

-   That is paid hour basied. 
-   Now complted detoying your project that time to only delete.
